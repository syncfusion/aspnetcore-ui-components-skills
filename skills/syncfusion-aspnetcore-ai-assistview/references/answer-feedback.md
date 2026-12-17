# Answer Feedback in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling Feedback](#enabling-feedback)
- [Stored Feedback](#stored-feedback)
- [Responding to Feedback](#responding-to-feedback)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Answer feedback lets users rate each response with a like or a dislike. The rating is kept on the prompt item and reported through an event. The UG describes it under **Toolbar items** (section "Response feedback").

## Enabling Feedback

`enableFeedback` (default `true`) shows the like and dislike buttons in the response toolbar. Set it to `false` to hide them.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      enableFeedback="true"
                      responseFeedback="onResponseFeedback"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onResponseFeedback(args) {
        console.log(args.payload);
    }
</script>
```

## Stored Feedback

The rating is stored on the prompt item:

| Field | Description |
|-------|-------------|
| `isResponseHelpful` | `true` for like, `false` for dislike. |
| `feedbackReasons` | Reasons given for a dislike. The list is shown when the user dislikes a response. |
| `feedbackComment` | Free-text comment entered with the rating. |

## Responding to Feedback

The `responseFeedback` event fires when the user rates a response. Send the rating to your service in this event.

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `enableFeedback` | Property | `boolean` | `true` | Shows the like and dislike buttons. |
| `responseFeedback` | Event | `EmitType<AssistEventArgs>` | - | The user rated a response. |
| `isResponseHelpful` | Prompt item field | `boolean` | - | `true` for like, `false` for dislike. |
| `feedbackReasons` | Prompt item field | `string[]` | - | Reasons for a dislike. |
| `feedbackComment` | Prompt item field | `string` | - | Comment with the rating. |

## Default Behavior

- Like and dislike buttons are shown, because `enableFeedback` is `true`.
- No rating is stored until the user clicks a button.

## Edge Cases and Restrictions

- A rating is kept on the prompt item.
- Reasons are stored only for a dislike.

## Best Practices

- Save the rating with the conversation through [Conversation History](conversation-history.md) `conversationSave`, so it can be reviewed later.
- Set `enableFeedback` to `false` for applications where ratings are not used.

## Limitations

- The feedback reasons and comment are stored on the prompt item as documented in the UG; the source declares `feedbackReasons` and `feedbackComment` on its feedback model.
- `isResponseHelpful` is also used by the Assist view configuration reference; it has the same meaning there.
