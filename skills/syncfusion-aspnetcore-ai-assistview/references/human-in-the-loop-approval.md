# Human-in-the-Loop Approval in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Permission Mode Button](#permission-mode-button)
- [Tool Approval](#tool-approval)
- [Editing Tool Arguments](#editing-tool-arguments)
- [Clarifying Questions](#clarifying-questions)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Human-in-the-loop approval keeps the user in control while the assistant acts. The assistant can ask the user a clarifying question, and the user decides whether a tool may run, whether the arguments of a tool call can be changed before it runs, and how much the assistant may do without asking.

The UG page for this feature is **Permission Modes** (`permission-modes.md` in `ej2-asp-core-mvc-docs`, ASP.NET Core).

## Permission Mode Button

Set `enablePermissionMode` (default `false`) to show the permission mode button at the right end of the disclaimer row. The menu offers:

| Mode | Behavior |
|------|----------|
| `Manual` | Runs read actions; asks before write and destructive actions. The initial mode. |
| `Auto` | Runs read and write actions; asks before destructive actions. |
| `Bypass` | Runs read, write and destructive actions without asking. |

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      enablePermissionMode="true"
                      promptRequest="onPromptRequest"
                      toolApproval="onToolApproval"
                      questionAnswered="onQuestionAnswered"
                      created="onCreated">
    </ejs-aiassistview>
</div>
```

## Tool Approval

When a response requests approval for a tool call, an approval card shows the proposed action. The permission mode decides when approval is requested. The `toolApproval` event fires after the user decides.

```razor
<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onToolApproval(args) {
        // args.payload: toolName, server, toolCallId, decision, edited, args, reason
        console.log(args.payload.toolName, args.payload.decision);
    }
</script>
```

The `args.payload` object has these fields:

| Field | Description |
|-------|-------------|
| `toolName` | Name of the tool call. |
| `server` | Server that provides the tool, when it is a remote MCP tool. |
| `toolCallId` | Id of the tool call. |
| `decision` | `allow once`, `always allow` or `denied`. |
| `edited` | `true` when the user changed the arguments. |
| `args` | The arguments that are sent back to the running response. |
| `reason` | Reason given for the decision, when there is one. |

## Editing Tool Arguments

`allowToolArgumentEditing` (default `true`) lets the user edit the arguments of a tool call before approving it. The approved `args` are sent back to the running response. Set it to `false` to show the approval without the editor.

```razor
<ejs-aiassistview id="aiAssistView"
                  enablePermissionMode="true"
                  allowToolArgumentEditing="false"
                  promptRequest="onPromptRequest"
                  created="onCreated">
</ejs-aiassistview>
```

## Clarifying Questions

`askUser` lets the model ask the user a clarifying question (built-in `ask_user` function). When it is `null` (default), the provider option `askUser` is used; a boolean value overrides the provider.

The `questionAnswered` event fires when the user answers or skips a question. Its `args.payload` has `questionId`, `selected`, `labels`, `text` and `skipped`.

```razor
<ejs-aiassistview id="aiAssistView"
                  askUser="true"
                  questionAnswered="onQuestionAnswered"
                  promptRequest="onPromptRequest"
                  created="onCreated">
</ejs-aiassistview>
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `enablePermissionMode` | Property | `boolean` | `false` | Shows the permission mode button. |
| `allowToolArgumentEditing` | Property | `boolean` | `true` | Lets users edit tool arguments before approval. |
| `askUser` | Property | `boolean` | `null` | Lets the model ask clarifying questions. `null` uses the provider option. |
| `toolApproval` | Event | `EmitType<AssistEventArgs>` | - | Fires after the user decides on a tool call. |
| `questionAnswered` | Event | `EmitType<AssistEventArgs>` | - | Fires when the user answers or skips a question. |

No public method is needed for approval; the decision is made in the UI.

## Default Behavior

- The permission mode button is hidden while `enablePermissionMode` is `false`.
- When the button is shown, the initial mode is `Manual`.
- `allowToolArgumentEditing` is `true`, so the argument editor is available on approval cards.
- `askUser` is `null`, so the provider's `askUser` option decides.

## Edge Cases and Restrictions

- The mode applies to the next tool calls; a tool call that is already waiting for a decision keeps its approval card.
- A `denied` decision still produces an event; the host decides what to do with the tool.
- `questionAnswered` is raised for skipped questions too (`skipped` is `true`).
- Approval and question flows depend on the AI provider. A provider that does not send tool calls shows no approval card.

## Best Practices

- Use `Manual` for applications that change data, and reserve `Bypass` for trusted, read-only tools.
- Apply the decision in your own application. The `toolApproval` event reports the decision; it does not run the tool on your server.
- Keep `allowToolArgumentEditing` at `true` when users should correct the arguments before a write.
- Set `askUser` explicitly when the provider default is not what you want.

## Limitations

- **Source comment conflict:** the `enablePermissionMode` comment in the EJ2 source lists the modes as `Auto`, `Manual` and `Plan`. The UG page and the UI labels (`permission.auto`, `permission.manual`, `permission.bypass`) use `Manual`, `Auto` and `Bypass`. This reference follows the UG and the UI labels.
- The approval payload fields are those listed in the UG page; the event arguments are passed through as `AssistEventArgs`.
- There is no public method to approve or deny a tool call from code outside the approval card.
