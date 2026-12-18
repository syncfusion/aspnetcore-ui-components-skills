# Event Spacing in ASP.NET Core Scheduler

## Table of Contents
- [Overview](#overview)
- [Enabling Event Spacing](#enabling-event-spacing)
- [Spacing Properties](#spacing-properties)
- [View-Level Override](#view-level-override)
- [Changing Spacing at Run Time](#changing-spacing-at-run-time)
- [Supported Views](#supported-views)
- [Minimal Working Sample](#minimal-working-sample)
- [Limitations and Validation Guidance](#limitations-and-validation-guidance)
- [Best Practices](#best-practices)

## Overview

**Event Spacing** sets the space between events and the space kept free at the start and end of each track. A track is a
day column in the Day, Week, and Work Week views. In the all-day row, Month, and the timeline views, a track is a level of
the layout. Use event spacing to give stacked events room, or to keep a margin at the edges of a track.

Event spacing only changes the space around events. It does not move an event on the time axis. To reserve preparation or
cleanup time that must take part in conflict detection, use Event Buffer instead.

## Enabling Event Spacing

Add the `e-schedule-eventspacing` child element inside `ejs-schedule`. It accepts three numeric attributes:

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `gap` | number | `null` | Space between two adjacent events on the stacking axis. It is not added before the first or after the last event. |
| `leadingSpace` | number | `null` | Space reserved before the first column or level of a track. |
| `trailingSpace` | number | `null` | Space reserved after the last column or level. |

```cshtml
<ejs-schedule id="Schedule"
              width="100%"
              height="650px"
              selectedDate="DateTime.Today"
              currentView="Week">

    <e-schedule-eventspacing gap="4" leadingSpace="8" trailingSpace="8"></e-schedule-eventspacing>

    <e-schedule-views>
        <e-schedule-view option="Day"></e-schedule-view>
        <e-schedule-view option="Week"></e-schedule-view>
        <e-schedule-view option="Month"></e-schedule-view>
        <e-schedule-view option="TimelineWeek"></e-schedule-view>
    </e-schedule-views>

    <e-schedule-eventsettings dataSource="@Model.EventData"></e-schedule-eventsettings>

</ejs-schedule>
```

Rules that apply to every attribute:
- A missing value or `null` uses the built-in space of the view.
- A value of `0` removes the space.
- Negative values and values that are not numbers are treated as `0`.

## Spacing Properties

The values are in pixels. The Scheduler reads each field on its own, so a view can set `gap` and leave `leadingSpace`
and `trailingSpace` to the Scheduler-level values.

## View-Level Override

Put `e-schedule-view-eventspacing` inside one `e-schedule-view` to override the Scheduler value for that view only:

```cshtml
<e-schedule-views>
    <e-schedule-view option="Week">
        <e-schedule-view-eventspacing gap="2"></e-schedule-view-eventspacing>
    </e-schedule-view>
    <e-schedule-view option="TimelineWeek"></e-schedule-view>
</e-schedule-views>
```

The Week view uses `gap="2"`. Its `leadingSpace` and `trailingSpace` use the Scheduler values.

## Changing Spacing at Run Time

Bind a control to the spacing, then replace the `eventSpacing` object on the instance and call `dataBind()`. Copy the
other two fields from the current object so that they keep their values:

```cshtml
<ejs-slider id="gap-slider" min="0" max="10" step="2" value="4" type="MinRange" change="onGapChange"></ejs-slider>

<script type="text/javascript">
    function onGapChange(args) {
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        scheduleObj.eventSpacing = Object.assign({}, scheduleObj.eventSpacing, { gap: args.value });
        scheduleObj.dataBind();
    }
</script>
```

Use the same pattern for `leadingSpace` and `trailingSpace`.

## Supported Views

| View | Applies Spacing |
|------|-----------------|
| Day, Week, WorkWeek | Yes. The stacking axis is the day column. |
| Month | Yes |
| TimelineDay, TimelineWeek, TimelineWorkWeek, TimelineMonth, TimelineYear | Yes |
| All-day row | Yes. The track is the all-day row. |
| Agenda, Year, MonthAgenda | No. These views ignore the values. |

## Minimal Working Sample

```cshtml
@page
@model EJ2CoreSampleBrowser.Pages.Schedule.EventSpacing
@using Syncfusion.EJ2

@section ControlsSection {
<div class="col-lg-12 control-section">
    <ejs-schedule id="Schedule" width="100%" height="650px" currentView="Week"
                  selectedDate="DateTime.Today">
        <e-schedule-eventspacing gap="4" leadingSpace="4" trailingSpace="4"></e-schedule-eventspacing>
        <e-schedule-eventsettings dataSource="@Model.eventData"></e-schedule-eventsettings>
    </ejs-schedule>
</div>
}
```

## Limitations and Validation Guidance

- **Pixels only.** The attributes take numbers in pixels. Do not pass percentages or CSS units.
- **Spacing never moves time.** The start and end times of an event do not change.
- **Views that ignore spacing.** Agenda, Year, and MonthAgenda look the same with or without spacing.
- **`0` is not `null`.** `0` removes the space. A missing value keeps the built-in space of the view.

## Best Practices

1. **Set the Scheduler-level values first.** Add per-view overrides only for views that need a different look.
2. **Keep `gap` small.** Large gaps make dense days hard to scan.
3. **Use Event Buffer for reserved time.** Spacing is visual only.
4. **Validate values on the server** when they come from user settings.
