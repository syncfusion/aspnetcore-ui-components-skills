# MCP Integration in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Configure the MCP Server](#configure-the-mcp-server)
- [Configure AI AssistView with MCP](#configure-ai-assistview-with-mcp)
- [Remote MCP Servers in the Control](#remote-mcp-servers-in-the-control)
- [Run and Test](#run-and-test)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)

## Overview

The AI AssistView can be integrated with a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) backend. The UG page is **MCP in ASP.NET Core AI AssistView**. Its sample connects the control to a Node.js MCP-style server that calls OpenAI and reads local files. Users type `@filename` in the prompt box; the server reads the file under a configured base directory and adds its contents to the model context.

## Prerequisites

1. Node.js 16 or higher, with npm.
2. An OpenAI account and an API key.
3. The `Syncfusion.EJ2.AspNet.Core` NuGet package.
4. The `Markdig` NuGet package, for parsing Markdown responses.

## Configure the MCP Server

Install the server dependencies in a server folder:

```bash
npm install express cors @modelcontextprotocol/sdk
```

Create `mcp-server.mjs`. The server:

- exposes `GET /events` (Server-Sent Events) and `POST /messages`;
- registers the tools `text.generate` (OpenAI Chat Completions) and `fs.read` (reads a file under the base directory only);
- provides `POST /assist/chat` for the control;
- detects `@filename` tokens in prompts, reads the files and attaches their contents to the conversation;
- keeps session history in memory, keyed by a `sessionId` sent from the client.

The server uses Node.js ES modules, `express`, `cors` and `@modelcontextprotocol/sdk`, and reads the OpenAI key from `OPENAI_API_KEY`.

## Configure AI AssistView with MCP

Send the prompt, including any `@` file references, from the `promptRequest` event to `/assist/chat`. The server extracts the unique file references, reads them safely from `FS_BASE_DIR`, and injects their contents as contextual messages, so the model sees both the prompt and the files.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
</div>

<script>
    var assistObj;
    var sessionId = crypto.randomUUID();
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        fetch('http://localhost:3000/assist/chat', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ sessionId: sessionId, prompt: args.prompt })
        })
        .then(function (r) { return r.json(); })
        .then(function (data) { assistObj.addPromptResponse(data.text); })
        .catch(function () { assistObj.addPromptResponse('Failed to connect to the MCP server.'); });
    }
</script>
```

The `localhost` address above is the placeholder for your own MCP server; replace it with the address your server runs at.

In the prompt box, users type `@` to select files. The contents of the mentioned files are included in the AI context.

## Remote MCP Servers in the Control

The control also has an `mcpServers` property for remote MCP servers that the model can use directly, without a server you write yourself. See [Connectors and Skills](connectors-and-skills.md) for the `mcpServers` and `allowCustomConnectors` settings.

## Run and Test

1. Start the MCP server with `node mcp-server.mjs` in the server folder.
2. Run the ASP.NET Core application; the AI AssistView control renders and connects to the server.

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `promptRequest` | Event | `EmitType<PromptRequestEventArgs>` | - | Sends the prompt, including `@` file references, to the MCP server. |
| `addPromptResponse(response)` | Method | `void` | - | Shows the server's answer as the response to the open prompt. |
| `mcpServers` | Property | `McpServer[]` | `[]` | Remote MCP servers the model can use (`id`, `name`, `url`, `description`, `authorization`, `headers`). |

## Default Behavior

- The control sends prompts only to the handler you write in `promptRequest`.
- `@` file references are text in the prompt until your server reads the files.

## Edge Cases and Restrictions

- The server reads only files under `FS_BASE_DIR`; paths outside it are rejected.
- Remote MCP servers in `mcpServers` require a provider that supports MCP.

## Best Practices

- Keep `FS_BASE_DIR` narrow, and resolve file paths on the server, never trust a path from the browser.
- Store the OpenAI key in configuration or environment variables, not in the page.
- Keep the MCP server on the same origin or allow its origin through CORS deliberately.

## Troubleshooting

- `401` or `403` from OpenAI: check `OPENAI_API_KEY` and the model deployment name.
- File path errors: check that `FS_BASE_DIR` is set and that paths are relative to it.
- CORS errors: check that the server allows the origin of the page.
- SSE stream: run `curl -N http://localhost:3000/events` to check that the stream is active.

## Limitations

- The UG sample is a Node.js server that you write and run; the control does not ship an MCP server.
- The `mcpServers` property is declared in the EJ2 source; the UG sample does not use it.
- The UG sample is written in JavaScript and Razor; it is not generated by the control.
