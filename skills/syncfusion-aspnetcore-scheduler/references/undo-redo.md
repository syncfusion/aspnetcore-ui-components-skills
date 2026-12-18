# Undo and Redo in ASP.NET Core Scheduler

## Table of Contents
- [Overview](#overview)
- [When to Use](#when-to-use)
- [Enabling Undo and Redo](#enabling-undo-and-redo)
- [Methods](#methods)
- [History Entries](#history-entries)
- [Tracking the History in the UI](#tracking-the-history-in-the-ui)
- [Minimal Working Sample](#minimal-working-sample)
- [Limitations and Validation Guidance](#limitations-and-validation-guidance)
- [Best Practices](#best-practices)

## Overview

**Undo and redo** let users reverse their last changes to the events. The Scheduler records each add, edit, delete, drag,
resize, and clipboard action in a history. The application steps back and forth through that history with `undo()` and `redo()`.

The history lives in the browser. It is not saved to the server, and it is lost when the page reloads.

## When to Use

Suggest undo and redo when the user needs to:
- Reverse an accidental drag, resize, delete, or edit.
- Offer undo and redo buttons in the application toolbar.
- Limit how many steps the history keeps.

Do not suggest undo and redo as a replacement for an audit trail or for saving changes on the server.

## Enabling Undo and Redo

Add the `e-schedule-undoredosettings` element inside `ejs-schedule`. Both attributes are plain values:

```cshtml
<e-schedule-undoredosettings enable="true" historyLimit="50"></e-schedule-undoredosettings>
```

| Attribute | Type | Default | Meaning |
|-----------|------|---------|---------|
| `enable` | bool | `false` | Turns the feature on. The Scheduler records actions only when this is `true`. |
| `historyLimit` | number | `100` | The maximum number of actions kept. The oldest actions are removed first. |

## Methods

Call the methods on the Scheduler instance from `ej2_instances[0]`:

| Method | Purpose |
|--------|---------|
| `undo()` | Reverts the last action. |
| `redo()` | Re-applies the last reverted action. |
| `undoAll()` | Reverts every action in the undo history. |
| `redoAll()` | Re-applies every action in the redo history. |
| `clearUndoRedoHistory()` | Empties both stacks. |
| `getUndoRedoHistory()` | Returns `{ undoStack, redoStack }`. The most recent action is the last item of each stack. |

## History Entries

Each history entry has three lists:

| List | Contents |
|------|----------|
| `addedRecords` | Events that the action added. |
| `changedRecords` | Pairs of `before` and `after` values for each changed event. |
| `deletedRecords` | Events that the action deleted. |

## Tracking the History in the UI

When an undo or redo runs, the Scheduler raises `actionComplete` with `requestType` set to `undoAction` or `redoAction`.
Those two values are in addition to the event actions, `eventCreated`, `eventChanged`, and `eventRemoved`. Use them to
refresh the button state:

```javascript
function onActionComplete(args) {
    if (['eventCreated', 'eventChanged', 'eventRemoved', 'undoAction', 'redoAction'].indexOf(args.requestType) > -1) {
        updateToolbarState();
    }
}
```

## Minimal Working Sample

```cshtml
@page
@model EJ2CoreSampleBrowser.Pages.Schedule.UndoRedoHistoryManager
@using Syncfusion.EJ2

<button id="undoBtn" class="e-btn" title="Revert last action" disabled>Undo</button>
<button id="redoBtn" class="e-btn" title="Re-apply reverted action" disabled>Redo</button>
<button id="clearBtn" class="e-btn e-flat" title="Clear all history" disabled>Clear History</button>

<ejs-schedule id="Schedule" width="100%" height="650px" currentView="Week" selectedDate="@Model.BaseDate"
              actionComplete="onActionComplete" created="onCreated">
    <e-schedule-undoredosettings enable="true" historyLimit="50"></e-schedule-undoredosettings>
    <e-schedule-views>
        <e-schedule-view option="Day"></e-schedule-view>
        <e-schedule-view option="Week"></e-schedule-view>
        <e-schedule-view option="TimelineWeek"></e-schedule-view>
        <e-schedule-view option="TimelineMonth"></e-schedule-view>
    </e-schedule-views>
    <e-schedule-eventsettings dataSource="@Model.TeamTaskData"></e-schedule-eventsettings>
</ejs-schedule>

<script type="text/javascript">
    function getScheduleObj() {
        return document.getElementById('Schedule').ej2_instances[0];
    }

    function updateToolbarState() {
        var history = getScheduleObj().getUndoRedoHistory();
        var undoLength = history.undoStack.length;
        var redoLength = history.redoStack.length;
        document.getElementById('undoBtn').disabled = undoLength === 0;
        document.getElementById('redoBtn').disabled = redoLength === 0;
        document.getElementById('clearBtn').disabled = undoLength === 0 && redoLength === 0;
    }

    function onActionComplete(args) {
        if (['eventCreated', 'eventChanged', 'eventRemoved', 'undoAction', 'redoAction'].indexOf(args.requestType) > -1) {
            updateToolbarState();
        }
    }

    function onCreated() {
        document.getElementById('undoBtn').onclick = function () { getScheduleObj().undo(); };
        document.getElementById('redoBtn').onclick = function () { getScheduleObj().redo(); };
        document.getElementById('clearBtn').onclick = function () {
            getScheduleObj().clearUndoRedoHistory();
            updateToolbarState();
        };
        updateToolbarState();
    }
</script>
```

The page model supplies `BaseDate` and `TeamTaskData`.

## Limitations and Validation Guidance

- **Browser only.** Save changes to the server in `actionComplete`, and treat the server as the source of truth.
- **Recorded actions only.** Changes that bypass the Scheduler's actions are not in the history.
- **Limit values.** `historyLimit="0"` keeps every action. Large values use more memory on long sessions.
- **Server checks still apply.** Validate changes on the server the same way as any other edit.

## Best Practices

1. **Set a finite `historyLimit`** for long sessions, such as 50 or 100 steps.
2. **Disable the buttons when a stack is empty.** Read the lengths from `getUndoRedoHistory()`.
3. **Clear the history after a save** with `clearUndoRedoHistory()` when undo must not cross a saved point.
