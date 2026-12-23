# Smart Labels Reference (ASP.NET Core Chart)

This reference covers the settings, placement rules, and examples for Smart Labels. The main guide is in [SKILL.md](../SKILL.md).

## Table of Contents

- [How Placement Works](#how-placement-works)
- [Chart Setting](#chart-setting)
- [Series Label Settings](#series-label-settings)
- [smartLabelSettings Reference](#smartlabelsettings-reference)
- [Range Series](#range-series)
- [Unsupported Series Types](#unsupported-series-types)
- [Examples](#examples)
- [Unverified Names](#unverified-names)

## How Placement Works

1. The label draws at its default position when that space is free.
2. If the space is taken, the chart tries the Top, Bottom, Left, Right, Outer, and Inner positions. Each try uses a larger offset.
3. A moved label gets a connector line when the gap to its point is more than 12 px.
4. A label with a background or border colour is drawn as a shape with 4 px of padding.
5. A label with no free position is not drawn.
6. `seriesOverlapAction: Hide` removes any label that overlaps a series element. The column or bar of the label's own point is not counted.

## Chart Setting

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `enableSmartLabels` | boolean | `false` | Enables collision avoidance for cartesian series labels |

## Series Label Settings

The series label is `series.marker.dataLabel`. `marker` is `MarkerSettings` (`src/chart/series/chart-series.ts`, line 377). Its `dataLabel` property (line 492) is a `DataLabelSettings` object, which holds `labelIntersectAction` and `smartLabelSettings`. `Series.marker` is at line 2505.

Unverified: the ASP.NET Core tag names for this path, `e-series-marker` and `e-series-marker-datalabel`. The repo's charts skill shows `e-series-datalabel` directly under `e-series`, which does not match the source path. Confirm the tag names in the installed package.

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `visible` | boolean | `false` | Shows the labels |
| `labelIntersectAction` | enum | `None` | `None`, `Hide`, `Trim`, `RelocateVertically`, `RelocateHorizontally` |
| `smartLabelSettings` | object | see below | Smart label styling and behaviour |

## smartLabelSettings Reference

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `background` | string | `null` | Fill colour of the label shape |
| `border.color` | string | not set | Border colour |
| `border.width` | number | `1` | Border width in px |
| `connectorLineStyle.color` | string | not set | Use `transparent` to hide the connector |
| `connectorLineStyle.width` | number | not set | Use `0` to hide the connector |
| `connectorLineStyle.dashArray` | string | not set | Dash pattern of the connector |
| `pointerShape` | enum | `Arrow` | `Arrow` or `None` |
| `offset` | number | `0.5` | Range 0 to 1. Documented for `RelocateVertically` |
| `seriesOverlapAction` | enum | `None` | `None` or `Hide` |

## Range Series

These series place the upper label above the range and the lower label below it:

- `RangeArea`
- `SplineRangeArea`
- `RangeStepArea`
- `RangeColumn`

On an inverted axis, above and below swap.

## Unsupported Series Types

Smart Labels do not apply to these. They keep the regular label path:

- `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100`
- Charts of type `PolarRadar`

Accumulation charts (pie, funnel, pyramid) have their own `enableSmartLabels`, which defaults to `true` there. That behaviour is documented in the accumulation chart skill.

## Examples

### Hide labels that overlap other series

```cshtml
<ejs-chart id="overlapChart" enableSmartLabels="true" width="100%" height="420px">
    <e-chart-primaryxaxis valueType="@Syncfusion.EJ2.Charts.ValueType.Category">
    </e-chart-primaryxaxis>
    <e-series-collection>
        <e-series dataSource="@ViewBag.Data" type="@Syncfusion.EJ2.Charts.ChartSeriesType.Line"
                  xName="Month" yName="Revenue">
            <e-series-marker>
                <e-series-marker-datalabel visible="true"
                                           labelIntersectAction="@Syncfusion.EJ2.Charts.LabelIntersectAction.Hide">
                </e-series-marker-datalabel>
            </e-series-marker>
        </e-series>
    </e-series-collection>
</ejs-chart>
```

### Style the label shape and hide the connector (tag helper, unverified)

The label settings sit under the series marker. The tag names below are unverified.

```cshtml
<e-series-marker>
    <e-series-marker-datalabel visible="true"
                               labelIntersectAction="@Syncfusion.EJ2.Charts.LabelIntersectAction.RelocateVertically">
        <e-series-marker-datalabel-smartlabelsettings background="#FFFFFF"
                                                      pointerShape="@Syncfusion.EJ2.Charts.PointerShape.None"
                                                      seriesOverlapAction="@Syncfusion.EJ2.Charts.SeriesOverlapAction.Hide">
        </e-series-marker-datalabel-smartlabelsettings>
    </e-series-marker-datalabel>
</e-series-marker>
```

### Style the label shape and hide the connector (C# builder, unverified)

The `Marker(...).DataLabel(...)` builder shape is the expected equivalent. It is not verified against the installed package.

```csharp
// Expected shape only. Confirm the builder methods and class names before use.
series.Marker.DataLabel.Visible = true;
series.Marker.DataLabel.LabelIntersectAction = LabelIntersectAction.RelocateVertically;
series.Marker.DataLabel.SmartLabelSettings.Background = "#FFFFFF";
series.Marker.DataLabel.SmartLabelSettings.Border.Color = "#CCCCCC";
series.Marker.DataLabel.SmartLabelSettings.Border.Width = 1;
series.Marker.DataLabel.SmartLabelSettings.ConnectorLineStyle.Color = "transparent";
series.Marker.DataLabel.SmartLabelSettings.PointerShape = PointerShape.None;
series.Marker.DataLabel.SmartLabelSettings.SeriesOverlapAction = SeriesOverlapAction.Hide;
```

Unverified: the class names `LabelIntersectAction`, `PointerShape`, and `SeriesOverlapAction`, and the property path under `Marker`. Confirm them in the installed `Syncfusion.EJ2.Charts` package before use.

## Unverified Names

These names come from the chart source but are not in this repo's ASP.NET Core skills. Check them against the installed package:

- Tag names `e-series-marker`, `e-series-marker-datalabel`, and the nested smart label tag. None is verified here. The `e-series-datalabel` form in the charts skill conflicts with the source path.
- The C# `series.Marker.DataLabel` property path and its builder form.
- Enum types `LabelIntersectAction`, `ChartSeriesType`, `PointerShape`, and `SeriesOverlapAction` under `Syncfusion.EJ2.Charts`.
- Module requirements for Smart Labels in ASP.NET Core. Not checked against the wrapper or this repo's skills. Confirm before adding any module.
