---
name: syncfusion-aspnetcore-webgl
description: Guide for the WebGL Boost module in the Syncfusion ASP.NET Core Chart (SfChart). Use this skill when the user mentions WebGL, boost, boostSettings, boostThreshold, seriesThreshold, useGPUTranslation, chunkSize, pixelRatio, boostStateChanged, boostFallback, rendering large datasets, slow charts with many points, or GPU-accelerated charts in ASP.NET Core. Trigger for any query about rendering a Chart with very large series fast.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization - Chart Performance"
---

# WebGL Boost in the ASP.NET Core Chart

WebGL Boost is an opt-in module. It draws large series with the GPU through WebGL instead of SVG elements. The chart keeps its normal interactions, such as hover, tooltip, crosshair, selection, and export. When WebGL is not available, the chart falls back to SVG and stays usable.

## When to Use This Skill

Use this skill when the user needs to:

- Render series with thousands or hundreds of thousands of points at interactive speed
- Turn on WebGL with `boostSettings.enable`
- Tune when boost starts with `seriesThreshold` or a series `boostThreshold`
- Check which series were boosted, through `boostStateChanged`
- Handle a WebGL failure, through `boostFallback`
- Understand which chart features stay on SVG

Boost does not change the data or the axes. It changes how series are drawn. For small datasets, keep the default SVG rendering.

## Status in This Framework

**Pending wrapper support.** The boost properties and events are not in this repo's `api.json`, and no ASP.NET Core skill in this repo mentions them. The chart source defines them, so the feature exists in the component. The ASP.NET Core Tag Helper and the C# builder may not expose them yet. Check the installed `Syncfusion.EJ2.Charts` package before you write code that relies on them. Do not assume that `boostSettings` works as a tag attribute in this framework until that check passes.

## API Table

| Member | Level | Type | Default | Purpose |
|--------|-------|------|---------|---------|
| `boostSettings.enable` | Chart | boolean | `false` | Turns WebGL on. Must be `true` for boost |
| `boostSettings.seriesThreshold` | Chart | number | `50` | Boosts all boostable series when this many exist |
| `boostSettings.useGPUTranslation` | Chart | boolean | `true` | GPU fast path for Line and Scatter |
| `boostSettings.chunkSize` | Chart | number | `3000` | Points per hover index build step. Zero or less uses `3000` |
| `boostSettings.pixelRatio` | Chart | number | `null` | `null` uses `window.devicePixelRatio` |
| `boostThreshold` | Series | number | `5000` | Point count that boosts this series. `0` disables boost for the series |
| `boostStateChanged` | Chart event | args: `series`, `isBoosted`, `reason` | | Fires when a series changes between boosted and SVG |
| `boostFallback` | Chart event | args: `reason`, `message` | | Fires when WebGL cannot be used |

## Quick Start

Pending wrapper support. The following shows the intended shape. Confirm each attribute name against the installed package before use.

````cshtml
@using Syncfusion.EJ2.Charts

<ejs-chart id="bigChart" width="100%" height="480px">
    <e-chart-primaryxaxis valueType="@Syncfusion.EJ2.Charts.ValueType.Double">
    </e-chart-primaryxaxis>
    <e-series-collection>
        <e-series dataSource="@ViewBag.Points"
                  type="@Syncfusion.EJ2.Charts.ChartSeriesType.Line"
                  xName="x"
                  yName="y"
                  boostThreshold="5000">
        </e-series>
    </e-series-collection>
</ejs-chart>
````

Module injection for Boost is not verified in this repo. In the JavaScript API the module is `Chart.Inject(Boost)`, where `Boost` is exported from the chart package. Confirm how the ASP.NET Core wrapper registers it before you rely on this.

## Notes and Pitfalls

- **Opt-in.** `boostSettings.enable` defaults to `false`. Set it to `true` to use WebGL.
- **Boostable series.** Line, StepLine, Spline, Scatter, Column, Bar, Area, StepArea, SplineArea, RangeColumn, Hilo, RangeArea, RangeStepArea, SplineRangeArea, Bubble, Candle, HiloOpenClose, Histogram, Waterfall, Pareto, the stacking column, bar, area, step area, and line types, MultiColoredLine, and MultiColoredArea.
- **Stays on SVG.** Trendlines and indicators, stock charts, `enableCanvas`, PolarRadar, `pointColorMapping`, visible marker data labels, `showNormalDistribution`, category, datetime-category, and logarithmic x-axes, and non-Double y-axes. Some drag and error-bar cases also stay on SVG.
- **Still interactive.** Hover, tooltip, crosshair, selection, highlight, legend selection, and point drag work on boosted series.
- **Export.** Export and print include the WebGL snapshot.
- **Fallback.** When WebGL is missing or the context is lost, the chart falls back to SVG. Listen to `boostFallback` to learn why.
- **Level of detail.** Only Line series that are sorted by x, have no gaps, and have at least 20000 rows use level of detail.
- **Reasons.** State reasons are `Disabled`, `UnsupportedFeature`, `BelowThreshold`, `Threshold`, `SeriesThreshold`, `NoWebGL`, `ContextLost`, and `GPUMemory`. Fallback reasons are `NoWebGL`, `ContextLost`, and `GPUMemory`.

## Reference

For the threshold rules, the event arguments, and the full list of unsupported cases, read [references/webgl-boost.md](references/webgl-boost.md).
