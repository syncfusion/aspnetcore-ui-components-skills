# Drag Restriction with Resources in ASP.NET Core Scheduler

## Table of Contents
- [Overview](#overview)
- [When to Use](#when-to-use)
- [Enabling Drag Restriction](#enabling-drag-restriction)
- [Restriction Modes](#restriction-modes)
- [Minimal Working Sample](#minimal-working-sample)
- [Limitations and Validation Guidance](#limitations-and-validation-guidance)
- [Best Practices](#best-practices)

## Overview

**Drag restriction** limits what a drag can change when the events are grouped by resources. A user can move an event in
time only, or across resources only. Without a restriction, a drag can change both the time and the resource.

The restriction applies only while the user drags. It does not change the editor window.

## When to Use

Suggest drag restriction when the user needs to:
- Stop users from moving an appointment to another room, team, or machine by accident.
- Let users move an appointment in time, but keep it on the same resource.
- Let users reassign an appointment to another resource, but keep its time.

Do not suggest drag restriction as a security control. It changes drag behavior in the browser only. Validate the
change on the server before saving it.

## Enabling Drag Restriction

Set `eventDragRestriction` on `ejs-schedule` with the typed `EventDragRestriction` enum from the
`Syncfusion.EJ2.Schedule` namespace. The restriction works only with grouped resources, so add `e-schedule-group`:

```cshtml
@using Syncfusion.EJ2.Schedule

<ejs-schedule id="Schedule"
              width="100%"
              height="600px"
              currentView="Week"
              eventDragRestriction="@EventDragRestriction.Time">

    <e-schedule-group resources="@resources"></e-schedule-group>

    ...

</ejs-schedule>
```

Declare `resources` as a `string[]` on the page, for example `var resources = new string[] { "Rooms" };`. The
attribute `resources` takes the array, not a string.

## Restriction Modes

| Value | Behavior |
|-------|----------|
| `EventDragRestriction.None` | The default. The event can move in time and across resources. |
| `EventDragRestriction.Resource` | The event can move across resources only. Its start and end times stay the same. |
| `EventDragRestriction.Time` | The event can move in time only. It stays in its own resource. |

The restriction applies only when the events are grouped by resources through `e-schedule-group`. It has no effect when
the events are not grouped. It also does not apply in group adaptive layout.

## Minimal Working Sample

```cshtml
@page
@model EJ2CoreSampleBrowser.Pages.Schedule.DragRestriction
@using Syncfusion.EJ2
@using Syncfusion.EJ2.Schedule

@{
    var resources = new string[] { "Rooms" };
}

@section ControlsSection {
<div class="col-lg-12 control-section">
    <ejs-schedule id="Schedule"
                  width="100%"
                  height="600px"
                  selectedDate="new DateTime(2026, 3, 25)"
                  currentView="Week"
                  eventDragRestriction="@EventDragRestriction.Time">

        <e-schedule-group resources="@resources"></e-schedule-group>

        <e-schedule-views>
            <e-schedule-view option="Day"></e-schedule-view>
            <e-schedule-view option="Week"></e-schedule-view>
            <e-schedule-view option="TimelineWeek"></e-schedule-view>
        </e-schedule-views>

        <e-schedule-resources>
            <e-schedule-resource field="RoomId"
                                 title="Room"
                                 name="Rooms"
                                 dataSource="@Model.RoomData"
                                 textField="Text"
                                 idField="Id"
                                 colorField="Color">
            </e-schedule-resource>
        </e-schedule-resources>

        <e-schedule-eventsettings dataSource="@Model.EventData"></e-schedule-eventsettings>

    </ejs-schedule>
</div>
}
```

## Limitations and Validation Guidance

- **Three values only.** Use `EventDragRestriction.None`, `Resource`, or `Time`.
- **Grouping is required.** Without `e-schedule-group`, the restriction does nothing.
- **Browser only.** The restriction does not protect the server. Validate the resource and time on the server before
  saving.
- **Restricted axis stays put.** The Scheduler keeps the restricted axis at its original value during the drag, so a
  drop cannot change it.
- **Group adaptive layout.** The restriction does not apply in group adaptive layout.

## Best Practices

1. **Pick the mode from the business rule.** Use `Time` when the resource is fixed, and `Resource` when the time slot is fixed.
2. **Explain the rule in the UI.** A user who cannot drag an event needs a reason, such as a label or a message.
3. **Validate on the server** whenever the resource or the time must not change.
