# Multiple-Chat Split View in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Requirements](#requirements)
- [Opening Conversations Side by Side](#opening-conversations-side-by-side)
- [Pane Limit](#pane-limit)
- [Tracking View Changes](#tracking-view-changes)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Split view lets users open a second conversation beside the active one, so two chats can be read and continued side by side. The UG page is **Conversation history and Split view**.

## Requirements

- `showConversationHistory` must be `true`, because the panel is where conversations are opened in split view.
- At least two conversations must exist.

## Opening Conversations Side by Side

In the history panel, the options menu of a conversation lists **Open in split view** when all of these are true:

- another conversation exists,
- the conversation is not already open in a pane,
- the pane limit is not reached.

A conversation can also be dragged from the panel onto the chat area to open it beside an existing pane. When the limit is reached, the control shows the message "Split view is full".

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      showConversationHistory="true"
                      conversationHistory="@conversations"
                      activeConversationId="c1"
                      viewChange="onViewChange"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>
```

The `conversations` list uses the fields described in [Conversation History](conversation-history.md#providing-conversations).

## Pane Limit

With a single pane the chat keeps its plain layout. Opening a second conversation builds the split layout. At most 6 panes can be open at once. This limit is fixed in the control and is not a property.

## Tracking View Changes

Use `createConversation()`, `selectConversation(id)` and the `activeConversationId` property to work with the conversations that are shown. The `viewChange` event is raised when another view is shown: the conversation, Skills & connectors, or a custom view. Its arguments contain `activeView` and `previousView`.

```razor
<script>
    function onViewChange(args) {
        console.log(args.previousView, '->', args.activeView);
    }
</script>
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `showConversationHistory` | Property | `boolean` | `false` | Shows the panel from which conversations open in split view. |
| `activeConversationId` | Property | `string` | - | Id of the open conversation. |
| `viewChange` | Event | `EmitType<ViewChangeEventArgs>` | - | Another view is shown; `activeView` and `previousView`. |
| `createConversation()` | Method | `string` | - | Starts a new conversation. |
| `selectConversation(id)` | Method | `void` | - | Opens a conversation. |

## Default Behavior

- Split view is not available while the history panel is hidden.
- One pane shows the plain chat layout.

## Edge Cases and Restrictions

- The pane limit is 6 and cannot be changed.
- A conversation that is already open in a pane is not offered again in the menu.
- Split view needs at least two conversations.

## Best Practices

- Show the history panel when users compare or continue several chats; keep it hidden for single-chat applications.
- Use `viewChange` to keep the application's own state in step with the visible views.

## Limitations

- The UG describes split view through the history panel only; there is no property that opens a pane from code.
- The source does not declare a split view property; the behavior is part of the history panel.
