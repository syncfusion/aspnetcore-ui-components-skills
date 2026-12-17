# Agent and Model Settings in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Model Picker](#model-picker)
- [Agent Modes](#agent-modes)
- [Multi-Agent Activity](#multi-agent-activity)
- [Agent Plans](#agent-plans)
- [Context Window](#context-window)
- [Model Capabilities](#model-capabilities)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

The model picker, agent modes, agent plans and the context window indicator control which model answers a prompt, how the assistant works through a task, and how the prompt input shows the size of the conversation. The UG page is **Agent and Model Settings**. Each part has its own reference:

- Agent modes: [Agent, Plan and Ask Modes](agent-plan-ask-modes.md)
- Multi-agent activity: [Multi-Agent Activity](multi-agent-activity.md)
- Plans: [Plans, Checkpoints and Tool-Call Controls](plans-checkpoints-tool-controls.md)

## Model Picker

The model picker lets users choose the model that answers their prompts. It is shown in the prompt input, and the model selected when a prompt is sent answers that prompt.

### Configuring the Available Models

`models` sets the models offered in the model picker. Each model has:

| Field | Description |
|-------|-------------|
| `id` | Identifies the model in the picker. |
| `name` | Name shown in the picker. |
| `description` | Optional description. |
| `reasoning` | `true` for reasoning models. |
| `contextWindow` | Context window in tokens. |
| `pricing` | Optional `input`, `output` and `cachedInput` price per million tokens; used for cost display and budgets. |
| `apiId` | Optional id sent to the provider. |
| `providerId` | Optional id of one entry of the `providers` property that serves the model. |

When `models` is empty, the models of the provider are used.

### Selecting the Model

`selectedModel` holds the `id` of the selected model. It is updated when the user picks another model; set it to choose the model selected when the control loads.

```razor
@using Syncfusion.EJ2.InteractiveChat;

@{
    var models = new[]
    {
        new { id = "fast", name = "Fast", description = "Quick answers", reasoning = false, contextWindow = 128000, pricing = new { input = 0.15, output = 0.60, cachedInput = 0.075 } },
        new { id = "deep", name = "Deep", description = "Reasoning model", reasoning = true, contextWindow = 200000, pricing = new { input = 3.0, output = 15.0, cachedInput = 0.3 } }
    };
}

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      models="@models"
                      selectedModel="fast"
                      modelChange="onModelChange"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onModelChange(args) {
        console.log(args.payload.model, args.payload.modelId);
    }
</script>
```

The `modelChange` event is raised when the model changes. Its `payload` has `model` (the model name) and `modelId`.

## Agent Modes

Agent modes let the user choose how the assistant handles a prompt. `agentModeSettings.enable` (default `false`) shows the mode button, `agentModeSettings.selectedMode` (default `Agent`) chooses the mode and `agentModeSettings.customAgents` adds custom agents. The full reference is [Agent, Plan and Ask Modes](agent-plan-ask-modes.md).

## Multi-Agent Activity

The `agents` property lists the agents of multi-agent responses, and `agentActivity` reports agent runs and handoffs. The full reference is [Multi-Agent Activity](multi-agent-activity.md).

## Agent Plans

The `planning` property turns on the plan function. The model keeps a plan through the built-in `update_plan` function; `{ approval: true }` waits for the user to approve the first plan. `showPlanProgress` (default `true`) keeps the progress of the plan visible above the prompt input, and `planChanged` reports plan updates. The full reference is [Plans, Checkpoints and Tool-Call Controls](plans-checkpoints-tool-controls.md).

## Context Window

`contextWindowSettings` configures the indicator in the prompt input.

| Option | Default | Description |
|--------|---------|-------------|
| `contextWindowSettings.enable` | `true` | Shows the indicator. |
| `contextWindowSettings.defaultContextWindow` | `128000` | Size in tokens for models without a `contextWindow` field. |
| `contextWindowSettings.warningThreshold` | `0.7` | Share of the context window (0 to 1) from which the indicator warns that the chat is getting long. |
| `contextWindowSettings.nearFullThreshold` | `0.9` | Share of the context window (0 to 1) from which the chat counts as almost full. |

The size of the context window comes from the `contextWindow` field of the selected model.

```razor
<ejs-aiassistview id="aiAssistView" models="@models" selectedModel="fast" promptRequest="onPromptRequest" created="onCreated">
    <e-aiassistview-contextwindowsettings enable="true" defaultContextWindow="128000" warningThreshold="0.7" nearFullThreshold="0.9"></e-aiassistview-contextwindowsettings>
</ejs-aiassistview>
```

## Model Capabilities

These properties change what the model can do. Each overrides the same-named option of the provider when it is set; `null` uses the provider's option.

| Property | Default | Description |
|----------|---------|-------------|
| `reasoningEffort` | `null` | Reasoning effort of reasoning models: `minimal`, `low`, `medium` or `high`. |
| `showReasoning` | `true` | Shows the reasoning summary of the model above the answer. |
| `webSearch` | `null` | Lets the model search the web. Answers cite their sources. |
| `imageGeneration` | `null` | Lets the model create images. An object is sent as the tool's own settings. |
| `maxTokens` | `null` | Maximum number of output tokens sent to the model. |
| `maxToolRounds` | `null` | Maximum number of tool-call rounds per answer. The provider's value is used when `null` (default 6). |
| `topK` | `null` | Top-K sampling value, used by the Chrome AI provider only. |

```razor
<ejs-aiassistview id="aiAssistView" reasoningEffort="medium" showReasoning="true" webSearch="true" maxTokens="2048" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `models` | Property | `ModelInfo[]` | `[]` | Models in the picker. |
| `selectedModel` | Property | `string` | - | Id of the selected model. |
| `modelChange` | Event | `EmitType<AssistEventArgs>` | - | The model changed (`model`, `modelId`). |
| `agentModeSettings` | Property | `AgentModeSettings` | - | Mode button, selected mode and custom agents. |
| `agentModeChange` | Event | `EmitType<AssistEventArgs>` | - | A mode or custom agent was selected. |
| `agents` | Property | `Info[]` | `[]` | Agents of multi-agent responses. |
| `agentActivity` | Event | `EmitType<AssistEventArgs>` | - | An agent run or handoff. |
| `planning` | Property | `boolean \| { approval?: boolean }` | `null` | Turns on agent plans. |
| `showPlanProgress` | Property | `boolean` | `true` | Shows plan progress. |
| `planChanged` | Event | `EmitType<AssistEventArgs>` | - | A plan was created, updated, approved, edited or rejected. |
| `contextWindowSettings` | Property | `ContextWindowSettings` | - | Context window indicator. |
| `reasoningEffort`, `showReasoning`, `webSearch`, `imageGeneration`, `maxTokens`, `maxToolRounds`, `topK` | Properties | See table | `null` / `true` | Model capabilities. |

## Default Behavior

- The model picker lists the provider's models when `models` is empty.
- The mode button is hidden, and the mode is `Agent`.
- Plans follow the provider option when `planning` is `null`.
- The context indicator is shown with a 128000-token default window.

## Edge Cases and Restrictions

- A model without `contextWindow` uses `defaultContextWindow`.
- `pricing` is needed for cost display and cost budgets; without it the cost is `null`.
- `topK` applies to the Chrome AI provider only.

## Best Practices

- List the models your application allows in `models`, rather than the provider's full list.
- Set `contextWindow` and `pricing` for each model so that the indicator and budgets are accurate.
- Use `reasoningEffort` only with reasoning models.

## Limitations

- The source declares the same model properties (`models`, `selectedModel`, `reasoningEffort`, `maxToolRounds`, `topK`) and the context window settings with the defaults above.
- The agent list and handoffs are covered in [Multi-Agent Activity](multi-agent-activity.md).
