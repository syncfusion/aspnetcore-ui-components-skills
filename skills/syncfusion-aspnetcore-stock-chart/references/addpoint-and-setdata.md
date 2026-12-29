# `series.setData` and `series.addPoint` for Live ASP.NET Core Stock Charts

## Table of Contents
- [Why these two APIs](#why-these-two-apis)
- [Resolving the Series](#resolving-the-series)
- ["series.setData" — Update the Current Candle](#seriessetdata--update-the-current-candle)
- ["series.addPoint" — Append a New Candle](#seriesaddpoint--append-a-new-candle)
- [The Tick Loop](#the-tick-loop)
- [Pairing with the Bound `dataSource`](#pairing-with-the-bound-datasource)
- [Starting and Stopping the Loop](#starting-and-stopping-the-loop)
- [WebSocket / SignalR / Polling Variants](#websocket--signalr--polling-variants)
- [Tag-Helper Wiring](#tag-helper-wiring)
- [Common Mistakes](#common-mistakes)

## Why these two APIs

A live stock chart receives a continuous stream of price ticks. Each tick is one of two kinds:

| Tick Kind | Meaning | Series API |
|-----------|---------|------------|
| **Same bar** | The tick's timestamp still falls inside the current candle (e.g. same minute) | `series.setData(candle, 0)` |
| **New bar** | The tick's timestamp has crossed into the next interval (e.g. next minute) | `series.addPoint(candle, 100)` |

By calling one of these two methods, you tell Syncfusion to mutate the underlying data store **in place** — no full re-render, no `chart.refresh()` round-trip. The chart stays smooth even with frequent updates.

```text
        ┌──────────────────────────┐
incoming│   new tick (price + ts)  │
tick ──▶│                          │
        └──────────┬───────────────┘
                   │
                   ▼
       ┌────────────────────────────┐
       │ same timestamp as last?    │
       └──────────┬─────────────────┘
            yes   │   no
        ┌─────────┴─────────┐
        ▼                   ▼
series.setData        series.addPoint
(point, 0)            (point, 100)
```

## Resolving the Series

The `setData` and `addPoint` methods live on the underlying **Series** object, not on the StockChart itself. In ASP.NET Core you reach the series through the rendered chart instance, which is exposed on the DOM element.

**Helper that handles both wrapper layouts**

```javascript
function getCandleSeries() {
    const el = document.getElementById("liveCandlestickChart");
    if (!el) return null;

    // The ej2 wrapper exposes charts on `ej2_instances`.
    const chart = (el.ej2_instances && el.ej2_instances.length)
        ? el.ej2_instances[0]
        : null;

    if (!chart) return null;

    // StockChart series first, then inner Chart fallback.
    if (chart.series && chart.series.length) return chart.series[0];
    if (chart.chart && chart.chart.series && chart.chart.series.length) return chart.chart.series[0];

    return null;
}
```

If the element is not yet rendered, or the chart instance is not yet bound, `getCandleSeries()` returns `null` and the tick loop no-ops safely.

You can also resolve the series from inside the `load` / `loaded` event argument:

```javascript
function loaded(args) {
    const stockChart = args.stockChart || args.chart || args;
    currentSeries = (stockChart.series && stockChart.series[0])
        || (stockChart.chart && stockChart.chart.series && stockChart.chart.series[0])
        || null;
}
```

## `series.setData` — Update the Current Candle

When the new tick belongs to the current candle, you replace the **last point** of the series with an updated candle. Use `duration = 0` so the change is invisible — the candle body just adjusts as if a real exchange pushed a new trade.

```javascript
function updateCurrentPoint(candle) {
    const series = getCandleSeries();
    if (!series || typeof series.setData !== "function") return;
    series.setData(candle, 0); // 0 = no animation
}
```

**Constructing the updated candle**

```javascript
const PRICE_MOVEMENT_MULTIPLIER = 2;

function createUpdatedCandle(currentCandle) {
    const movement = (Math.random() - 0.5) * PRICE_MOVEMENT_MULTIPLIER;
    const newClose = Math.max(1, currentCandle.close + movement);

    return {
        x: currentCandle.x,                       // <-- same timestamp
        open: currentCandle.open,                 // <-- open is preserved
        high: Math.max(currentCandle.high, newClose),
        low: Math.min(currentCandle.low, newClose),
        close: newClose,
        volume: currentCandle.volume + (Math.random() * 0.3)
    };
}
```

**Important rules**
- `open` is preserved — you do not "re-open" a candle mid-minute.
- `high` only grows (`Math.max`), `low` only shrinks (`Math.min`) — never look back in time.
- `close` is the only field that may move in either direction.

## `series.addPoint` — Append a New Candle

When the tick's timestamp has crossed into the next minute, you append a brand new candle. The new candle's `open` equals the previous candle's `close` so there is no gap on the chart.

```javascript
function addNewPoint(candle) {
    const series = getCandleSeries();
    if (!series || typeof series.addPoint !== "function") return;
    series.addPoint(candle, 100); // 100ms draw-in animation
}
```

**Constructing the next candle**

```javascript
const ONE_MINUTE_MS = 60 * 1000;

function createNewCandle(previousCandle) {
    const openingPrice = previousCandle.close;

    return {
        x: new Date(new Date(previousCandle.x).getTime() + ONE_MINUTE_MS),
        open: openingPrice,
        high: openingPrice,
        low: openingPrice,
        close: openingPrice,                  // placeholder
        volume: Math.random()                 // placeholder
    };
}
```

The placeholder `high`, `low`, `close`, `volume` values are immediately overwritten on the next same-timestamp tick, so it is fine to start with the open price.

## The Tick Loop

A single `setInterval` drives both code paths. Use a counter that "rolls over" every `UPDATES_PER_CANDLE` ticks to decide between same-bar updates and new-bar appends.

```javascript
const UPDATE_INTERVAL_MS = 100;
const UPDATES_PER_CANDLE = 10;

let updateIndex = 0;
let updateTimer = null;
let isPageClosing = false;

function processDynamicUpdate() {
    if (isPageClosing) return;

    const el = document.getElementById("liveCandlestickChart");
    if (!el) {
        stopDynamicUpdates();
        return;
    }

    const series = getCandleSeries();
    if (!series || !series.dataSource || !series.dataSource.length) return;

    const lastIndex = series.dataSource.length - 1;
    const current = series.dataSource[lastIndex];
    const shouldAddNewCandle =
        updateIndex > 0 && updateIndex % UPDATES_PER_CANDLE === 0;

    if (shouldAddNewCandle) {
        const next = createNewCandle(current);
        series.dataSource.push(next);   // <-- bind-array push
        addNewPoint(next);              // <-- series.addPoint
    } else {
        const updated = createUpdatedCandle(current);
        series.dataSource[lastIndex] = updated; // <-- bind-array update
        updateCurrentPoint(updated);            // <-- series.setData
    }

    updateIndex++;
}

function startDynamicUpdates() {
    if (updateTimer !== null) return;
    updateTimer = window.setInterval(processDynamicUpdate, UPDATE_INTERVAL_MS);
}

function stopDynamicUpdates() {
    if (updateTimer !== null) {
        window.clearInterval(updateTimer);
        updateTimer = null;
    }
}
```

## Pairing with the Bound `dataSource`

Always pair the series-API call with a mutation of `series.dataSource`. Syncfusion's `setData` / `addPoint` updates the internal data store, but any server-side helper that reads the same array (for example, an OHLC info panel postback) will drift out of sync without an explicit mutation.

| Scenario | Series call | Reactive mutation |
|----------|-------------|-------------------|
| Same bar | `series.setData(candle, 0)` | `series.dataSource[lastIndex] = candle` |
| New bar | `series.addPoint(candle, 100)` | `series.dataSource.push(candle)` |

For server-side `dataSource` pages (where the array is declared once in `@{ ViewBag.SeriesData = ... }`), only the **client** needs these mutations. The server copy is only consulted on the next postback, so single-page live-ticker scenarios work without ever refreshing the page.

## Starting and Stopping the Loop

The tick loop must start **only after the chart is fully rendered**, otherwise the series instance may not exist yet.

**Template wiring**

```cshtml
<ejs-stockchart id="liveCandlestickChart"
                load="load"
                loaded="loaded">
    ...
</ejs-stockchart>
```

**Lifecycle handlers**

```javascript
function load(args) {
    const stockChart = args && args.stockChart ? args.stockChart : args;
    currentSeries = (stockChart.series && stockChart.series[0])
        || (stockChart.chart && stockChart.chart.series && stockChart.chart.series[0])
        || null;
}

function loaded() {
    if (isPageClosing) return;
    if (!document.getElementById("liveCandlestickChart")) return;
    startDynamicUpdates(); // start the loop only here
}

window.addEventListener("beforeunload", function () {
    isPageClosing = true;
    stopDynamicUpdates();
});
```

The `loaded` event fires after the chart's first paint. `load` (which runs earlier) is a good place to resolve `currentSeries` early so the first tick after `loaded` is fast.

## WebSocket / SignalR / Polling Variants

The same `setData` / `addPoint` pattern works for any tick source. Replace the local generator with a network-driven one and the rest of the loop is identical.

**WebSocket variant**

```javascript
function connectWebSocket() {
    const ws = new WebSocket("wss://api.example.com/stock-prices");
    ws.onmessage = (event) => {
        const tick = JSON.parse(event.data); // { timestamp, price, volume }
        handleIncomingTick(tick);
    };
}

function handleIncomingTick(tick) {
    const series = getCandleSeries();
    if (!series || !series.dataSource || !series.dataSource.length) return;

    const lastIndex = series.dataSource.length - 1;
    const current = series.dataSource[lastIndex];
    const tickTime = new Date(tick.timestamp).getTime();
    const sameMinute =
        Math.floor(tickTime / 60000) ===
        Math.floor(new Date(current.x).getTime() / 60000);

    if (sameMinute) {
        const updated = {
            ...current,
            high: Math.max(current.high, tick.price),
            low: Math.min(current.low, tick.price),
            close: tick.price,
            volume: current.volume + (tick.volume ?? 0)
        };
        series.dataSource[lastIndex] = updated;
        updateCurrentPoint(updated); // <-- series.setData
    } else {
        const next = {
            x: new Date(tick.timestamp),
            open: tick.price,
            high: tick.price,
            low: tick.price,
            close: tick.price,
            volume: tick.volume ?? 0
        };
        series.dataSource.push(next);
        addNewPoint(next);          // <-- series.addPoint
    }
}
```

**ASP.NET Core SignalR variant**

```javascript
const connection = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/stockTicks")
    .build();

connection.on("ReceiveTick", handleIncomingTick);

connection.start()
    .then(() => console.log("SignalR connected"))
    .catch(err => console.error(err));
```

**Polling variant**

```javascript
function startPolling(url, intervalMs = 3000) {
    stopPolling();
    pollInterval = window.setInterval(async () => {
        const res = await fetch(url);
        const tick = await res.json();
        handleIncomingTick(tick);
    }, intervalMs);
}
```

The polling / WebSocket / SignalR variants differ from the timer-driven one only in **what triggers a tick**; the `setData` / `addPoint` decision logic is the same.

## Tag-Helper Wiring

The stock-chart series tag helper exposes two properties to thread payloads through to the client:

| Tag-helper property | Maps to client API | Type |
|---------------------|--------------------|------|
| `addPoint` (`object`) | `series.addPoint(point, duration)` | `object` (e.g. a ChartPoint/OHLCV payload) |
| `setData` (`object`) | `series.setData(point, duration)` | `object` (e.g. a ChartPoint/OHLCV payload) |

**Builder surface (Tag Helper fluent API)**

```csharp
public StockChartStockChartSeriesBuilder AddPoint(object addPoint)
public StockChartStockChartSeriesBuilder SetData(object setData)
```

**Tag Helper usage**

```cshtml
<e-stockchart-series xName="x"
                     open="open" high="high" low="low" close="close"
                     setData="lastCandle"
                     addPoint="nextCandle">
</e-stockchart-series>
```

These properties serialize the payload as part of the chart options and are read on the client by your tick driver. They do **not** themselves trigger a redraw — pair them with the JavaScript `setData` / `addPoint` calls shown above to actually animate the chart.

## Common Mistakes

- **Calling `setData` / `addPoint` before `loaded` fires.** The series instance may not exist yet, so the helper returns `null` and the call silently no-ops. Always start the loop in the `loaded` handler.
- **Mutating `series.dataSource` without calling the series API.** The internal store gets out of sync — your reactive state drifts and any consumer (info panel, watch, computed) will read stale values until the next full render.
- **Calling the series API without mutating `series.dataSource`.** If you only call `series.addPoint` but forget to push into `series.dataSource`, the next full re-render (postback / refresh) will show the missing candle.
- **Forgetting `duration` and getting jarring animations.** Pass `0` for same-bar updates (`setData`) and a small value like `100` for new candles (`addPoint`). The defaults can produce a visible "flash" on rapid updates.
- **Not stopping the interval.** Always clear the `setInterval` on `beforeunload`, otherwise the timer keeps firing after the page is unloaded and tries to mutate a dead chart.
- **Reaching into `chart.chart.series` directly.** The wrapper version determines whether the series is at `chart.series[0]` or `chart.chart.series[0]`. Use the `getCandleSeries()` helper with the documented fallback order instead of hard-coding one path.
- **Empty initial data.** If `dataSource` is `[]` on first render, the axes, range selector, and `LastValueLabel` will not position correctly. Always seed the array synchronously in `@{ ViewBag.SeriesData = ... }` (or in the `dataSource` attribute of the tag helper).
- **Animating every same-bar update.** Calling `series.setData(candle, 100)` for every tick at 100ms cadence creates constant fade-in flashes. Use `duration = 0` for same-bar updates so the candle body simply adjusts.