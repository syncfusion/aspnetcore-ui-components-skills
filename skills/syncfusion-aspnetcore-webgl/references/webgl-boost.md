# WebGL Boost Reference (ASP.NET Core Chart)

This reference covers the boost settings, thresholds, events, and limits. The main guide is in [SKILL.md](../SKILL.md).

## Table of Contents

- [Framework Status](#framework-status)
- [How Boost Decides](#how-boost-decides)
- [Chart Settings](#chart-settings)
- [Series Setting](#series-setting)
- [Events](#events)
- [Boostable Series Types](#boostable-series-types)
- [Features That Stay on SVG](#features-that-stay-on-svg)
- [Level of Detail](#level-of-detail)
- [Unverified Names](#unverified-names)

## Framework Status

The boost members are defined in the chart source. They are not in `api.json` in this repo, and no ASP.NET Core skill here documents them. Treat the ASP.NET Core Tag Helper and C# builder support as unconfirmed until you check the installed package. The client-side JavaScript API is the reference for the names below.

## How Boost Decides

1. When `boostSettings.enable` is `false`, every series uses SVG. The reason is `Disabled`.
2. When a series is not in the boostable list, it stays on SVG. The reason is `UnsupportedFeature`.
3. When the series point count is below its `boostThreshold`, it stays on SVG. The reason is `BelowThreshold`.
4. When the series point count reaches its `boostThreshold`, it boosts. The reason is `Threshold`.
5. When the number of boostable series reaches `seriesThreshold`, every boostable series boosts. The reason is `SeriesThreshold`.
6. When WebGL is missing, the chart uses SVG. The reason is `NoWebGL`, and `boostFallback` fires.

## Chart Settings

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `enable` | boolean | `false` | Must be `true` to use WebGL |
| `seriesThreshold` | number | `50` | Boosts all boostable series when this many are present |
| `useGPUTranslation` | boolean | `true` | Fast path for Line and Scatter. Not used when the axis is inverted or markers are visible |
| `chunkSize` | number | `3000` | Points processed per frame when the hover index is built. Zero or less uses `3000` |
| `pixelRatio` | number | `null` | `null` uses `window.devicePixelRatio` |

## Series Setting

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `boostThreshold` | number | `5000` | Point count that boosts the series. `0` keeps this series on SVG |

## Events

### boostStateChanged

Fires when a series moves between boosted and SVG rendering.

| Argument | Meaning |
|----------|---------|
| `series` | The series whose state changed |
| `isBoosted` | `true` when the series is now boosted |
| `reason` | One of `Disabled`, `UnsupportedFeature`, `BelowThreshold`, `Threshold`, `SeriesThreshold`, `NoWebGL`, `ContextLost`, `GPUMemory` |

### boostFallback

Fires when the chart cannot use WebGL and falls back to SVG.

| Argument | Meaning |
|----------|---------|
| `reason` | One of `NoWebGL`, `ContextLost`, `GPUMemory` |
| `message` | Text that describes the failure |

## Boostable Series Types

- Line, StepLine, Spline
- Scatter, Bubble
- Column, Bar
- Area, StepArea, SplineArea
- RangeColumn, RangeArea, RangeStepArea, SplineRangeArea
- Hilo, HiloOpenClose, Candle
- Histogram, Waterfall, Pareto
- StackingColumn, StackingColumn100, StackingBar, StackingBar100
- StackingArea, StackingArea100, StackingStepArea
- StackingLine, StackingLine100
- MultiColoredLine, MultiColoredArea

## Features That Stay on SVG

- Trendlines and technical indicators
- Stock charts
- `enableCanvas`
- PolarRadar charts
- `pointColorMapping`
- Visible marker data labels
- `showNormalDistribution`
- Category, datetime-category, and logarithmic x-axes
- Y-axes that are not Double
- Some drag and error-bar cases

## Level of Detail

Level of detail applies only to Line series that meet all of these:

- Sorted by x
- No gaps in the data
- At least 20000 rows

## Unverified Names

- The ASP.NET Core Tag Helper attributes for `boostSettings`, `boostThreshold`, and the boost events. Not in this repo. Confirm them in the installed package.
- The C# builder properties for the same members. Not verified.
- The ASP.NET Core module registration for Boost. The JavaScript form is `Chart.Inject(Boost)`. The C# equivalent is not verified here.
- The `Boost` export and the `boost` index file in `src/chart/index.ts`. The source exports Boost through the chart package, but the path was not checked against the published bundle.
