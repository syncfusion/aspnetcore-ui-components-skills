# Auto and Bypass Modes in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling the Permission Mode Button](#enabling-the-permission-mode-button)
- [Mode Behavior](#mode-behavior)
- [Choosing a Mode in Code](#choosing-a-mode-in-code)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

The permission mode button sets how much the assistant may do without asking. The UG page is **Permission Modes**. Three modes are offered; `Manual` is the starting mode.

## Enabling the Permission Mode Button

Set `enablePermissionMode` (default `false`) to show the button at the right end of the disclaimer row.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      enablePermissionMode="true"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>
```

## Mode Behavior

| Mode | Read actions | Write actions | Destructive actions |
|------|--------------|---------------|---------------------|
| `Manual` | Runs | Asks first | Asks first |
| `Auto` | Runs | Runs | Asks first |
| `Bypass` | Runs | Runs | Runs without asking |

The mode decides when a [tool approval](human-in-the-loop-approval.md) is requested. The `toolApproval` event reports the decision after the user answers.

## Choosing a Mode in Code

The mode is chosen from the menu in the UI. The source does not declare a public property that sets the mode from code; the mode state is kept by the control.

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `enablePermissionMode` | Property | `boolean` | `false` | Shows the permission mode button. |
| `allowToolArgumentEditing` | Property | `boolean` | `true` | Lets users edit tool arguments before approval. |
| `toolApproval` | Event | `EmitType<AssistEventArgs>` | - | Fires after a tool approval decision. |

## Default Behavior

- The button is hidden and no mode menu is shown.
- When the button is shown, the mode is `Manual`.

## Edge Cases and Restrictions

- `Bypass` runs destructive actions without asking; use it only with tools that are safe to run unattended.
- A mode change applies to later tool calls, not to an approval that is already waiting.

## Best Practices

- Keep `Manual` as the default for applications that change data.
- Offer `Auto` only when write actions are reversible, for example with [checkpoints](plans-checkpoints-tool-controls.md).
- Record `toolApproval` decisions in your audit log when the mode is `Auto` or `Bypass`.

## Limitations

- The EJ2 source doc comment for `enablePermissionMode` lists the modes as `Auto`, `Manual` and `Plan`; the UG and the UI labels use `Manual`, `Auto` and `Bypass`. This reference follows the UG.
- No property sets the mode from code in the source, so this reference does not document one.
