# Smart Auto-Scroll in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Following a Streaming Response](#following-a-streaming-response)
- [Scroll to Bottom Button](#scroll-to-bottom-button)
- [Scrolling from Code](#scrolling-from-code)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Smart auto-scroll keeps the latest part of a conversation in view while a response streams, and stops following when the user reads earlier messages. The UG describes it on the **Assist view** page, in the section "Auto-scroll and scroll to bottom".

## Following a Streaming Response

The view follows a streaming response and pauses following when the user scrolls up, for example with the mouse wheel, touch, or the Up, Page Up and Home keys.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('Response for: ' + args.prompt);
        }, 2000);
    }
</script>
```

## Scroll to Bottom Button

`enableScrollToBottom` (default `true`) controls the scroll-to-bottom button. When it is `false`, users must scroll back down by hand to see the latest messages and responses.

```razor
<ejs-aiassistview id="aiAssistView" enableScrollToBottom="true" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Scrolling from Code

`scrollToBottom()` scrolls to the latest message.

```razor
<button onclick="assistObj.scrollToBottom()">Latest</button>
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `enableScrollToBottom` | Property | `boolean` | `true` | Shows the scroll-to-bottom button. |
| `scrollToBottom()` | Method | `void` | - | Scrolls to the latest message. |

The following behavior is built into the view. The `enableScrollToBottom` property controls the scroll-to-bottom button that appears when the user scrolls up.

## Default Behavior

- The view follows the response while it streams.
- Scrolling up pauses following; the scroll-to-bottom button is shown.

## Edge Cases and Restrictions

- With `enableScrollToBottom` set to `false`, the button is hidden but following still pauses when the user scrolls up.
- The Up, Page Up and Home keys pause following, as do wheel and touch scrolling.

## Best Practices

- Keep `enableScrollToBottom` at `true` for long conversations.
- Call `scrollToBottom()` after you add a response from code, when the user has not scrolled.

## Limitations

- **UG-only:** the smart auto-scroll behavior has no property of its own in the EJ2 source; only `enableScrollToBottom` and `scrollToBottom` are documented here.
