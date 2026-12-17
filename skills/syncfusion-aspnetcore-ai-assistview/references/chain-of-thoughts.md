# Chain of Thought and Reasoning in AI AssistView

## Table of Contents

- [Overview](#overview)
- [Show the Reasoning Summary](#show-the-reasoning-summary)
- [Configure Reasoning Effort and Budget](#configure-reasoning-effort-and-budget)
- [Add Reasoning to a Host-Driven Response](#add-reasoning-to-a-host-driven-response)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

The AI AssistView can show the model's reasoning (chain of thought) above each answer. The reasoning is a Markdown summary stored on the response as a `ReasoningPart` (`{ type: 'reasoning', text, done, durationMs?, startedAt? }`). The component shows it as a collapsible block, with the time the model spent reasoning, and marks it as done when the reasoning completes.

Reasoning is controlled by three component properties and two response fields:

- `showReasoning`: shows or hides the reasoning summary above the answer.
- `reasoning`: asks the model to think before it answers. Set `true` or a token budget (number). It overrides the provider option `reasoning` when set.
- `reasoningEffort`: the effort of reasoning models (`minimal`, `low`, `medium`, `high`). It overrides the provider option `reasoningEffort` when set.
- The `reasoning` and `reasoningDuration` fields of the Prompt model hold the stored summary and its duration in milliseconds.

## Show the Reasoning Summary

Set `showReasoning` to display the reasoning summary. The example below enables the summary and asks a reasoning model to think before it answers.

```razor
@using Syncfusion.EJ2.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      showReasoning="true"
                      reasoning="true"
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
        // Send args.prompt to your reasoning model. The provider returns the reasoning
        // and the answer, which the host adds with addPromptResponse (see below).
    }
</script>
```

## Configure Reasoning Effort and Budget

`reasoningEffort` sets how much effort the model spends. `reasoning` accepts `true` to let the model decide, or a number as a token budget.

```razor
<ejs-aiassistview id="aiAssistView"
                  showReasoning="true"
                  reasoning="2048"
                  reasoningEffort="low"
                  promptRequest="onPromptRequest"
                  created="onCreated">
</ejs-aiassistview>
```

## Add Reasoning to a Host-Driven Response

When your own backend produces the answer, pass the reasoning in the `details` argument of `addPromptResponse(response, isFinalUpdate, details)`. Set `isFinalUpdate` to `false` while the response streams and `true` for the final update. Each call sends the full reasoning so far; a later call replaces the summary, it does not append to it.

```html
<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        var reasoning = 'Compare the two options.\n\n- Cost\n- Latency';
        assistObj.addPromptResponse('Partial answer...', false, { reasoning: reasoning });
        setTimeout(function () {
            assistObj.addPromptResponse('Final answer.', true,
                { reasoning: reasoning, reasoningDurationMs: 2400 });
        }, 2000);
    }
</script>
```

## Properties, Events and Methods

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `showReasoning` | `boolean` | `true` | Shows the reasoning summary above the answer. |
| `reasoning` | `boolean \| number` | `null` | `true` or a token budget for the model's thinking. Overrides the provider option `reasoning` when set. |
| `reasoningEffort` | `string` | `null` | Reasoning effort: `minimal`, `low`, `medium` or `high`. Overrides the provider option `reasoningEffort` when set. |
| `reasoning` (Prompt model) | `string` | - | Markdown reasoning summary stored with the answer. |
| `reasoningDuration` (Prompt model) | `number` | - | How long the model reasoned, in milliseconds. |
| `addPromptResponse` | Method | - | `addPromptResponse(response, isFinalUpdate, details)`. `details.reasoning` (string) sets the summary; `details.reasoningDurationMs` (number) sets its duration. |

The component declares no dedicated reasoning event. Reasoning arrives with the response, so use the `promptRequest` event to start the model and `addPromptResponse` to deliver the reasoning.

## Default Behavior

- `showReasoning` is `true`, so any reasoning on a response is shown above its answer.
- `reasoning` and `reasoningEffort` are `null`, so the provider options decide whether and how the model thinks.
- While the reasoning is streaming, its part is not `done`. It is marked done when the reasoning completes or when the run ends.
- When `reasoningDurationMs` is omitted, reasoning that opens the response is measured from the start of the response to the call that completes it.

## Edge Cases and Restrictions

- A later `addPromptResponse` call with `details.reasoning` replaces the summary already stored for that run. Repeated text is not duplicated.
- Reasoning is shown before the answer text of the same run, so the summary appears above the answer.
- `reasoning` set on the component overrides the provider option. Leave it `null` to keep the provider setting.
- The reasoning summary is Markdown (`details.reasoning` is a string).

## Best Practices

- Enable `reasoning` only for reasoning models. Check your provider's documentation for which models accept a thinking budget.
- Send `reasoningDurationMs` from your backend so the displayed duration matches the real model time.
- Keep the summary short and in Markdown. A long reasoning trace makes the response hard to scan.
- Send the full reasoning on every streaming update. The component replaces the summary, so partial text sent as new fragments is lost.

## Limitations

- The UG describes a blocks-based API (`blocks` in `addPromptResponse`, `Thinking` blocks, stages, and context items). The component source does not declare that API, so this reference does not document it. This skill follows the source: the reasoning API is the set of properties and `details` fields listed above.
- The model's reasoning is only available when the provider returns it. Providers that do not return reasoning show no summary.
