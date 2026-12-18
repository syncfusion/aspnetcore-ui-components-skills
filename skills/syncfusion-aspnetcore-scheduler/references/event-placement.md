# Event Placement in ASP.NET Core Scheduler

## Table of Contents
- [Overview](#overview)
- [Placement Modes](#placement-modes)
- [Setting the Mode](#setting-the-mode)
- [Default Mode](#default-mode)
- [Supported Views](#supported-views)
- [View-Level Settings](#view-level-settings)
- [Minimal Working Sample](#minimal-working-sample)
- [Limitations and Validation Guidance](#limitations-and-validation-guidance)
- [Best Practices](#best-practices)

## Overview

**Event Placement** decides how an event box is positioned inside a cell. The Scheduler reads the start and end time of
the event. The placement mode then decides whether the box follows those exact times or fills every time slot that it
touches.

Placement does not change the event data, and it does not add space between events. For spacing, use Event Spacing.
Placement is also different from `spannedEventPlacement`, which decides where multi-day events are drawn.

## Placement Modes

The `EventPlacement` enumeration is in the `Syncfusion.EJ2.Schedule` namespace and has two values:

| Value | Behavior |
|-------|----------|
| `EventPlacement.Exact` | The event box starts and ends at its true start and end time. |
| `EventPlacement.Slot` | The event box fills every time slot that it touches. |

Placement applies to the timeline views and the Month view. The other views ignore it.

## Setting the Mode

Set the mode with a typed C# value, not a string. Set `placement` on `e-schedule-eventsettings`. The mode applies to the
whole Scheduler. To use a different mode for one view, see [View-Level Settings](#view-level-settings).

Write the enum with its full namespace, `@Syncfusion.EJ2.Schedule.EventPlacement.Exact`. The short form
`@EventPlacement.Exact` does not resolve, because the samples import only `Syncfusion.EJ2`.

```cshtml
<ejs-schedule id="Schedule"
              width="100%"
              height="550px"
              selectedDate="DateTime.Today"
              currentView="TimelineMonth">

    <e-schedule-views>
        <e-schedule-view option="TimelineMonth"></e-schedule-view>
        <e-schedule-view option="Month"></e-schedule-view>
    </e-schedule-views>

    <e-schedule-eventsettings dataSource="@Model.eventData"
                              placement="@Syncfusion.EJ2.Schedule.EventPlacement.Exact"
                              enableTooltip="true"></e-schedule-eventsettings>

</ejs-schedule>
```

To change the mode from the page, set the value on the Scheduler instance from JavaScript and call `dataBind()`:

```javascript
var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
scheduleObj.eventSettings.placement = 'Slot';
scheduleObj.dataBind();
```

The JavaScript property takes the string name, because it runs on the client. The Razor attribute takes the typed enum.

## Default Mode

When neither the view nor the Scheduler sets a valid value:
- `TimelineDay`, `TimelineWeek`, and `TimelineWorkWeek` use `Exact` when the time scale is enabled. Otherwise they use `Slot`.
- The other applicable views use `Slot`.

Set the mode explicitly when the sample depends on it.

## Supported Views

| View | Placement Applies |
|------|-------------------|
| TimelineDay, TimelineWeek, TimelineWorkWeek, TimelineMonth, TimelineYear | Yes |
| Month | Yes |
| Day, Week, WorkWeek, Agenda, MonthAgenda, Year | No. These views ignore the mode. |

## Minimal Working Sample

```cshtml
@page
@model EJ2CoreSampleBrowser.Pages.Schedule.EventPlacement
@using Syncfusion.EJ2

@section ControlsSection {
<div class="col-lg-9 control-section">
    <ejs-schedule id="Schedule" width="100%" height="650px" selectedDate="DateTime.Today"
                  currentView="TimelineMonth">
        <e-schedule-views>
            <e-schedule-view option="TimelineMonth"></e-schedule-view>
            <e-schedule-view option="Month"></e-schedule-view>
        </e-schedule-views>
        <e-schedule-eventsettings dataSource="@Model.eventData"
                                  placement="@Syncfusion.EJ2.Schedule.EventPlacement.Exact"
                                  enableTooltip="true"></e-schedule-eventsettings>
    </ejs-schedule>
</div>

<div class="col-lg-3 property-section">
    <ejs-checkbox id="exact-placement" change="onChange" checked="true" label="Exact Placement"></ejs-checkbox>
</div>
}

<script type="text/javascript">
    function onChange(args) {
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        scheduleObj.eventSettings.placement = args.checked ? 'Exact' : 'Slot';
        scheduleObj.dataBind();
    }
</script>
```

The page model supplies `EventData`, with `StartTime` and `EndTime` set on each event.

## View-Level Settings

A view can set its own placement with `eventPlacement` on `e-schedule-view`. The rule is:

1. If the view sets a valid `eventPlacement`, that value is used for the view.
2. Otherwise the `placement` of `e-schedule-eventsettings` is used.
3. If neither is set, the default in the section above applies.

An invalid value is ignored, and the Scheduler logs a warning. A view-level value therefore hides later changes to the
Scheduler-level value for that view.

```cshtml
<e-schedule-views>
    <e-schedule-view option="TimelineMonth" eventPlacement="@Syncfusion.EJ2.Schedule.EventPlacement.Slot"></e-schedule-view>
    <e-schedule-view option="Month"></e-schedule-view>
</e-schedule-views>
```

In this example TimelineMonth uses `Slot`. Month has no view value, so it uses the Scheduler-level `placement`. Set the
attribute with the typed enum, as in the Setting the Mode section. For fixed rows on a single view, see the
[Fixed Rows reference](fixed-rows.md).

## Limitations and Validation Guidance

- **Two values only.** Use `EventPlacement.Exact` or `EventPlacement.Slot`. `SpannedEventPlacement` has its own values and does not apply here.
- **Narrow boxes.** With `Exact`, a short event can look narrow. Use `Slot` when narrow boxes are hard to read or click.
- **Data is not changed.** The mode changes only how the box is drawn and sized.

## Best Practices

1. **Set the mode in one place for each view.** Use the Scheduler-level value for the common case, and the view-level
   value only for an exception.
2. **Choose `Exact` for timeline planning.** Users see the real duration of each appointment.
3. **Choose `Slot` for dense month or timeline grids.** Every event gets a clickable area.
4. **Test with the shortest event in the data.** Short events show the largest difference between the two modes.
