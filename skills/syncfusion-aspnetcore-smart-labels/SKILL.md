---
name: syncfusion-aspnetcore-smart-labels
description: Guide for Smart Labels in the Syncfusion ASP.NET Core Chart (SfChart). Use this skill when the user mentions enableSmartLabels, smart labels, data label collision, overlapping data labels, labelIntersectAction, RelocateVertically, RelocateHorizontally, smartLabelSettings, label connector lines, seriesOverlapAction, or hiding and moving data labels on a cartesian chart in ASP.NET Core. Trigger for any query about data labels that overlap or need automatic placement in a Chart.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization - Chart Data Labels"
---

# Smart Labels in the ASP.NET Core Chart

Smart Labels move, hide, or connect data labels of cartesian series so that they do not collide. The chart checks each label against the other labels and the series elements. When the default position is taken, it tries other positions and draws a connector line when a label moves away from its point.

## When to Use This Skill

Use this skill when the user needs to:

- Stop data labels from overlapping on a dense Column, Line, Area, or Range chart
- Turn on automatic label placement with `enableSmartLabels`
- Choose what happens on collision with `labelIntersectAction` (hide, trim, or relocate)
- Style the label background, border, or connector line through `smartLabelSettings`
- Hide labels that sit on top of other series with `seriesOverlapAction`
- Understand why a label is missing or was moved

For accumulation charts (pie, funnel, pyramid), the same property name exists with its own behaviour. See the accumulation chart skill. For label text, templates, and basic position, see `syncfusion-aspnetcore-charts` (`references/data-labels.md`).

## API Table

| Member | Level | Type | Default | Purpose |
|--------|-------|------|---------|---------|
| `enableSmartLabels` | Chart | boolean | `false` | Turns on collision avoidance for cartesian series labels |
| `marker.dataLabel.visible` | Series | boolean | `false` | Shows the labels of the series. Path is `series.marker.dataLabel` |
| `marker.dataLabel.labelIntersectAction` | Series | enum | `None` | `None`, `Hide`, `Trim`, `RelocateVertically`, `RelocateHorizontally` |
| `marker.dataLabel.smartLabelSettings` | Series | object | see reference | Background, border, connector, pointer, offset, overlap settings |
| `smartLabelSettings.background` | Label | string | `null` | Fill colour. A label with a background is drawn as a shape with 4 px padding |
| `smartLabelSettings.border` | Label | object | width `1` | Border colour and width |
| `smartLabelSettings.connectorLineStyle` | Label | object | see reference | Colour, width, and dash array of the connector line |
| `smartLabelSettings.pointerShape` | Label | enum | `Arrow` | `Arrow` or `None` |
| `smartLabelSettings.offset` | Label | number | `0.5` | Value from 0 to 1. Documented for `RelocateVertically` |
| `smartLabelSettings.seriesOverlapAction` | Label | enum | `None` | `None` or `Hide`. `Hide` removes labels that overlap any series element |

## Quick Start

The chart turns on Smart Labels, and the series sets `labelIntersectAction` to `RelocateVertically`.

````cshtml
@using Syncfusion.EJ2.Charts

<ejs-chart id="salesChart" enableSmartLabels="true" width="100%" height="420px">
    <e-chart-primaryxaxis valueType="@Syncfusion.EJ2.Charts.ValueType.Category">
    </e-chart-primaryxaxis>
    <e-series-collection>
        <e-series dataSource="@ViewBag.SalesData"
                  type="@Syncfusion.EJ2.Charts.ChartSeriesType.Column"
                  xName="Region"
                  yName="Sales">
            <e-series-marker>
                <e-series-marker-datalabel visible="true"
                                           labelIntersectAction="@Syncfusion.EJ2.Charts.LabelIntersectAction.RelocateVertically">
                </e-series-marker-datalabel>
            </e-series-marker>
        </e-series>
    </e-series-collection>
</ejs-chart>
````

The series label lives under the marker: `series.marker.dataLabel`. The source defines `dataLabel` on `MarkerSettings` (`src/chart/series/chart-series.ts`, line 492), and `Series.marker` is at line 2505. `labelIntersectAction` and `smartLabelSettings` are on `DataLabelSettings`, which the marker's `dataLabel` uses.

Unverified: the tag names `e-series-marker` and `e-series-marker-datalabel`, and the enum names `ChartSeriesType` and `LabelIntersectAction`. This repo's ASP.NET Core charts skill uses `e-series-datalabel` directly under `e-series`, which conflicts with the source path. Verify the tag names against the installed package before shipping. See the Notes section.

## Notes and Pitfalls

- **Default is off.** `enableSmartLabels` defaults to `false` in the source. Some generated API docs list `true`. Set the value explicitly.
- **Set it on the chart and on the series.** `enableSmartLabels` applies at chart level. `labelIntersectAction` applies per series data label.
- **Not applied to stacking charts.** `StackingColumn`, `StackingColumn100`, `StackingBar`, and `StackingBar100` keep the regular stacking label path. PolarRadar charts are also excluded.
- **Missing labels are normal.** A label with no free position is not drawn. Use `Hide`, `Trim`, or a larger chart to see more labels.
- **Range series.** For `RangeArea`, `SplineRangeArea`, `RangeStepArea`, and `RangeColumn`, the upper label goes above the range and the lower label goes below. On an inverted axis the sides swap.
- **Connector lines.** A connector line appears when a relocated label is more than 12 px from its point. Set the connector colour to `transparent` or its width to `0` to hide it.
- **Highlight and selection.** In `Point` and `Cluster` highlight modes, labels that have shapes follow the highlight.
- **Data changes.** `addPoint`, `removePoint`, and `setData` place pending labels again after the redraw.
- **Series path.** Put the label under the marker (`series.marker.dataLabel`), not directly on the series. The tag names `e-series-marker` and `e-series-marker-datalabel` are unverified in this repo.
- **Tag helper names.** The nested `smartLabelSettings` tag helper is not in this repo's skills yet. Use the C# builder or the JavaScript property name until it is verified. See the reference file.

## Reference

For the full property table, the placement search order, and the nested configuration examples, read [references/smart-labels.md](references/smart-labels.md).
