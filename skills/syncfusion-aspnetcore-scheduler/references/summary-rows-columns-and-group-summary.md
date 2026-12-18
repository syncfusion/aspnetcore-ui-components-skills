# Summary Row, Summary Column, and Group Summary in ASP.NET Core Scheduler

## Table of Contents
- [Overview](#overview)
- [When to Use](#when-to-use)
- [Enabling the Summary Elements](#enabling-the-summary-elements)
- [Summary Row](#summary-row)
- [Summary Column](#summary-column)
- [Group Summary](#group-summary)
- [Filling the Cells with Templates](#filling-the-cells-with-templates)
- [Click Handling and Methods](#click-handling-and-methods)
- [Minimal Working Sample](#minimal-working-sample)
- [Limitations and Validation Guidance](#limitations-and-validation-guidance)
- [Best Practices](#best-practices)

## Overview

The Scheduler draws summary cells along the edges of the content area. The application supplies the values. There are
three summary elements:

- The **summary row** is a row at the bottom of the content area. Each cell covers a time range.
- The **summary column** is a column at the trailing edge of the content area. Each cell covers rows of the time axis.
- The **group summary** turns the parent resource row of a resource level into a summary of its child rows. It applies
  to the timeline views.

The Scheduler calculates the layout and the time range of each cell. The application computes the value in a template.

## When to Use

Suggest these elements when the user needs to:
- Show totals, counts, or capacity per day, hour, or resource.
- Show a per-resource total on a parent row in a timeline view.
- Show a running total under a timeline or down the side of a day or week view.

## Enabling the Summary Elements

Each element is a child of `ejs-schedule`, or of an `e-schedule-view` for one view. Each has an `enable` attribute that
defaults to `false`. Set the unit with a typed enum from `Syncfusion.EJ2.Schedule`:

```cshtml
@using Syncfusion.EJ2.Schedule

<e-schedule-summaryrow enable="true" cellUnit="@SummaryRowCellUnit.Date"></e-schedule-summaryrow>
<e-schedule-summarycolumn enable="true" cellUnit="@SummaryColumnCellUnit.Slot"></e-schedule-summarycolumn>
<e-schedule-groupsummary enable="true" cellUnit="@SummaryRowCellUnit.Hour" resources="@resources"></e-schedule-groupsummary>
```

The view-level tags are `e-schedule-view-summaryrow`, `e-schedule-view-summarycolumn`, and
`e-schedule-view-groupsummary`. When no element is enabled, the Scheduler does not render the summary.

## Summary Row

`e-schedule-summaryrow` (and `e-schedule-view-summaryrow`) has these attributes:

| Attribute | Type | Meaning |
|-----------|------|---------|
| `enable` | bool | Shows the row, with its label cell, at the bottom of the content area. |
| `cellUnit` | `SummaryRowCellUnit` | The time covered by one cell. Values: `Slot`, `Hour`, `Date`, `Week`, `Month`, `Year`. |
| `template` | template id | Template for each row cell. |
| `labelTemplate` | template id | Template for the label cell. |
| `totalTemplate` | template id | Template for the grand total cell. It appears only when `summaryColumn` is also enabled. |

A `cellUnit` that the active view does not allow falls back to the default.

## Summary Column

`e-schedule-summarycolumn` (and `e-schedule-view-summarycolumn`) has these attributes:

| Attribute | Type | Meaning |
|-----------|------|---------|
| `enable` | bool | Shows the column, with its label cell, at the trailing edge of the content area. |
| `cellUnit` | `SummaryColumnCellUnit` | How many time-axis rows one cell covers. Values: `Slot` (default), `MajorSlot`. It applies to the Day, Week, and Work Week views. |
| `template` | template id | Template for each column cell. |
| `labelTemplate` | template id | Template for the label cell. |

The Month view and the timeline views have a fixed unit, so they ignore `cellUnit` for the column.

## Group Summary

`e-schedule-groupsummary` (and `e-schedule-view-groupsummary`) has these attributes:

| Attribute | Type | Meaning |
|-----------|------|---------|
| `enable` | bool | Turns the group summary on. |
| `resources` | `string[]` | Names of the grouped resources whose parent rows show the summary. Use the same array as `group` resources. An unset list uses every level that has child levels. |
| `cellUnit` | `SummaryRowCellUnit` | Time covered by one group summary cell, in the timeline views. |
| `template` | template id | Template for each group summary cell. |

Group summary needs two or more resource levels. It does not apply in group adaptive layout.

## Filling the Cells with Templates

Each summary element takes a `template` id that names a `<script type="text/x-template">` block. The block calls a
JavaScript function with `data`. The Scheduler calls the template once for each cell and passes the cell context:

| Field | Meaning |
|-------|---------|
| `mode` | `Initial` when the layout is drawn and the cells are blank. `Refresh` after the events are rendered. Return values only in `Refresh` mode. |
| `startTime` and `endTime` | Time range of the cell. The end is exclusive. |
| `eventData` | Events in the cell. |
| `resourceData` | Resource of the cell, for group and column cells. |
| `shownDates` | Dates on screen, for the day count. |

```cshtml
<ejs-schedule id="Schedule" ...>
    <e-schedule-summaryrow enable="true" cellUnit="@SummaryRowCellUnit.Hour" template="#rowTemplate"></e-schedule-summaryrow>
    ...
</ejs-schedule>

<script id="rowTemplate" type="text/x-template">
    ${getRowTemplateContent(data)}
</script>

<script type="text/javascript">
    window.getRowTemplateContent = function (args) {
        if (!args || args.mode !== 'Refresh') {
            return '';
        }
        var count = args.eventData ? args.eventData.length : 0;
        return '<div class="summary-value">' + count + '</div>';
    };
</script>
```

Templates build HTML strings. Escape any text that comes from user input before it reaches the string.

## Click Handling and Methods

| Member | Purpose |
|--------|---------|
| `summaryCellClick` | Attribute that names the handler for a click on a summary cell. |
| `renderSummaryCell` | Attribute that names a handler called for each summary cell. Use it for custom rendering in addition to templates. |
| `refreshSummary()` | Refreshes all summary cells, or one cell when an element is passed. |
| `getSummaryCellDetails(element)` | Returns the cell args for a summary cell element. |

Call `refreshSummary()` after the data that the cells depend on changes.

## Minimal Working Sample

```cshtml
@page
@model EJ2CoreSampleBrowser.Pages.Schedule.SummaryBasic
@using Syncfusion.EJ2
@using Syncfusion.EJ2.Schedule

@{
    var resources = new string[] { "Members" };
}

@section ControlsSection {
<div class="col-lg-12 control-section">
    <ejs-schedule id="Schedule" width="100%" height="650px" selectedDate="DateTime.Today"
                  currentView="Day">

        <e-schedule-resources>
            <e-schedule-resource field="MemberId" title="Member" name="Members"
                                 allowMultiple="false" dataSource="@Model.Members" textField="text"
                                 idField="id" colorField="color"></e-schedule-resource>
        </e-schedule-resources>

        <e-schedule-views>
            <e-schedule-view option="Day">
                <e-schedule-view-group resources="@resources"></e-schedule-view-group>
                <e-schedule-view-summaryrow enable="true" cellUnit="@SummaryRowCellUnit.Week"
                                            template="#rowTemplate"></e-schedule-view-summaryrow>
                <e-schedule-view-summarycolumn enable="true"
                                               cellUnit="@SummaryColumnCellUnit.MajorSlot"></e-schedule-view-summarycolumn>
            </e-schedule-view>
        </e-schedule-views>

        <e-schedule-eventsettings dataSource="@Model.EventData"></e-schedule-eventsettings>
    </ejs-schedule>
</div>
}

<script id="rowTemplate" type="text/x-template">
    ${getRowTemplateContent(data)}
</script>
```

Place the `getRowTemplateContent` function from the Filling the Cells section in a `<script type="text/javascript">`
block on the same page. The page model supplies `Members` and `EventData`.

## Limitations and Validation Guidance

- **The application computes values.** The Scheduler does not add up events. Compute each value in the template.
- **Allowed `cellUnit` values differ.** `SummaryRowCellUnit` has `Slot`, `Hour`, `Date`, `Week`, `Month`, and `Year`.
  `SummaryColumnCellUnit` has `Slot` and `MajorSlot`.
- **Group summary needs grouping.** Set `resources` only to grouped resource names with at least two levels.
- **Text is display data.** Escape any text that comes from user input before it reaches a template string.
- **Refresh after changes.** Call `refreshSummary()` after events change outside the Scheduler's own actions.

## Best Practices

1. **Compute only in `Refresh` mode.** `Initial` runs before the events are rendered.
2. **Keep templates small.** The template runs for each visible cell.
3. **Use `summaryCellClick` for drill-down.** Open a list of the events in the clicked cell.
4. **Send totals from the server when the data is large.** Read them in the template instead of scanning every event.
