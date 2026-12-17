# Quote Selected Text in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Quoting Selected Text](#quoting-selected-text)
- [Setting the Quote from Code](#setting-the-quote-from-code)
- [Sending the Quote](#sending-the-quote)
- [Quote Reply with Plans](#quote-reply-with-plans)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Quote reply lets users reply to a specific part of a response. The UG page is **Quote reply**.

## Quoting Selected Text

Select text in a response and use the quote option shown for the selection. The quote appears as a preview in the prompt input and can be removed before sending. The Alt+Q shortcut quotes the selected text. Quotes longer than 800 characters are shortened and end with "…".

## Setting the Quote from Code

`setQuotedText(text, sourceMessageId)` sets or clears the quote in reply. Pass the text and, optionally, `sourceMessageId`, the id of the response the quote comes from, so that the quote links back to it. Passing `null` clears the quote.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button onclick="quoteFirst()">Quote first answer</button>
    <ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" messageSend="onMessageSend" created="onCreated"></ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function quoteFirst() {
        assistObj.setQuotedText('The first step is to install the NuGet package.', 'msg-1');
    }
    function onPromptRequest(args) {
        // args.quote holds the quoted text; it is not part of args.prompt
        console.log(args.prompt, args.quote);
    }
    function onMessageSend(args) {
        console.log('Sent with quote', args);
    }
</script>
```

## Sending the Quote

The quote is sent with the prompt. The `quote` field of the `promptRequest` event arguments holds the quoted text; it is not part of `prompt`. The `messageSend` event is raised when the prompt is sent.

```razor
<ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" messageSend="onMessageSend" created="onCreated"></ejs-aiassistview>
```

## Quote Reply with Plans

Quote reply works on the text of an assistant response, so a plan the assistant describes can be discussed by quoting the part of the response to change. The quote is sent with the next prompt. Interface elements such as buttons, tool cards and reasoning are left out of the quote. The plan card itself is not response text, so its steps are not quoted. See [Plans, Checkpoints and Tool-Call Controls](plans-checkpoints-tool-controls.md) for approving and rejecting plans.

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `setQuotedText(text, sourceMessageId)` | Method | `void` | - | Sets the quote in reply; `null` clears it. |
| `promptRequest` args `quote` | Event field | `string` | - | The quoted text, sent with the prompt. |
| `messageSend` | Event | `EmitType<AssistMessageSendEventArgs>` | - | Raised when the prompt is sent. |

## Default Behavior

- No quote is set until the user selects text and chooses quote, or your code calls `setQuotedText`.
- The quote is sent with the prompt and then cleared from the input.

## Edge Cases and Restrictions

- Quotes longer than 800 characters are shortened; the shortened text ends with "…".
- Passing `null` to `setQuotedText` clears the quote.
- Interface elements are not part of the quoted text.

## Best Practices

- Read `args.quote` in `promptRequest` and include it in the context sent to your AI service.
- Pass `sourceMessageId` when your application can link the quote back to the original answer.

## Limitations

- The UG does not document a property that turns quote reply on or off; the quote option is part of the response toolbar and selection behavior.
- The quote is kept separate from `prompt`; the source adds it to the message content as a quoted block.
