# Plans, Checkpoints and Tool-Call Controls in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Agent Plans](#agent-plans)
- [Showing Plan Progress](#showing-plan-progress)
- [Checkpoints](#checkpoints)
- [Restoring a Checkpoint](#restoring-a-checkpoint)
- [Reviewing Proposed Changes](#reviewing-proposed-changes)
- [Tool-Call Controls](#tool-call-controls)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

For multi-step work the assistant keeps a plan, shows its progress, records checkpoints that the user can restore, and asks for a decision on proposed file changes. The UG pages are **Agent and Model Settings** (agent plans), **Checkpoints** and **Permission Modes** (tool-call controls).

## Agent Plans

The `planning` property turns on the plan function. The model then keeps a plan through the built-in `update_plan` function.

| Value | Behavior |
|-------|----------|
| `true` | The model keeps a plan. |
| `{ approval: true }` | The model keeps a plan and waits for the user to approve the first plan. |
| `null` (default) | The provider's `planning` option is used. |

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      planning="true"
                      showPlanProgress="true"
                      planChanged="onPlanChanged"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPlanChanged(args) {
        // args.eventName is planUpdated or planDecision
        console.log(args.eventName, args.payload);
    }
</script>
```

Plans come from the assistant. The host has no public method to add a plan to a response.

## Showing Plan Progress

`showPlanProgress` (default `true`) keeps the progress of the current plan visible above the prompt input. The `planChanged` event is raised when a plan is created, updated, approved, edited or rejected; `args.eventName` is `planUpdated` or `planDecision`.

## Checkpoints

Set `showCheckpoints` (default `false`) to show checkpoints in responses with a **Restore** action, and to enable the `/rewind` command in the prompt input.

A checkpoint is recorded by a tool while it runs. The UG describes `context.checkpoint(label, checkpointId)`; the source exposes the same action as `addCheckpoint(label, checkpointId)` on the response writer of the `promptRequest` arguments. There is no public method to add a checkpoint from the host outside a tool.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      showCheckpoints="true"
                      checkpointRestore="onCheckpointRestore"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onCheckpointRestore(args) {
        // Set args.cancel = true to keep the current changes
        console.log(args.checkpointId, args.label);
    }
</script>
```

## Restoring a Checkpoint

`restoreCheckpoint(checkpointId)` restores a checkpoint of the open conversation by id. It returns a `Promise<boolean>` that is `true` when the checkpoint was restored.

```razor
<script>
    function restoreLast(id) {
        assistObj.restoreCheckpoint(id).then(function (restored) {
            console.log('Restored:', restored);
        });
    }
</script>
```

The `checkpointRestore` event is raised before the restore. Its arguments contain `messageId`, `checkpointId`, `label` and `cancel`. Set `cancel` to `true` to keep the changes.

## Reviewing Proposed Changes

When the assistant proposes a change to a file, the response shows a diff card with the file path, the number of added and removed lines and the status of the change. The card can switch between **Unified** and **Split** views, collapses long runs of unchanged lines, and has a button that copies the new version. A change that needs a decision shows **Accept** and **Reject**; afterwards the card shows **Accepted** or **Rejected**.

The `diffDecision` event is raised when the user accepts or rejects a change. Its `args.payload` contains `messageId`, `diffId`, `accepted` and `path`. Apply or discard the change in your application in this event.

```razor
<ejs-aiassistview id="aiAssistView" diffDecision="onDiffDecision" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>

<script>
    function onDiffDecision(args) {
        if (args.payload.accepted) {
            // apply args.payload.path in your application
        }
    }
</script>
```

## Tool-Call Controls

| Control | Where it is described | Summary |
|---------|----------------------|---------|
| Permission mode | [Human-in-the-Loop Approval](human-in-the-loop-approval.md) | `enablePermissionMode` shows the mode button. |
| Tool-argument editing | [Human-in-the-Loop Approval](human-in-the-loop-approval.md) | `allowToolArgumentEditing` lets users edit arguments before approval. |
| Clarifying questions | [Human-in-the-Loop Approval](human-in-the-loop-approval.md) | `askUser` and the `questionAnswered` event. |
| Auto and Bypass | [Auto and Bypass Modes](auto-bypass-modes.md) | The `Auto` and `Bypass` permission modes. |
| Tool-call cards | [Tool Activity Display](tool-activity-display.md) | `showToolCalls`. |

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `planning` | Property | `boolean \| { approval?: boolean }` | `null` | Turns on the plan function; `approval` waits for approval of the first plan. |
| `showPlanProgress` | Property | `boolean` | `true` | Keeps plan progress visible above the prompt input. |
| `showCheckpoints` | Property | `boolean` | `false` | Shows checkpoints with Restore and enables `/rewind`. |
| `planChanged` | Event | `EmitType<AssistEventArgs>` | - | Plan created, updated, approved, edited or rejected. |
| `checkpointRestore` | Event | `EmitType<CheckpointRestoreEventArgs>` | - | Raised before a checkpoint is restored; `cancel` keeps the changes. |
| `diffDecision` | Event | `EmitType<AssistEventArgs>` | - | User accepted or rejected a proposed change. |
| `restoreCheckpoint(checkpointId)` | Method | `Promise<boolean>` | - | Restores a checkpoint of the open conversation. |

## Default Behavior

- Plans are off unless `planning` is `true` or the provider enables them.
- Plan progress is shown when a plan exists.
- Checkpoints are hidden; `/rewind` is not available until `showCheckpoints` is `true`.

## Edge Cases and Restrictions

- `restoreCheckpoint` works only on the open conversation and only for an existing checkpoint id.
- A plan cannot be added from the host; it comes from the assistant.
- Diff decisions are reported only; the file change is applied by your application.

## Best Practices

- Use `{ approval: true }` for changes that modify data, so the user approves the plan first.
- Handle `checkpointRestore` when restoring a checkpoint also changes application state; set `cancel` when the restore must not proceed.
- Apply the accepted diff in `diffDecision` and reject it in your own store when the user declines.

## Limitations

- The UG describes `context.checkpoint`; the source names the response-writer method `addCheckpoint`. Both are documented here, and the tool-side API should be confirmed against the provider's tool definition.
- The source declares `planChanged`, `checkpointRestore` and `diffDecision` as events; their payload fields are those in the UG.
