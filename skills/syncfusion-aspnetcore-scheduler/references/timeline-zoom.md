# Timeline Zoom in ASP.NET Core Scheduler

## Table of Contents
- [Overview](#overview)
- [When to Use](#when-to-use)
- [Defining Zoom Levels](#defining-zoom-levels)
- [Selecting a Zoom Level](#selecting-a-zoom-level)
- [Supported Views](#supported-views)
- [Minimal Working Sample](#minimal-working-sample)
- [Limitations and Validation Guidance](#limitations-and-validation-guidance)
- [Best Practices](#best-practices)

## Overview

**Timeline zoom** lets users move between several levels of detail in a timeline view. Each level is a zoom level, which
is a set of view options such as the timeline view, the cell width, and the virtual scrolling setting. Users change the
level by setting a property, and the Scheduler applies the zoom level that the key names.

Timeline zoom is enabled when `zoomLevels` contains at least one zoom level. It works only on the timeline views.

## When to Use

Suggest timeline zoom when the user needs to:
- Switch between a year, month, week, and day overview of the same resources.
- Provide a fixed set of zoom steps that the application controls.

Do not suggest timeline zoom for the Day, Week, Month, or Agenda views.

## Defining Zoom Levels

Define the levels in `e-schedule-zoomlevels`. Each `e-schedule-zoomlevel` needs a unique `key`. Its `option` takes the
typed `TimelineView` enum from `Syncfusion.EJ2.Schedule`:

```cshtml
@using Syncfusion.EJ2.Schedule

<e-schedule-zoomlevels>
    <e-schedule-zoomlevel key="month-compact" option="@TimelineView.TimelineMonth" displayName="Month"
                          cellWidth="50" allowVirtualScrolling="true"></e-schedule-zoomlevel>
    <e-schedule-zoomlevel key="week-medium" option="@TimelineView.TimelineWeek" displayName="Week"
                          cellWidth="80" allowVirtualScrolling="true"></e-schedule-zoomlevel>
    <e-schedule-zoomlevel key="day-wide" option="@TimelineView.TimelineDay" displayName="Day"
                          cellWidth="120" allowVirtualScrolling="true"></e-schedule-zoomlevel>
</e-schedule-zoomlevels>
```

The order matters. The first level is the broadest, and the last level is the finest. Keep the list in that order so
that the levels run from broad to fine.

The `TimelineView` enum has these values: `TimelineDay`, `TimelineWeek`, `TimelineWorkWeek`, `TimelineMonth`, and
`TimelineYear`.

## Selecting a Zoom Level

`zoomLevel` holds the `key` of the active level. It is a string, because it names a key, not an enum value.

- When `zoomLevel` is not set, the first valid level is selected.
- When `zoomLevel` names a key that is not in `zoomLevels`, the Scheduler logs a warning and uses the first valid level.

```cshtml
<ejs-schedule id="Schedule" zoomLevel="week-medium" ...>
    ...
</ejs-schedule>
```

To change the level from the page, set the property on the instance and call `dataBind()`:

```javascript
var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
scheduleObj.zoomLevel = 'day-wide';
scheduleObj.dataBind();
```

Read `zoomLevel` from the instance when the application needs the active level.

## Supported Views

The `name` of a zoom level must be one of the timeline views. Other views cannot be used as a zoom level.

| View | Can Be a Zoom Level |
|------|---------------------|
| TimelineDay, TimelineWeek, TimelineWorkWeek, TimelineMonth, TimelineYear | Yes |
| Day, Week, WorkWeek, Month, Agenda, MonthAgenda, Year | No |

## Minimal Working Sample

```cshtml
@page
@model EJ2CoreSampleBrowser.Pages.Schedule.TimelineZoom
@using Syncfusion.EJ2
@using Syncfusion.EJ2.Schedule

@section ControlsSection {
<div class="col-lg-12 control-section">
    <button type="button" class="e-btn" onclick="zoomToDay()">Zoom to day</button>

    <ejs-schedule id="Schedule" width="100%" height="600px" selectedDate="DateTime.Today"
                  zoomLevel="week-medium">

        <e-schedule-zoomlevels>
            <e-schedule-zoomlevel key="month-compact" option="@TimelineView.TimelineMonth" displayName="Month"
                                  cellWidth="50" allowVirtualScrolling="true"></e-schedule-zoomlevel>
            <e-schedule-zoomlevel key="week-medium" option="@TimelineView.TimelineWeek" displayName="Week"
                                  cellWidth="80" allowVirtualScrolling="true"></e-schedule-zoomlevel>
            <e-schedule-zoomlevel key="day-wide" option="@TimelineView.TimelineDay" displayName="Day"
                                  cellWidth="120" allowVirtualScrolling="true"></e-schedule-zoomlevel>
        </e-schedule-zoomlevels>

        <e-schedule-eventsettings dataSource="@Model.EventData"></e-schedule-eventsettings>

    </ejs-schedule>
</div>
}

<script type="text/javascript">
    function zoomToDay() {
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        scheduleObj.zoomLevel = 'day-wide';
        scheduleObj.dataBind();
    }
</script>
```

## Limitations and Validation Guidance

- **Unique keys.** Every `key` must be unique. Duplicate keys make the selection ambiguous.
- **Known key only.** Set `zoomLevel` only to a `key` that exists in `zoomLevels`.
- **Timeline views only.** A zoom level can name a timeline view. The Scheduler switches to the view that the level names.
- **Time scale.** Set time scale options on the view or on the Scheduler, not on a zoom level.
- **No zoom event.** The wrapper does not expose a zoom-change event. Read `zoomLevel` from the instance when needed.

## Best Practices

1. **Keep the list short.** Three to five levels cover most cases.
2. **Enable `allowVirtualScrolling`** on the levels that show many resources or many days.
3. **Use readable keys**, such as `week-medium`, so that buttons and saved settings stay readable.
4. **Read `zoomLevel` before saving it.** Store the active key only when it must survive a reload.
