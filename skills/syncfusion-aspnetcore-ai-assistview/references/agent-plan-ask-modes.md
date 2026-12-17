# Agent, Plan and Ask Modes in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling the Mode Button](#enabling-the-mode-button)
- [Selecting a Mode](#selecting-a-mode)
- [Adding Custom Agents](#adding-custom-agents)
- [Tracking Mode Changes](#tracking-mode-changes)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Agent modes let the user choose how the assistant handles a prompt. The mode button in the prompt input shows the built-in modes and any custom agents:

| Mode | Id | Behavior |
|------|----|----------|
| `Agent` | `agent` | Executes tasks, edits files and runs commands. The default. |
| `Ask` | `ask` | Answers questions without editing files or running commands. |
| `Plan` | `plan` | Works out a plan for the task; the plan function stays available. |

The UG page is **Agent and Model Settings** (section "Agent modes"). Modes are configured with the `agentModeSettings` complex property.

## Enabling the Mode Button

Set `agentModeSettings.enable` (default `false`) to show the mode button. When it is `false`, the button is hidden and the assistant keeps the default agent behavior; the plan function stays available in Agent and Plan.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" agentModeChange="onAgentModeChange" created="onCreated">
        <e-aiassistview-agentmodesettings enable="true" selectedMode="Agent"></e-aiassistview-agentmodesettings>
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onAgentModeChange(args) {
        console.log(args.payload.agentMode, args.payload.agentId);
    }
</script>
```

## Selecting a Mode

`agentModeSettings.selectedMode` (default `InteractionMode.Agent`) accepts an `InteractionMode` value (`Agent`, `Ask` or `Plan`) or the name of a custom agent. A custom agent name matches without regard to case; ids are not accepted.

```razor
<e-aiassistview-agentmodesettings enable="true" selectedMode="Ask"></e-aiassistview-agentmodesettings>
```

## Adding Custom Agents

`agentModeSettings.customAgents` fills the mode menu. Each item has:

| Field | Description |
|-------|-------------|
| `id` | Unique id of the agent. |
| `name` | Name shown in the menu; also the value for `selectedMode`. |
| `description` | Description shown in the menu. |
| `iconCss` | Icon CSS class. The Agent mode icon is used when empty. |
| `tools` | Tools the agent may use. An empty list means the agent has no tools. |
| `instructions` | Instructions added for the model when the agent is used. |

An agent named `Agent`, `Ask` or `Plan` replaces that built-in item.

```razor
@{
    var customAgents = new[]
    {
        new { id = "reviewer", name = "Reviewer", description = "Reviews code changes", iconCss = "e-icons e-search", tools = new string[] {}, instructions = "Review the code for defects." }
    };
}

<ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" created="onCreated">
    <e-aiassistview-agentmodesettings enable="true" customAgents="@customAgents" selectedMode="Reviewer"></e-aiassistview-agentmodesettings>
</ejs-aiassistview>
```

## Tracking Mode Changes

The `agentModeChange` event is raised when the user selects a built-in mode or a custom agent. Its `args.payload` has:

| Field | Description |
|-------|-------------|
| `threadId` | Id of the conversation. |
| `agentMode` | The selected mode or custom agent name. |
| `agentId` | `agent`, `ask` or `plan` for the built-in modes; the custom agent id otherwise. |

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `agentModeSettings.enable` | Property | `boolean` | `false` | Shows the mode button. |
| `agentModeSettings.selectedMode` | Property | `InteractionMode \| string` | `Agent` | Selected mode or custom agent name. |
| `agentModeSettings.customAgents` | Property | `CustomAgentItem[]` | `[]` | Custom agents in the mode menu. |
| `planning` | Property | `boolean \| { approval?: boolean }` | `null` | Turns on the plan function. See [Plans, Checkpoints and Tool-Call Controls](plans-checkpoints-tool-controls.md). |
| `agentModeChange` | Event | `EmitType<AssistEventArgs>` | - | Fires when the user selects a mode or custom agent. |

## Default Behavior

- The mode button is hidden and the mode is `Agent`.
- `selectedMode` defaults to `InteractionMode.Agent`.

## Edge Cases and Restrictions

- A custom agent name must match `selectedMode` ignoring case; an id does not work.
- A custom agent named `Ask` or `Plan` replaces the built-in item of that name.
- An empty `tools` list means the custom agent has no tools.

## Best Practices

- Set `selectedMode` explicitly when the default `Agent` mode is not appropriate for the application.
- Use `Ask` for read-only question answering and `Plan` when users want to review steps before action.
- Use `agentModeChange` to keep your own UI in step with the mode.

## Limitations

- The source defines `selectedMode` on the agent mode settings object, and its doc comment accepts a custom agent name. The UG is the same; no top-level `selectedMode` property is documented.
- `planning` is a top-level property, not part of `agentModeSettings`; the UG groups it with agent plans.
