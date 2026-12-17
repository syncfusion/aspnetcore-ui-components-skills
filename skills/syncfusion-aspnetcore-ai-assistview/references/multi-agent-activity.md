# Multi-Agent Activity in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Defining Agents](#defining-agents)
- [Delegating to Sub-Agents](#delegating-to-sub-agents)
- [Handing Off Between Agents](#handing-off-between-agents)
- [Tracking Agent Activity](#tracking-agent-activity)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Multi-agent responses are produced by several agents that take turns. The view shows the name and badge of the agent behind each run, and a transfer note when the conversation moves to another agent. The UG page is **Agent and Model Settings** (section "Multi-agent activity").

## Defining Agents

The `agents` property lists the agents shown in multi-agent responses. Each item has:

| Field | Description |
|-------|-------------|
| `id` | Unique id of the agent. |
| `name` | Name shown on the agent run. |
| `description` | Optional description. |
| `glyph` | Optional two-letter badge. By default the first letters of `name`. |
| `color` | Optional badge color. |

```razor
@using Syncfusion.EJ2.InteractiveChat;

@{
    var agentList = new[]
    {
        new { id = "research", name = "Research", description = "Finds sources", glyph = "RS", color = "#1d4ed8" },
        new { id = "writer", name = "Writer", description = "Drafts the answer", glyph = "WR", color = "#15803d" }
    };
}

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      agents="@agentList"
                      promptRequest="onPromptRequest"
                      agentActivity="onAgentActivity"
                      created="onCreated">
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onAgentActivity(args) {
        console.log(args.eventName, args.payload);
    }
</script>
```

## Delegating to Sub-Agents

`subAgents` (default `[]`) specifies the agents the model can delegate tasks to, through the built-in `delegate_to_agent` function. When it is set it replaces the provider option `subAgents`. The names and badges of these agents are added to `agents` for display.

```razor
<ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

Sub-agents are passed as objects in the same shape as the provider's agent definitions. Check the provider documentation for the fields it accepts.

## Handing Off Between Agents

In the `promptRequest` handler, `args.responseWriter` exposes methods to control the agent of the running response:

| Method | Description |
|--------|-------------|
| `setResponseAgent(agentId)` | Sets the agent shown for the response. |
| `handoffTo(agentId, reason)` | Passes the response to another agent. `reason` is optional and appears in the transfer note. |
| `completeAgentRun(agentRunId, status, summary)` | Marks an agent run as complete, with an optional status (`complete`, `error`, `cancelled`) and summary. |

```razor
<script>
    function onPromptRequest(args) {
        var writer = args.responseWriter;
        writer.setResponseAgent('research');
        setTimeout(() => {
            writer.handoffTo('writer', 'Sources found, drafting the answer');
            writer.completeResponse();
        }, 1500);
    }
</script>
```

## Tracking Agent Activity

The `agentActivity` event fires when an agent run starts or completes, or when control passes to another agent. `args.eventName` identifies the event, and `args.payload` carries details such as `from`, `to` and `reason`.

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `agents` | Property | `Info[]` (`id`, `name`, `description`, `glyph`, `color`) | `[]` | Agents shown in multi-agent responses. |
| `subAgents` | Property | `ProviderAgent[]` | `[]` | Agents the model can delegate to. Replaces the provider option. |
| `agentActivity` | Event | `EmitType<AssistEventArgs>` | - | Agent run started or completed, or control passed to another agent. |
| `setResponseAgent(agentId)` | Responder method | - | - | Sets the agent of the response (`args.responseWriter`). |
| `handoffTo(agentId, reason)` | Responder method | - | - | Hands the response to another agent (`args.responseWriter`). |

## Default Behavior

- `agents` and `subAgents` are empty, so no agent badge or delegation is shown.
- Agent runs show their name and badge only when the agent is listed in `agents`.

## Edge Cases and Restrictions

- Agent ids must match an entry in `agents`; an unknown id shows no name or badge.
- `setResponseAgent` and `handoffTo` apply only while the response is running (inside the `promptRequest` flow).
- Handoffs are shown as transfer notes; the reason is optional.

## Best Practices

- Give each agent a short `name` and a distinct `glyph` and `color` so users can tell the runs apart.
- Use `agentActivity` to log handoffs for audit or analytics.
- Keep the agent list short; each entry is a badge in the response.

## Limitations

- The `agents` items are typed in the source as `Info`; the UG lists `id`, `name`, `description`, `glyph` and `color` only.
- The UG describes handoff through `args.responseWriter`; the source also exposes `completeAgentRun`, which the UG does not mention.
