# Budgets and Usage in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Setting Limits](#setting-limits)
- [Tracking Budget Events](#tracking-budget-events)
- [Reading Conversation Usage](#reading-conversation-usage)
- [Showing Response Metrics](#showing-response-metrics)
- [Reporting Usage and Timing](#reporting-usage-and-timing)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Budgets set limits on the tokens and cost the assistant can use. They protect your application from long or expensive responses, and users see a warning before a limit is reached. Usage shows how many tokens and how much cost a conversation has used so far. The UG page is **Budgets and usage**.

## Setting Limits

`budgetSettings` sets the limits. A limit of `0` is not enforced.

| Option | Default | Description |
|--------|---------|-------------|
| `maxResponseTokens` | `0` | Output plus reasoning tokens of one response. The response stops when it reaches this value. |
| `maxResponseCost` | `0` | Cost of one response. The response stops when it reaches this value. |
| `maxConversationTokens` | `0` | Tokens of a conversation. Sending is blocked when it reaches this value. |
| `maxConversationCost` | `0` | Cost of a conversation. Sending is blocked when it reaches this value. |
| `warnAt` | `0.8` | Share (0 to 1) of a limit at which a warning is shown. |
| `currency` | `$` | Currency symbol shown with costs. |

Costs need the `pricing` field on the models set in the `models` property.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      models="@models"
                      selectedModel="fast"
                      budgetExceeded="onBudgetExceeded"
                      promptRequest="onPromptRequest"
                      created="onCreated">
        <e-aiassistview-budgetsettings maxResponseTokens="4000" maxConversationTokens="50000" maxConversationCost="5" warnAt="0.8" currency="$"></e-aiassistview-budgetsettings>
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onBudgetExceeded(args) {
        console.log(args.payload.scope, args.payload.kind, args.payload.used, args.payload.limit);
    }
</script>
```

## Tracking Budget Events

The `budgetExceeded` event is raised when a token or cost limit is reached. Its `payload` has:

| Field | Description |
|-------|-------------|
| `scope` | `response` or `conversation`. |
| `kind` | The limit that was reached (tokens or cost). |
| `used` | The value used. |
| `limit` | The configured limit. |

## Reading Conversation Usage

`getConversationUsage()` returns the usage of the open conversation as `inputTokens`, `outputTokens`, `totalTokens`, `cost` and `responses`. `cost` is `null` when a model of the conversation has no pricing.

```razor
<button onclick="showUsage()">Usage</button>

<script>
    function showUsage() {
        var usage = assistObj.getConversationUsage();
        console.log(usage.totalTokens, usage.cost, usage.responses);
    }
</script>
```

## Showing Response Metrics

`showResponseMetrics` (default `true`) shows the duration button and the response details dialog under each answer. See [Response Metrics](response-metrics.md).

```razor
<ejs-aiassistview id="aiAssistView" showResponseMetrics="true" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Reporting Usage and Timing

When your own backend answers, pass `usage` and `timing` in the `details` argument (the third argument) of `addPromptResponse`, so the control can show metrics and count them in the conversation usage.

- `usage` has `inputTokens`, `cachedInputTokens`, `outputTokens` and `reasoningTokens`, and optionally `toolCalls` and `estimated`.
- `timing` has `durationMs`, `ttftMs` and `streamMs`, and optionally `waitMs`.

```razor
<script>
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('Answer text', true, {
                usage: { inputTokens: 120, cachedInputTokens: 0, outputTokens: 80, reasoningTokens: 0 },
                timing: { durationMs: 1800, ttftMs: 400, streamMs: 1400 }
            });
        }, 1000);
    }
</script>
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `budgetSettings` | Property | `BudgetSettings` | - | Token and cost limits, warning share and currency. |
| `showResponseMetrics` | Property | `boolean` | `true` | Shows the duration button and response details under each answer. |
| `budgetExceeded` | Event | `EmitType<AssistEventArgs>` | - | A token or cost limit was reached. |
| `getConversationUsage()` | Method | `ConversationUsage` | - | Usage of the open conversation. |
| `addPromptResponse(response, isFinalUpdate, details)` | Method | `void` | - | `details.usage` and `details.timing` report usage. |

## Default Behavior

- No limit is enforced; every limit is `0`.
- Warnings start at 80 percent of a limit.
- Response metrics are shown for each answer that has timing or usage.

## Edge Cases and Restrictions

- A cost limit needs `pricing` on the models; without it, cost is not counted.
- `cost` in `getConversationUsage()` is `null` when a model has no pricing.
- A response that reaches its own limit stops; a conversation that reaches its limit blocks sending.

## Best Practices

- Set `maxConversationTokens` or `maxConversationCost` for shared or public assistants.
- Report `usage` from your backend so that the conversation totals match what the provider billed.
- Use `budgetExceeded` to tell the user how to start a new conversation.

## Limitations

- The source declares `maxResponseTokens`, `maxResponseCost`, `maxConversationTokens`, `maxConversationCost`, `warnAt` and `currency` on `BudgetSettings`, with the defaults above.
- The UG `usage` and `timing` fields are passed through `addPromptResponse`; they are not separate properties.
