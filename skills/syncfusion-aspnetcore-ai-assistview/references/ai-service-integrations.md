# AI Service Integrations in AI AssistView (ASP.NET Core)

## Table of Contents
- [Overview](#overview)
- [Common Setup](#common-setup)
- [Gemini AI](#gemini-ai)
- [LiteLLM](#litellm)
- [Ollama](#ollama)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

AI AssistView is the user interface; the prompts are sent from its `promptRequest` event to an AI service, and the service's answer is added with `addPromptResponse`. The UG pages in `EJ2_ASP.NETCORE/ai-integrations` describe four services: Azure OpenAI (`openai-integration`), Google Gemini (`gemini-integration`), LiteLLM, an OpenAI-compatible proxy (`lite-llm-integration`), and Ollama for local models (`ollama-llm-integration`). For the Model Context Protocol, see [Model Context Protocol (MCP)](mcp-integration.md).

## Common Setup

Each integration starts from the [Getting Started](getting-started.md) setup: the `Syncfusion.EJ2.AspNet.Core` package, the AI AssistView TagHelper in `index.cshtml`, and the `promptRequest` event. Markdown answers need the `Markdig` package.

```bash
NuGet\Install-Package Markdig
```

## Azure OpenAI

The Azure OpenAI integration (`openai-integration`) sends prompts to an Azure OpenAI deployment.

- **Prerequisites**: an Azure account with Azure OpenAI access, an API key, the `Syncfusion.EJ2.AspNet.Core` and `Markdig` packages.
- **Packages**: `OpenAI`, `Azure.AI.OpenAI` and `Azure.Core` are listed in the UG; the UG sample uses `HttpClient` directly and does not need the SDKs.
- **Values**: from the Azure Portal, the endpoint (`https://<resource-name>.openai.azure.com/`), the API version supported by the resource, the deployment name (for example `gpt-4o-mini`) and the API key.
- **Configuration**: the UG sets `endpoint`, `apiKey` and `deploymentName` in `index.cshtml`. Keep the key in configuration or environment variables, because the UG warns that a key in client-side code is exposed.

## Gemini AI

The Gemini integration (`gemini-integration`) uses Google's Gemini API.

- **Prerequisites**: a Google account for an API key from Google AI Studio, the `Syncfusion.EJ2.AspNet.Core` and `Markdig` packages.
- **Packages**: install `Mscc.GenerativeAI` with `NuGet\Install-Package Mscc.GenerativeAI`.
- **API key**: create the key in Google AI Studio and store it outside source control, in configuration, an environment variable or a secret manager. The UG shows the key as a `string apiKey` value in the C# file; do not commit it.
- **Code**: the UG adds the AI AssistView TagHelper in `index.cshtml` and a C# class that calls Gemini from `promptRequest`.

## LiteLLM

LiteLLM is an open-source proxy with an OpenAI-compatible API that forwards requests to providers such as OpenAI and Azure OpenAI.

- **Prerequisites**: ASP.NET Core 6.0 or higher, an OpenAI account with an API key, Python, and the `Syncfusion.EJ2.AspNet.Core` package.
- **Proxy**: install and start it with `pip install "litellm[proxy]"` and `litellm --config ".\config.yaml" --port 4000 --host 0.0.0.0`. The `config.yaml` file maps a model alias such as `openai/gpt-4o-mini` to the provider.
- **Control**: `promptRequest` sends the prompt to the proxy endpoint (`http://localhost:4000/v1/chat/completions` in the UG example), and the parsed response is added to the control.

## Ollama

Ollama runs LLM models locally.

- **Prerequisites**: Ollama installed and a model pulled, the `Syncfusion.EJ2.AspNet.Core` and `Markdig` packages.
- **Packages**: `Microsoft.Extensions.AI` and `Microsoft.Extensions.AI.Ollama`, installed with `NuGet\Install-Package`.
- **Services**: in `Program.cs`, register the controllers, a CORS policy and the chat client. The UG registers `new OllamaChatClient(new Uri("http://localhost:11434/"), "deepseek-r1")` with `AddChatClient`, using `UseDistributedCache()` and `UseLogging()`.
- **Control**: the TagHelper markup is added in `index.cshtml`, and the C# class calls the chat client from `promptRequest`.

## Troubleshooting

| Symptom | Cause to check |
|---------|----------------|
| `401 Unauthorized` (LiteLLM) | The API key or the model deployment name. |
| `Model not found` (LiteLLM) | The model name must match `model_name` in `config.yaml`. |
| CORS errors | Set `router_settings.cors_allow_origins` (LiteLLM) or the CORS policy in `Program.cs` (Ollama). |

## Best Practices

- Keep API keys in configuration or a secret store, never in the `.cshtml` or C# files.
- Call the AI service from the server, not from browser script, so that keys are not exposed.
- Use `addPromptResponse` to return the service's answer, and show an error message when the call fails.

## Limitations

- The UG pages show setup and code files as includes; the code itself is not repeated here.
- The provider names, packages and endpoints are the ones in the UG pages at the time of writing; check them against the provider's current documentation.
