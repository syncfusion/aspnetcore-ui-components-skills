---
name: syncfusion-aspnetcore-addpoint-setdata
description: Guide for using the Syncfusion ASP.NET Core Stock Chart series APIs `setData()` and `addPoint()` to stream live OHLCV candles. Use this skill when the user mentions `series.setData`, `series.addPoint`, live stock chart, real-time candlestick streaming, tick-by-tick OHLC updates, appending or replacing the last candle in a Stock Chart, or an ASP.NET Core Stock Chart that updates in place without a full re-render. Trigger immediately for any `setData` / `addPoint` / live-streaming stock chart query.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization - Financial Charts"
---

# Live Stock Chart with `setData` and `addPoint` (ASP.NET Core)

A focused guide for streaming live OHLCV candles into a Syncfusion ASP.NET Core Stock Chart using the two series APIs:

- **`series.setData(candle, duration)`** — replace the **last** point of the series (same bar/candle updated)
- **`series.addPoint(candle, duration)`** — append a **new** point to the end of the series (new bar/candle)

These two methods are the key to a real-time stock chart that does **not** do a full re-render on every tick.

## When to Use This Skill

Use this skill when the user needs to:

- Update the current candle in place via `series.setData(...)` when a tick belongs to the same minute/bar
- Append a new candle via `series.addPoint(...)` when the timestamp crosses into the next bar
- Drive a live ASP.NET Core Stock Chart from `setInterval`, `WebSocket`, polling, or any tick source
- Resolve the underlying Candle series from the ej2 wrapper (`ej2_instances` / `chart.series` / `chart.chart.series`)
- Start the tick loop only after the chart is fully rendered (`loaded` event)
- Use the tag-helper `addPoint` / `setData` properties exposed on `e-stockchart-series`
- Clean up the tick loop on page unload

For static OHLC data, polling, or array-replacement patterns, use the broader `syncfusion-aspnetcore-stock-chart` skill.

## The Two APIs

| Method | Purpose | When to call | Animation |
|--------|---------|--------------|-----------|
| `series.setData(point, duration?)` | Replace the last point of the series | New tick belongs to the **same bar** as the previous point | `0` (no animation) |
| `series.addPoint(point, duration?)` | Append a new point to the end of the series | New tick belongs to a **new bar** | `100` (short draw-in) |

```text
incoming tick ──▶ same timestamp as last candle?
                        │
                yes ────┴──── no
                │                │
                ▼                ▼
        series.setData      series.addPoint
        (point, 0)          (point, 100)
```

**Pair every call with a mutation of `ViewBag.SeriesData` that the chart is bound to.** Because ASP.NET Core tag helpers render the chart on the server, the client-side `seriesData` object must be re-bound via `chart.series[0].dataSource = ...` followed by `addPoint` / `setData` only when you also need to update the underlying store.

| Series call | Client-side data mutation |
|-------------|---------------------------|
| `series.setData(candle, 0)` | `chart.series[0].setData(candle, 0)` (no array mutation required) |
| `series.addPoint(candle, 100)` | `chart.series[0].dataSource.push(candle); chart.refresh();` only if you also need a full re-render fallback |

## Tag-Helper Wiring

The Stock Chart series tag helper exposes two properties that surface these APIs to client code without a full re-render:

- **`addPoint`** on `e-stockchart-series` — accepts a `ChartPoint` payload (passed to the client; used by `chart.series[0].addPoint(point)`).
- **`setData`** on `e-stockchart-series` — accepts a `ChartPoint` payload (passed to the client; used by `chart.series[0].setData(point)`).

These are typed as `object` so any OHLC-shaped payload can be serialized through the tag helper.

---

## Quick Start (`.cshtml` + JavaScript)

### `Index.cshtml` — Server-side chart with tag helpers

````cshtml
@* filepath: Pages/Index.cshtml *@
@using Syncfusion.EJ2.Charts

@{
    var initialSeries = GenerateInitialData();
    ViewBag.SeriesData = initialSeries;
}

<ejs-stockchart id="liveCandlestickChart"
                load="load"
                loaded="loaded">
    <e-stockchart-primaryxaxis valueType="DateTime"
                                labelFormat="HH:mm">
    </e-stockchart-primaryxaxis>
    <e-stockchart-primaryyaxis labelPosition="Outside">
    </e-stockchart-primaryyaxis>
    <e-stockchart-series-collection>
        <e-stockchart-series dataSource="@ViewBag.SeriesData"
                             type="Candle"
                             xName="x"
                             open="open"
                             high="high"
                             low="low"
                             close="close"
                             volume="volume">
        </e-stockchart-series>
    </e-stockchart-series-collection>
</ejs-stockchart>

@functions {
    const int ONE_MINUTE_MS = 60 * 1000;
    const int UPDATES_PER_CANDLE = 10;
    const int INITIAL_CANDLE_COUNT = 120;

    List<StockData> GenerateInitialData()
    {
        var price = 375.0;
        var candles = new List<StockData>();
        for (var i = 0; i < INITIAL_CANDLE_COUNT; i++)
        {
            var x = DateTime.UtcNow.AddMinutes(-(INITIAL_CANDLE_COUNT - 1 - i));
            var close = price + (Random.Shared.NextDouble() * 3 - 1.5);
            var high = Math.Max(price, close) + Random.Shared.NextDouble();
            var low = Math.Min(price, close) - Random.Shared.NextDouble();
            candles.Add(new StockData
            {
                x = x,
                open = price,
                high = high,
                low = low,
                close = close,
                volume = Random.Shared.NextDouble() * 30
            });
            price = close;
        }
        return candles;
    }
}

public class StockData
{
    public DateTime x { get; set; }
    public double open { get; set; }
    public double high { get; set; }
    public double low { get; set; }
    public double close { get; set; }
    public double volume { get; set; }
}
````

### JavaScript tick loop (paired with the chart above)

````html
<!-- filepath: Pages/Index.cshtml -->
<script>
    const UPDATES_PER_CANDLE = 10;
    const ONE_MINUTE_MS = 60 * 1000;
    let updateIndex = 0;
    let updateTimer = null;
    let currentSeries = null;

    function getCandleSeries() {
        const el = document.getElementById("liveCandlestickChart");
        if (!el) return null;
        const chart = el.ej2_instances && el.ej2_instances.length ? el.ej2_instances[0] : null;
        if (!chart) return null;
        if (chart.series && chart.series.length) return chart.series[0];
        if (chart.chart && chart.chart.series && chart.chart.series.length) return chart.chart.series[0];
        return null;
    }

    // >>> series.setData() — same candle, updated in place <<<
    function updateCurrentPoint(candle) {
        const series = getCandleSeries();
        if (!series || typeof series.setData !== "function") return;
        series.setData(candle, 0);  // duration = 0, no animation
    }

    // >>> series.addPoint() — new candle, appended with animation <<<
    function addNewPoint(candle) {
        const series = getCandleSeries();
        if (!series || typeof series.addPoint !== "function") return;
        series.addPoint(candle, 100); // short draw-in animation
    }

    function tick() {
        const series = getCandleSeries();
        if (!series || !series.dataSource || !series.dataSource.length) return;
        const lastIndex = series.dataSource.length - 1;
        const current = series.dataSource[lastIndex];
        const rollOver = updateIndex > 0 && updateIndex % UPDATES_PER_CANDLE === 0;

        if (rollOver) {
            const next = {
                x: new Date(new Date(current.x).getTime() + ONE_MINUTE_MS),
                open: current.close,
                high: current.close,
                low: current.close,
                close: current.close + (Math.random() * 2 - 1),
                volume: Math.random()
            };
            series.dataSource.push(next);   // keep the bound array in sync
            addNewPoint(next);             // addPoint
        } else {
            const updated = {
                x: current.x,
                open: current.open,
                high: Math.max(current.high, current.close),
                low: Math.min(current.low, current.close),
                close: current.close + (Math.random() * 2 - 1),
                volume: current.volume
            };
            series.dataSource[lastIndex] = updated;
            updateCurrentPoint(updated);   // setData
        }
        updateIndex++;
    }

    function loaded() {
        currentSeries = getCandleSeries();
        if (updateTimer !== null) return;
        updateTimer = setInterval(tick, 100);
    }

    function load(args) {
        currentSeries = args && args.stockChart ? args.stockChart.series && args.stockChart.series[0] : null;
    }

    window.addEventListener("beforeunload", function () {
        if (updateTimer !== null) {
            clearInterval(updateTimer);
            updateTimer = null;
        }
    });
</script>
````

### `_Layout.cshtml` — script registration

````cshtml
<!-- filepath: Pages/Shared/_Layout.cshtml -->
<head>
    ...
    <!-- Syncfusion ASP.NET Core control scripts -->
    <script src="https://cdn.syncfusion.com/ej2/{{ site.ej2version }}/dist/ej2.min.js"></script>
    @await Component.InvokeAsync("SyncfusionScriptManager")
</head>
````

---

## Common Patterns

### Pattern 1: Server-driven update from a SignalR hub

When the tick source is server-side (e.g. SignalR), call `setData` / `addPoint` from the hub callback:

````cshtml
<!-- filepath: Pages/Index.cshtml -->
<ejs-stockchart id="liveCandlestickChart" loaded="loaded">
    <e-stockchart-series-collection>
        <e-stockchart-series dataSource="@ViewBag.SeriesData"
                             type="Candle"
                             xName="x"
                             open="open"
                             high="high"
                             low="low"
                             close="close"
                             setData="setDataPayload"
                             addPoint="addPointPayload">
        </e-stockchart-series>
    </e-stockchart-series-collection>
</ejs-stockchart>
````

The `setData` / `addPoint` payload properties are JSON-serialized through the tag helper to the client-side, where the chart instance picks them up and applies them on the matching series.

### Pattern 2: Use `addPoint` for "new bar" and `setData` for "same bar"

Keep both calls available on the series; decide at runtime which to call based on the incoming tick timestamp (see the [Quick Start](#quick-start-cshtml--javascript) above for the full decision tree).

### Pattern 3: Stop the tick loop when the chart unmounts

Always `clearInterval(updateTimer)` on `beforeunload` (or any Blazor / SignalR teardown) so the chart is not mutated after disposal.

---

## Key Properties

### Tag-Helper Properties (on `e-stockchart-series`)

- **addPoint** (object): Payload used by the client-side `chart.series[i].addPoint(point)` API. Default: `null`.
- **setData** (object): Payload used by the client-side `chart.series[i].setData(point)` API. Default: `null`.

Both properties are typed `object` so any OHLC-shaped payload can be passed through the tag helper to the client.

### Client-Side APIs (called from JavaScript)

- **`series.setData(point, duration)`** — replaces the **last** point only. `duration` is animation length in milliseconds (use `0` for instant updates).
- **`series.addPoint(point, duration)`** — appends a **new** point. `duration` is animation length in milliseconds (use `100` for a subtle draw-in).

---

## Key Events

### Chart Lifecycle Events
- **load**: Triggers before the stock chart is rendered. Useful for resolving the series instance before the first paint.
- **loaded**: Triggers after the stock chart rendering is complete. **Start the tick loop here.**

---

## Common Use Cases

1. **Live Stock Ticker Streaming**: Push real-time price ticks into a candlestick chart using a websocket hub.
2. **Intraday Bar Updates**: Update the current minute's candle on every trade (`setData`) and roll over to a new candle on the next minute (`addPoint`).
3. **Real-Time Bid/Ask View**: Two series — one bound to bid updates, one bound to ask updates — each running their own `setData` / `addPoint` loop.

---

## Quick Reference

| What you want | Use |
|---------------|-----|
| Update the **current** candle in place | `series.setData(candle, 0)` |
| **Append** a brand-new candle | `series.addPoint(candle, 100)` |
| Resolve the underlying series | `chart.series[0]` or `chart.chart.series[0]` |
| Start the tick loop | Inside the `loaded` event handler |
| Stop the tick loop | `clearInterval(updateTimer)` on `beforeunload` |
| Same-bar reactive mutation | `series.dataSource[lastIndex] = candle` |
| New-bar reactive mutation | `series.dataSource.push(candle)` |

---

## Next Steps

Select the reference file that matches your current task from the Navigation Guide above. Each reference provides complete, self-contained documentation for its specific feature area.