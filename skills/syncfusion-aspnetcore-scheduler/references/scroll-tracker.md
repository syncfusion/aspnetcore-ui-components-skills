# Scroll Tracker and Partner Schedulers in ASP.NET Core Scheduler

## Table of Contents
- [Overview](#overview)
- [When to Use](#when-to-use)
- [Enabling Scroll Tracker](#enabling-scroll-tracker)
- [Reading and Setting the Scroll Position](#reading-and-setting-the-scroll-position)
- [Scrolling to a Target](#scrolling-to-a-target)
- [The scrollChange Event](#the-scrollchange-event)
- [Minimal Working Sample: Two Synchronized Schedulers](#minimal-working-sample-two-synchronized-schedulers)
- [Limitations and Validation Guidance](#limitations-and-validation-guidance)
- [Best Practices](#best-practices)

## Overview

The Scroll Tracker reports the scroll position of the Scheduler and lets the application set it. Use it to keep two
Schedulers in step, for example a partner view that shows the same resources and dates. It can also scroll a Scheduler to
a date, a resource, or an event.

The scroll methods are called on the Scheduler instance. The `scrollChange` event is an attribute that names a handler.

## When to Use

Suggest the scroll tracker when the user needs to:
- Keep two or more timeline views scrolled to the same position.
- Scroll a Scheduler to a given date, resource, or event from a button or a list.
- Save and restore the scroll position of a Scheduler.

## Enabling Scroll Tracker

The scroll tracker needs no child element on `ejs-schedule`. Its API is available on the Scheduler instance:

| Member | Kind | Purpose |
|--------|------|---------|
| `getScrollPosition()` | Method | Reads the scroll position of a region. |
| `setScrollPosition()` | Method | Sets the scroll position of a region. |
| `scrollToTarget()` | Method | Scrolls to a date, resource, or event. |
| `scrollChange` | Event attribute | Names the handler that runs when the scroll position changes. |

Get the instance with `document.getElementById('Schedule').ej2_instances[0]`, as in the samples below.

## Reading and Setting the Scroll Position

| Method | Purpose |
|--------|---------|
| `getScrollPosition(region?)` | Returns `{ top, left }` in CSS pixels. The default region is `Content`. |
| `setScrollPosition({ top, left, region })` | Sets the offset of a region. Omit `top` or `left` to keep the current value. |

Offsets are measured from the start edge, so `left` also works in right-to-left layouts.

| Region | Meaning |
|--------|---------|
| `Content` | The main scrollable content area. |
| `Fixed` | The fixed-rows region of the timeline views. See [Fixed Rows](fixed-rows.md). |
| `AgendaList` | The event list under the grid in Month Agenda. |

```javascript
var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
var position = scheduleObj.getScrollPosition();
scheduleObj.setScrollPosition({ top: 0, left: position.left });
```

## Scrolling to a Target

`scrollToTarget(options)` scrolls to the first match of these options:

| Option | Meaning |
|--------|---------|
| `date` | Scrolls to the column or row that contains the date. |
| `resourceId` | Scrolls to the resource with this ID. |
| `groupName` | The group name of the resource, used with `resourceId`. |
| `eventId` | Scrolls to the event with this ID. |
| `eventStart` | Helps locate an event that is not loaded yet. |
| `navigate` | When `true` (the default), navigates to the date if it is outside the current range. |

```javascript
scheduleObj.scrollToTarget({ date: new Date(2026, 2, 25, 9, 0) });
```

## The scrollChange Event

`scrollChange` is raised at most once per frame while the content scrolls, and once more with `isSettled: true` when
scrolling stops. Name the handler in the attribute:

```cshtml
<ejs-schedule id="Scheduler1" scrollChange="onScrollChange1" ...>
```

| Argument | Meaning |
|----------|---------|
| `position` | The current `{ top, left }`. |
| `previousPosition` | The previous `{ top, left }`. |
| `region` | The region that changed: `Content`, `Fixed`, or `AgendaList`. |
| `isSettled` | `true` when the position has stopped changing. |
| `cause` | Why it changed: `User`, `Programmatic`, `Navigation`, or `Layout`. |

## Minimal Working Sample: Two Synchronized Schedulers

Each Scheduler forwards its scroll position to the other one. A flag stops the forwarded change from being sent back.

```cshtml
@page
@model EJ2CoreSampleBrowser.Pages.Schedule.PartnerScheduler
@using Syncfusion.EJ2

@{
    var resourceNames = new string[] { "Projects" };
}

@section ControlsSection {
<div class="control-section">
    <ejs-schedule id="Scheduler1" width="100%" height="375px" selectedDate="@Model.SelectedDate"
                  currentView="TimelineWeek" scrollChange="onScrollChange1">
        <e-schedule-views>
            <e-schedule-view option="TimelineWeek"></e-schedule-view>
        </e-schedule-views>
        <e-schedule-group resources="@resourceNames"></e-schedule-group>
        <e-schedule-resources>
            <e-schedule-resource dataSource="@Model.Schedule1Resources" field="ResourceId" title="Resource"
                                 name="Projects" textField="Text" idField="Id" colorField="Color"></e-schedule-resource>
        </e-schedule-resources>
        <e-schedule-eventsettings dataSource="@Model.Events"></e-schedule-eventsettings>
    </ejs-schedule>

    <ejs-schedule id="Scheduler2" width="100%" height="300px" selectedDate="@Model.SelectedDate"
                  currentView="TimelineWeek" scrollChange="onScrollChange2">
        <e-schedule-views>
            <e-schedule-view option="TimelineWeek"></e-schedule-view>
        </e-schedule-views>
        <e-schedule-group resources="@resourceNames"></e-schedule-group>
        <e-schedule-resources>
            <e-schedule-resource dataSource="@Model.Schedule2Resources" field="ResourceId" title="Resource"
                                 name="Projects" textField="Text" idField="Id" colorField="Color"></e-schedule-resource>
        </e-schedule-resources>
        <e-schedule-eventsettings dataSource="@Model.Events"></e-schedule-eventsettings>
    </ejs-schedule>
</div>
}

<script type="text/javascript">
    var isScheduler1Syncing = false;
    var isScheduler2Syncing = false;

    function getScheduler(id) {
        return document.getElementById(id).ej2_instances[0];
    }

    function syncScroll(args, target) {
        target.setScrollPosition({ region: args.region, top: args.position.top, left: args.position.left });
    }

    function onScrollChange1(args) {
        if (isScheduler2Syncing) { return; }
        isScheduler1Syncing = true;
        syncScroll(args, getScheduler('Scheduler2'));
        window.requestAnimationFrame(function () { isScheduler1Syncing = false; });
    }

    function onScrollChange2(args) {
        if (isScheduler1Syncing) { return; }
        isScheduler2Syncing = true;
        syncScroll(args, getScheduler('Scheduler1'));
        window.requestAnimationFrame(function () { isScheduler2Syncing = false; });
    }
</script>
```

The page model supplies `Events` and the two resource lists. The guard flags stop each Scheduler from answering the other.

## Limitations and Validation Guidance

- **Frequent events.** `scrollChange` runs often during scrolling. Keep the handler short.
- **Echo guard.** `setScrollPosition` on the other Scheduler raises its own `scrollChange`. Keep the guard flag.
- **Known regions only.** Use `Content`, `Fixed`, and `AgendaList`.
- **Known options only.** Pass only the options in the `scrollToTarget` table.

## Best Practices

1. **Forward only the position.** Pass `region`, `top`, and `left` to the partner, and nothing else.
2. **Save only settled positions.** Store the scroll position when `isSettled` is `true`.
3. **Use `scrollToTarget` for jumps.** Use `setScrollPosition` for exact offsets.
4. **Use the same date and view** on both Schedulers when the synchronization is meant to compare them.
