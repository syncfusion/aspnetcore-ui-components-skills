# Tool Activity Display in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Showing Tool Calls](#showing-tool-calls)
- [Showing Reasoning Together with Tool Calls](#showing-reasoning-together-with-tool-calls)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

When the assistant calls a tool, such as a web search or a function, the response can show the call as a card. The `showToolCalls` property controls whether these cards are shown. Approval of a tool call is covered in [Human-in-the-Loop Approval](human-in-the-loop-approval.md).

The UG has no separate page for tool activity; the behavior is described in the Permission Modes and Agent and Model Settings pages. The property name is taken from the EJ2 source.

## Showing Tool Calls

Set `showToolCalls` (default `true`) to show tool calls as cards in the response.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      showToolCalls="true"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('The answer is based on a search of the web.');
        }, 2000);
    }
</script>
```

Set it to `false` to hide the cards while the response still contains the answer text:

```razor
<ejs-aiassistview id="aiAssistView" showToolCalls="false" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Showing Reasoning Together with Tool Calls

`showReasoning` (default `true`) shows the reasoning summary of the model above the answer. It is a separate setting from `showToolCalls`; turn off each one independently.

```razor
<ejs-aiassistview id="aiAssistView" showToolCalls="true" showReasoning="false" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `showToolCalls` | Property | `boolean` | `true` | Shows tool calls (web search, functions) as cards in the response. |
| `showReasoning` | Property | `boolean` | `true` | Shows the reasoning summary above the answer. |

There is no tool activity event or method. Use `assistEvent` only for runtime events such as render errors.

## Default Behavior

- Tool calls are shown as cards, because `showToolCalls` is `true`.
- Cards are shown only for responses that contain tool calls; a plain answer shows no card.

## Edge Cases and Restrictions

- With `showToolCalls` set to `false`, tool calls still run; only the cards are hidden.
- Approval of a tool call is a separate flow; see [Human-in-the-Loop Approval](human-in-the-loop-approval.md).
- A response written by your own backend through `addPromptResponse` has no tool call cards unless the details carry them.

## Best Practices

- Keep tool cards visible when users need to see where an answer came from; hide them for a simpler chat.
- Pair tool activity with [Sources and Citations](sources-and-citations.md) when the tool is a web search.
- Combine with `showReasoning` only when the reasoning summary adds value for the audience.

## Limitations

- The EJ2 source declares `showToolCalls` and `showReasoning` only; there is no per-tool visibility property.
- The UG does not document a tool activity event; none is listed here.
