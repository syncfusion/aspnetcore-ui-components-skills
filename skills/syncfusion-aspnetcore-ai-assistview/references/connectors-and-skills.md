# Connectors and Skills in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Configuring Connectors](#configuring-connectors)
- [Configuring Skills](#configuring-skills)
- [Selecting Connectors and Skills](#selecting-connectors-and-skills)
- [Composer Tools](#composer-tools)
- [Remote MCP Servers](#remote-mcp-servers)
- [Custom Connectors](#custom-connectors)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

Connectors are groups of tools that the assistant can use, and skills are reusable instructions that users add to a prompt. In the prompt input, users type `@` to pick connectors and `/` to pick skills, and they manage them in the Skills & connectors view. The UG page is **Connectors and skills**.

## Configuring Connectors

`connectors` sets the connectors the assistant can use. They appear in the `@` menu and in the Skills & connectors view, where users enable them and set tool permissions.

| Connector field | Description |
|-----------------|-------------|
| `id`, `name`, `description` | Identity and text of the connector. |
| `status` | `connected`, `needs_auth` or `error`. |
| `tools` | The tools of the connector. |
| `enabled` | Whether the connector is enabled. |
| `serverUrl` | Set when the connector is a remote MCP server. |
| `defaultPermission` | `allow`, `ask` or `block`, for tools without their own permission. |

Each tool has an `id`, a `description`, an `effect`, a `permission` (`allow`, `ask` or `block`) and a `destructive` flag. When `connectors` is empty, the connectors of the provider are used.

```razor
@using Syncfusion.EJ2.InteractiveChat;

@{
    var connectors = new[]
    {
        new
        {
            id = "docs", name = "Docs search", description = "Searches product documentation",
            status = "connected", enabled = true, defaultPermission = "ask",
            tools = new[] { new { id = "search", description = "Search docs", effect = "read", permission = "allow", destructive = false } }
        }
    };
}

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" connectors="@connectors" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
</div>
```

## Configuring Skills

`skills` sets the skills offered with `/` in the prompt input. Each skill has an `id`, a `name`, a `description` and the `instructions` that are added for the model when the skill is used.

```razor
@{
    var skills = new[]
    {
        new { id = "summarize", name = "Summarize", description = "Short summary of the text", instructions = "Summarize the text in three bullet points." }
    };
}

<ejs-aiassistview id="aiAssistView" skills="@skills" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Selecting Connectors and Skills

Typing `@` opens the list of connectors, and typing `/` opens the list of skills. The `mentionSelect` event is raised when a connector or skill is selected; set `cancel` to `true` to stop the selection. The `promptRequest` arguments carry the prompt text in `prompt` and its parts in `segments`; a connector or skill part has the type `mention`. `promptPlaceholder` sets the text shown in an empty prompt input.

```razor
<ejs-aiassistview id="aiAssistView"
                  promptPlaceholder="Ask a question, type @ for connectors or / for skills"
                  mentionSelect="onMentionSelect"
                  promptRequest="onPromptRequest"
                  created="onCreated">
</ejs-aiassistview>

<script>
    function onMentionSelect(args) {
        // args.cancel = true stops the selection
    }
    function onPromptRequest(args) {
        var selected = (args.segments || []).filter(function (s) { return s.type === 'mention'; });
        console.log(args.prompt, selected);
    }
</script>
```

## Composer Tools

`composerTools` adds toggles to the + menu of the prompt input. Each tool has an `id`, a `name`, an `icon`, a `description`, `exclusiveWith` (ids of tools that cannot be on together) and `instructions`. The ids of the selected tools are sent with the prompt.

```razor
@{
    var composerTools = new[]
    {
        new { id = "web", name = "Web search", icon = "e-icons e-globe", description = "Search the web", exclusiveWith = new string[] { }, instructions = "Use web search for current facts." }
    };
}

<ejs-aiassistview id="aiAssistView" composerTools="@composerTools" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Remote MCP Servers

`mcpServers` lists remote MCP servers the model can use. Each server has an `id`, a `name`, a `url`, a `description`, an `authorization` value and `headers`. When it is set, it replaces the `mcpServers` option of the provider. Providers that support MCP servers, such as the OpenAI provider, use it. For a Node.js MCP server that your application runs, see [MCP Integration](mcp-integration.md).

## Custom Connectors

When `allowCustomConnectors` (default `false`) is `true`, users can add their own remote MCP servers in the Skills & connectors view. The provider must support MCP. The `customConnectorAdd` event is raised when a user adds a server and the provider has no `connect` method. Its arguments have `connectorName`, `url` and `headers`, and the connector is listed unless the event is canceled.

```razor
<ejs-aiassistview id="aiAssistView" allowCustomConnectors="true" customConnectorAdd="onCustomConnectorAdd" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>

<script>
    function onCustomConnectorAdd(args) {
        console.log(args.connectorName, args.url);
    }
</script>
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `connectors` | Property | `Connector[]` | `[]` | Connectors the assistant can use. |
| `skills` | Property | `Skill[]` | `[]` | Skills offered with `/`. |
| `composerTools` | Property | `ComposerTool[]` | `[]` | Toggles in the + menu. |
| `mcpServers` | Property | `McpServer[]` | `[]` | Remote MCP servers. |
| `allowCustomConnectors` | Property | `boolean` | `false` | Lets users add remote MCP servers. |
| `promptPlaceholder` | Property | `string` | - | Text shown in an empty prompt input. |
| `mentionSelect` | Event | `EmitType<MentionSelectEventArgs>` | - | A connector or skill is selected; `cancel` stops it. |
| `customConnectorAdd` | Event | `EmitType<CustomConnectorAddEventArgs>` | - | A user adds a custom connector. |

## Default Behavior

- No connectors, skills or composer tools are offered unless the properties are set.
- Custom connectors are not allowed.

## Edge Cases and Restrictions

- When `connectors` is empty, the connectors of the provider are used.
- A tool with no `permission` uses the connector's `defaultPermission`.
- Custom connectors need a provider that supports MCP.

## Best Practices

- Set `permission` to `ask` or `block` for destructive tools.
- Read the `mention` segments in `promptRequest` and send the matching instructions or tools to your AI service.
- Keep the list of skills short and specific.

## Limitations

- The `Connector`, `Skill`, `ComposerTool` and `McpServer` types are declared in the EJ2 source; the fields listed here are those of the UG.
- `allowCustomConnectors` is declared in the source with a `false` default.
