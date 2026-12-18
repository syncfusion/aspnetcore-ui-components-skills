# Fixed Rows in ASP.NET Core Scheduler

## Table of Contents
- [Overview](#overview)
- [When to Use](#when-to-use)
- [Enabling Fixed Rows](#enabling-fixed-rows)
- [Marking Rows as Fixed in Data](#marking-rows-as-fixed-in-data)
- [Separator Settings](#separator-settings)
- [User Pin and Unpin](#user-pin-and-unpin)
- [Action Events](#action-events)
- [Reading the Fixed Rows](#reading-the-fixed-rows)
- [View-Level Fixed Rows](#view-level-fixed-rows)
- [Minimal Working Sample](#minimal-working-sample)
- [Limitations and Validation Guidance](#limitations-and-validation-guidance)
- [Best Practices](#best-practices)

## Overview

**Fixed rows** keep chosen resource rows at the top of the timeline content area. The fixed region stays in view while the
other rows scroll vertically. Use fixed rows to keep important rooms, teams, or machines visible while the user scrolls.

Fixed rows apply only to the timeline views. The fixed state can come from the data, and users can pin and unpin rows at
run time from a control in the resource header.

## When to Use

Suggest fixed rows when the user needs to:
- Keep one or more resource rows visible at the top of a timeline view.
- Let users pin and unpin rows with a control in the resource header.
- Set the initial fixed rows from a field in the resource data.

Do not suggest fixed rows for Day, Week, Month, or Agenda views.

## Enabling Fixed Rows

Configure fixed rows with the `e-group-fixedrows` element inside `e-schedule-group`. The parent group names the grouped
resources in a `string[]`:

```cshtml
<e-schedule-group resources="@resources">
    <e-group-fixedrows enable="true" showSeparator="true"></e-group-fixedrows>
</e-schedule-group>
```

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `enable` | bool | `false` | Turns the fixed region on. |
| `showSeparator` | bool | `true` | Shows or hides the plain separator under the fixed region. |
| `separatorTemplate` | template id | none | Replaces the whole separator with one full-width row. |
| `separatorPanelTemplate` | template id | none | Template for the part under the resource column. |
| `separatorTimeTemplate` | template id | none | Template for the part under the time slots. |

To set fixed rows for one view, use `e-view-group-fixedrows` inside `e-schedule-view-group`, as described in
[View-Level Fixed Rows](#view-level-fixed-rows).

## Marking Rows as Fixed in Data

Map the field with `fixedField` on `e-schedule-resource`. The default field name is `Fixed`. The Scheduler reads the field
and never writes the fixed state back to the data.

```cshtml
<e-schedule-resource field="MemberId"
                     title="Team Member"
                     name="Members"
                     dataSource="@Model.ResourceData"
                     textField="Text"
                     idField="Id"
                     colorField="Color"
                     fixedField="Fixed">
</e-schedule-resource>
```

When a parent resource row is fixed, its whole subtree is fixed with it.

## Separator Settings

The separator is a strip between the fixed region and the scrolling region. It appears only while at least one fixed row is
visible.

| Option | Purpose |
|--------|---------|
| `showSeparator` | Shows or hides the plain separator. |
| `separatorTemplate` | Replaces the whole strip with one full-width row. |
| `separatorPanelTemplate` | Customizes the part under the resource column. It does not scroll horizontally. |
| `separatorTimeTemplate` | Customizes the part under the time slots. It scrolls horizontally with the time axis. |

## User Pin and Unpin

Add a pin control to the resource header with `resourceHeaderTemplate` on `ejs-schedule`. The template receives the
resource data and the state fields directly, as `data` fields:

| Field | Meaning |
|-------|---------|
| `isFixed` | `true` when the row is fixed. |
| `resourceData` | The resource record, such as `resourceData.Text`. |
| `canPin` | `true` when the row can be pinned now. |
| `canUnpin` | `true` when the row can be unpinned now. |
| `path` | Names of the parent rows. |
| `pin()` | Pins the row and its subtree. |
| `unpin()` | Returns the fixed block to the scrolling region. |

A template script cannot call `pin()` or `unpin()` from an inline `onclick` string, because those functions belong to the
row context. Save the context when the template renders, and call its functions from a page handler. The pattern is:

```cshtml
<ejs-schedule id="Schedule" resourceHeaderTemplate="#resourceHeaderTemplate" ...>
    ...
</ejs-schedule>

<script id="resourceHeaderTemplate" type="text/x-template">
    ${registerFrozenRowContext(data)}
    <span class="member-fav ${if(isFixed)}pinned${/if}"
          data-member-id="${resourceData.Id}" role="button" tabindex="0">
        ${if(isFixed)}Unpin${else}Pin${/if}
    </span>
    <span class="member-name">${resourceData.Text}</span>
</script>

<script type="text/javascript">
    var frozenRowContexts = {};

    function registerFrozenRowContext(data) {
        if (data && data.resourceData) {
            frozenRowContexts[data.resourceData.Id] = data;
        }
        return '';
    }

    document.addEventListener('click', function (event) {
        var target = event.target.closest('#Schedule .member-fav');
        if (!target) {
            return;
        }
        var context = frozenRowContexts[target.getAttribute('data-member-id')];
        if (!context) {
            return;
        }
        if (target.classList.contains('pinned')) {
            context.unpin();
        } else {
            context.pin();
        }
    });
</script>
```

A user pin or unpin stays in effect until the `fixedField` value of that row changes in the data.

## Action Events

Pin and unpin raise action events through `actionBegin` and `actionComplete`. Check `args.requestType`:

| `requestType` | When it is raised |
|---------------|-------------------|
| `resourceFix` | Before a row is pinned. Set `args.cancel = true` in `actionBegin` to stop it. |
| `resourceFixed` | After a row is pinned. |
| `resourceUnfix` | Before a row is unpinned. Set `args.cancel = true` in `actionBegin` to stop it. |
| `resourceUnfixed` | After a row is unpinned. |

The args include `cause`, `isUserInitiated`, `fixedResources`, `fixedIndex`, `previousFixedResources`, and
`currentFixedResources`.

```cshtml
<ejs-schedule id="Schedule" actionBegin="onActionBegin" ...>
    ...
</ejs-schedule>

<script type="text/javascript">
    function onActionBegin(args) {
        if (args.requestType !== 'resourceFix') {
            return;
        }
        var scheduleObj = document.getElementById('Schedule').ej2_instances[0];
        if (scheduleObj.getFixedResources().length >= 3) {
            args.cancel = true;
        }
    }
</script>
```

## Reading the Fixed Rows

Call `getFixedResources()` on the Scheduler instance to read the fixed rows. It returns an empty list in non-timeline views,
when `enable` is `false` for the active view, or when the fixed-rows module is not loaded.

To read or set the scroll position of the fixed region, use the `Fixed` region in [Scroll Tracker](scroll-tracker.md).

## View-Level Fixed Rows

`e-view-group-fixedrows` sits inside the `e-schedule-view-group` of one view. It takes the same attributes as
`e-group-fixedrows`. Its settings apply only while that view is active, and the Scheduler-level fixed rows do not apply to
that view.

```cshtml
<e-schedule-views>
    <e-schedule-view option="TimelineMonth">
        <e-schedule-view-group resources="@resources">
            <e-view-group-fixedrows enable="true" showSeparator="true"></e-view-group-fixedrows>
        </e-schedule-view-group>
    </e-schedule-view>
    <e-schedule-view option="Month"></e-schedule-view>
</e-schedule-views>
```

The fixed state of each row still comes from `fixedField` on `e-schedule-resource`. Fixed rows apply to the timeline
views only.

## Minimal Working Sample

```cshtml
@page
@model EJ2CoreSampleBrowser.Pages.Schedule.FrozenRows
@using Syncfusion.EJ2
@using Syncfusion.EJ2.Schedule

@{
    var resources = new string[] { "Members" };
}

@section ControlsSection {
<div class="col-lg-12 control-section">
    <ejs-schedule id="Schedule" width="100%" height="650px" selectedDate="@Model.SelectedDate"
                  currentView="TimelineWeek" resourceHeaderTemplate="#resourceHeaderTemplate">

        <e-schedule-group resources="@resources">
            <e-group-fixedrows enable="true" showSeparator="true"></e-group-fixedrows>
        </e-schedule-group>

        <e-schedule-views>
            <e-schedule-view option="TimelineDay"></e-schedule-view>
            <e-schedule-view option="TimelineWeek"></e-schedule-view>
        </e-schedule-views>

        <e-schedule-resources>
            <e-schedule-resource dataSource="@Model.ResourceData" field="MemberId" title="Team Member"
                                 name="Members" textField="Text" idField="Id" colorField="Color"
                                 fixedField="Fixed"></e-schedule-resource>
        </e-schedule-resources>

        <e-schedule-eventsettings dataSource="@Model.EventData"></e-schedule-eventsettings>
    </ejs-schedule>
</div>
}
```

The page needs the header template and handler from the previous section. The page model supplies `ResourceData`
(with `Fixed` set on the rows to start pinned) and `EventData`.

## Limitations and Validation Guidance

- **Timeline views only.** Do not add `e-group-fixedrows` to Day, Week, Month, or Agenda views.
- **Grouping is required.** The `resources` attribute on the group must name the grouped resources.
- **Per-view state.** Each view reads its own fixed rows setting.
- **Data is read only.** The Scheduler never writes the fixed state back to `fixedField`. Save the state in
  `actionComplete` if the application needs it.
- **Limit in the handler.** A limit on the number of pinned rows is enforced in `actionBegin`, not by the Scheduler.

## Best Practices

1. **Keep the fixed set small.** Two or three rows keep the scrolling area useful.
2. **Use `fixedField` for the default state.** Let users change it at run time with the header template.
3. **Cancel only with a reason.** Set `args.cancel = true` only when a business rule blocks the change.
4. **Validate on the server.** Check fixed state changes before saving them.
