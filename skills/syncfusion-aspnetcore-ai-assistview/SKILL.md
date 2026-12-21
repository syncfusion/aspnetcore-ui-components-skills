---
name: syncfusion-aspnetcore-ai-assistview
description: Implement the Syncfusion ASP.NET Core AI AssistView control for interactive AI-powered assistance interfaces. Use this skill when implementing AI assistants, prompt suggestions, connectors and skills in the prompt editor, custom views, file attachments, markdown responses, customizable templates, regenerable responses, reasoning display (chain of thought, `showReasoning`), generative UI interfaces (`generativeUi`, `uiTemplates`), Text-to-Speech conversion, Speech-to-Text voice input, response metrics, or customizing advanced AI conversation UI in ASP.NET Core applications. Also covers human-in-the-loop approval, permission modes (Manual, Auto, Bypass), tool activity and multi-agent activity, agent, plan and ask modes, plans and checkpoints, conversation history and multiple-chat split view, sources and citations, quote reply, prompt history recall, answer feedback, smart auto-scroll, math equations (KaTeX), Mermaid diagrams, Model Context Protocol (MCP) connectors, model picker, file preview, budgets and usage, voice mode.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# Syncfusion ASP.NET Core AI AssistView Control

## Overview

The Syncfusion AI AssistView is a comprehensive component for building AI-powered assistance interfaces in ASP.NET Core applications. It provides support for:
- Configurable prompt suggestions with custom headers
- Prompt-response collections with markdown rendering
- File attachments with validation and size restrictions
- Custom views and templates for complete UI control
- Event-driven architecture for real-time interaction
- Toolbar customization for both header and footer areas
- Icon customization for prompts and responses
- Agent controls for approvals, tool calls, modes, plans and checkpoints
- Conversation history, multiple-chat split view and conversation branching
- Rich responses with sources, citations, math (KaTeX) and Mermaid diagrams

## Key Features

- **Prompt Suggestions**: Guide users with `StarterPrompt` suggestions (`label` for the chip, `prompt` for the text sent)
- **Markdown Support**: Render formatted content with built-in markdown converter
- **Custom Templates**: Customize banners, prompts, responses, and suggestions
- **File Attachments**: Enable users to attach files with the prompt
- **Multiple Views**: Support for Assist and Custom view types
- **Toolbar Customization**: Customize header and footer toolbar items
- **Icon Customization**: Personalize prompt and response avatars
- **Stop Responding**: Cancel in-progress AI responses with the stop responding button
- **Header Visibility**: Show or hide the header bar via `showHeader`
- **Helpful Feedback**: Mark responses as helpful using `PromptModel.isResponseHelpful`
- **Event Driven**: Full event lifecycle for complete control
- **Methods**: Dynamic prompt execution and response management
- **Regenerate Responses**: Request alternative AI responses for existing prompts without resubmission
- **Reasoning**: Show the model's reasoning summary above answers with `showReasoning`, `reasoning` and `reasoningEffort`
- **Generative UI**: Render model-generated cards, forms and buttons with `generativeUi` and `uiTemplates`
- **Text-to-Speech**: Convert AI responses into spoken audio with customizable voice settings
- **Speech-to-Text**: Convert spoken words into text using the device's microphone for voice-based prompt input
- **Response Metrics**: Show the duration of each answer and its token usage in a response details dialog with `showResponseMetrics`
- **Connectors and Skills**: Select connectors with `@` and skills with `/` in the prompt input, with `connectors`, `skills` and `mentionSelect`
- **Human-in-the-Loop Approval**: Permission mode button (`Manual`, `Auto`, `Bypass`), tool approval, tool argument editing and clarifying questions
- **Tool Activity and Multi-Agent Activity**: Show tool call cards (`showToolCalls`), agent badges (`agents`, `subAgents`) and agent handoffs
- **Agent, Plan and Ask Modes**: Mode button with `Agent`, `Ask` and `Plan` modes and custom agents, plan progress and plan events
- **Plans, Checkpoints and Tool Controls**: Agent plans (`planning`), checkpoints with Restore, and diff review with Accept and Reject
- **Conversation History and Split View**: History panel, conversation methods and events, storage (`conversationStorage`, `persistenceAdapter`), branching and split panes
- **Sources and Citations**: `[n]` citation chips, `showCitations`, and link confirmation (`confirmExternalLinks`, `trustedLinkDomains`)
- **Quote Reply, Prompt History and Feedback**: Quote selected text with `setQuotedText`, Up and Down prompt recall, and like or dislike answer feedback (`enableFeedback`)
- **Smart Auto-Scroll**: Follows streaming responses and pauses when the user scrolls up, with `enableScrollToBottom` and `scrollToBottom()`
- **Math and Mermaid Rendering**: LaTeX math through KaTeX and Mermaid diagrams, loaded with `libraryLoaders`
- **Model Context Protocol (MCP)**: Connect the control to an MCP backend and `@filename` context, and remote MCP servers with `mcpServers`
- **Model, Connectors and Skills**: Model picker (`models`, `selectedModel`), context window, connectors, skills, composer tools and custom connectors
- **File Preview, Budgets and Voice Mode**: File cards and preview types, token and cost budgets (`budgetSettings`), and live voice conversation (`voiceSettings`)

## Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Installation and NuGet package setup
- TagHelper registration and configuration
- CSS/script resource linking
- Basic control initialization
- Prompt suggestions and responses configuration

### Configuring Prompts and Responses
📄 **Read:** [references/assist-view-configuration.md](references/assist-view-configuration.md)
- Setting prompt text and placeholders
- Prompt-response collection initialization
- Markdown response rendering
- Prompt suggestions with headers
- Avatar customization (prompt and response icons)
- Clear button and scroll-to-bottom features
- Show or hide the header bar (`showHeader`)
- Marking a response as helpful (`PromptModel.isResponseHelpful`)

### Appearance and Styling
📄 **Read:** [references/appearance-customization.md](references/appearance-customization.md)
- Width and height configuration
- CSS class customization
- Custom styling and theming
- Component container styling

### Handling Events
📄 **Read:** [references/events-handling.md](references/events-handling.md)
- Created event for initialization
- PromptRequest event for handling prompts (with `cancel`, `attachedFiles`, `promptSuggestions`)
- PromptChanged event for text changes (with `value`, `previousValue`)
- StopRespondingClick event for cancelling in-progress responses
- Attachment events (upload, success, failure, removed, removing, click)

### Using Methods and APIs
📄 **Read:** [references/methods-and-apis.md](references/methods-and-apis.md)
- addPromptResponse() method for string and object responses
- executePrompt() method for dynamic prompt execution
- Public method signatures and usage patterns

### Templates and Custom Views
📄 **Read:** [references/templates-and-views.md](references/templates-and-views.md)
- Banner templates for welcome messages
- Prompt item templates for custom prompt rendering
- Response item templates for response customization
- Response animation templates for custom loading indicators while the response is being generated
- Suggestion item templates
- Footer templates for custom actions
- Custom view types and active view configuration

### Toolbar Configuration
📄 **Read:** [references/toolbar-and-items.md](references/toolbar-and-items.md)
- Footer toolbar items and positioning
- Header toolbar configuration with icons
- Item types (Button, Separator, Input)
- Item alignment, visibility, and disabled states
- Tooltip text and CSS classes
- Built-in toolbar items for prompts and responses
- Custom toolbar items with templates and events
- `ToolbarItemClickedEventArgs` — item, dataIndex, cancel, event, name
- `itemClicked` event for prompt and response toolbar items
- Regenerate responses with alternative response navigation

### File Attachments
📄 **Read:** [references/file-attachments.md](references/file-attachments.md)
- Enabling file attachments
- Setting save and remove URLs
- File type restrictions (`allowedFileTypes`)
- Maximum file size configuration
- Maximum attachment count limits
- Custom attachment templates (attachmentTemplate)
- Pre-loading attached files in prompts (`PromptModel.attachedFiles`)

### Agent Controls

#### Human-in-the-Loop Approval
📄 **Read:** [references/human-in-the-loop-approval.md](references/human-in-the-loop-approval.md)
- Permission mode button with `Manual`, `Auto` and `Bypass` (`enablePermissionMode`)
- Tool approval (`toolApproval` event) and tool argument editing (`allowToolArgumentEditing`)
- Clarifying questions with `askUser` and the `questionAnswered` event

#### Tool Activity Display
📄 **Read:** [references/tool-activity-display.md](references/tool-activity-display.md)
- Showing tool calls as cards (`showToolCalls`)
- Showing the reasoning summary with `showReasoning`

#### Multi-Agent Activity
📄 **Read:** [references/multi-agent-activity.md](references/multi-agent-activity.md)
- Agent badges and names with the `agents` property
- Delegation to sub-agents with `subAgents`
- Handoffs with `responseWriter` (`setResponseAgent`, `handoffTo`) and the `agentActivity` event

#### Agent, Plan and Ask Modes
📄 **Read:** [references/agent-plan-ask-modes.md](references/agent-plan-ask-modes.md)
- Mode button with `agentModeSettings.enable` and `selectedMode` (`Agent`, `Ask`, `Plan`)
- Custom agents with `agentModeSettings.customAgents`
- The `agentModeChange` event

#### Plans, Checkpoints and Tool-Call Controls
📄 **Read:** [references/plans-checkpoints-tool-controls.md](references/plans-checkpoints-tool-controls.md)
- Agent plans with `planning` and plan progress with `showPlanProgress`
- Checkpoints with `showCheckpoints`, `restoreCheckpoint()` and the `checkpointRestore` event
- Diff review with the `diffDecision` event

#### Auto and Bypass Modes
📄 **Read:** [references/auto-bypass-modes.md](references/auto-bypass-modes.md)
- Permission modes and what each one runs without asking
- Enabling the mode button with `enablePermissionMode`

### Conversations and Interactions

#### Conversation History
📄 **Read:** [references/conversation-history.md](references/conversation-history.md)
- History panel with `showConversationHistory`, `conversationHistory` and `activeConversationId`
- Conversation methods (`createConversation`, `selectConversation`, `deleteConversation`, `deleteAllConversations`)
- Storage with `conversationStorage` (`Memory`, `LocalStorage`, `Auto`) and `persistenceAdapter`
- Branching with `forkConversation`, `getBranches` and `openBranchList`

#### Multiple-Chat Split View
📄 **Read:** [references/split-view.md](references/split-view.md)
- Opening conversations side by side from the history panel
- Pane limit and the `viewChange` event

#### Sources and Citations
📄 **Read:** [references/sources-and-citations.md](references/sources-and-citations.md)
- Sources in `addPromptResponse` and `[n]` citation markers
- `showCitations` and link confirmation (`confirmExternalLinks`, `trustedLinkDomains`)

#### Quote Selected Text
📄 **Read:** [references/quote-selected-text.md](references/quote-selected-text.md)
- Quoting selected text and the `setQuotedText` method
- The `quote` field of the `promptRequest` arguments

#### Prompt History Recall
📄 **Read:** [references/prompt-history-recall.md](references/prompt-history-recall.md)
- Up and Down keys recall earlier prompts of the conversation

#### Answer Feedback
📄 **Read:** [references/answer-feedback.md](references/answer-feedback.md)
- Like and dislike buttons with `enableFeedback`
- The `responseFeedback` event and stored feedback fields

#### Smart Auto-Scroll
📄 **Read:** [references/smart-auto-scroll.md](references/smart-auto-scroll.md)
- Following streaming responses and pausing when the user scrolls up
- `enableScrollToBottom` and `scrollToBottom()`

### Models, Connectors and Usage

#### Agent and Model Settings
📄 **Read:** [references/agent-and-model-settings.md](references/agent-and-model-settings.md)
- Model picker with `models` and `selectedModel`
- Context window indicator with `contextWindowSettings`
- Model capabilities (`reasoningEffort`, `showReasoning`, `webSearch`, `maxTokens`, `maxToolRounds`, `topK`)

#### Connectors and Skills
📄 **Read:** [references/connectors-and-skills.md](references/connectors-and-skills.md)
- Connectors, skills and composer tools with `@` and `/` selection
- Remote MCP servers (`mcpServers`) and custom connectors (`allowCustomConnectors`)

#### File Preview
📄 **Read:** [references/file-preview.md](references/file-preview.md)
- File cards and preview types
- Adding a generated file with `addResponseFile`

#### Budgets and Usage
📄 **Read:** [references/budgets-and-usage.md](references/budgets-and-usage.md)
- Token and cost limits with `budgetSettings` and the `budgetExceeded` event
- Conversation usage with `getConversationUsage()` and response metrics with `showResponseMetrics`

#### AI Service Integrations
📄 **Read:** [references/ai-service-integrations.md](references/ai-service-integrations.md)
- Azure OpenAI, Gemini AI, LiteLLM and Ollama setup for the `promptRequest` event
- Prerequisites, packages and troubleshooting for each service

### Advanced Response Features

#### Chain of Thought and Reasoning
📄 **Read:** [references/chain-of-thoughts.md](references/chain-of-thoughts.md)
- Showing the model's reasoning summary above each answer (`showReasoning`)
- Asking reasoning models to think with `reasoning` (`true` or a token budget) and `reasoningEffort`
- Passing reasoning to `addPromptResponse` with `details.reasoning` and `details.reasoningDurationMs`

#### Generative UI
📄 **Read:** [references/generative-ui.md](references/generative-ui.md)
- Letting the model show cards, forms and buttons with `generativeUi`
- Rendering your own interface types with `uiTemplates` and the `UiSpec` shape
- Blocking interfaces and button actions (`data-assist-action="ui-action"`)
- Configuring AI service prompts for generative responses

#### Text-to-Speech
📄 **Read:** [references/text-to-speech.md](references/text-to-speech.md)
- Enabling built-in Text-to-Speech functionality with *`e-assist-audio`* icon
- Converting AI responses into spoken audio (*Web Speech API*)
- Configuring speech settings with `e-aiassistview-textToSpeechSettings` tag helper
- Speech customization properties (*language*, *speechPitch*, *speechRate*, *volume*, *voice*)

#### Speech-to-Text
📄 **Read:** [references/speech-to-text.md](references/speech-to-text.md)
- Enabling built-in Speech-to-Text functionality for voice input
- Converting spoken words into text using *Web Speech API*
- Configuring speech recognition with `e-aiassistview-speechToTextSettings` tag helper
- Speech recognition properties (*language*, *buttonSettings*, *tooltipSettings*, *allowInterimResults*)
- Handling speech events (*onStart*, *onStop*, *transcriptChanged*, *onError*)
- Real-time transcription with interim results support

#### Response Metrics
📄 **Read:** [references/response-metrics.md](references/response-metrics.md)
- Showing the duration button and response details dialog with `showResponseMetrics` (default `true`)
- Passing `usage` and `timing` in the `details` argument of `addPromptResponse`
- Default behavior, edge cases and best practices for answer metrics

#### Math Equations
📄 **Read:** [references/math-equations.md](references/math-equations.md)
- LaTeX math with `\(...\)`, `$...$`, `$$` and `\[ \]` delimiters
- Loading KaTeX with `libraryLoaders.katex`

#### Mermaid Diagrams
📄 **Read:** [references/mermaid-diagrams.md](references/mermaid-diagrams.md)
- Fenced `mermaid` blocks rendered as diagram cards
- Loading Mermaid with `libraryLoaders.mermaid`

#### Model Context Protocol (MCP)
📄 **Read:** [references/mcp-integration.md](references/mcp-integration.md)
- Connecting the control to an MCP backend and `@filename` references
- Prerequisites, server setup, troubleshooting

#### Voice Mode
📄 **Read:** [references/voice-mode.md](references/voice-mode.md)
- Live voice conversation with `voiceSettings.enable`
- Starting and stopping with `startVoiceMode()` and `stopVoiceMode()`, and the `voiceModeChange` event

## Quick Start

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            let defaultResponse = 'For real-time prompt processing, connect the AI AssistView control to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.';
            assistObj.addPromptResponse(defaultResponse);
        }, 2000);
    }
</script>
```

## Common Patterns

### Pattern 1: Adding Prompt Suggestions
```razor
@using Syncfusion.EJ2.InteractiveChat;

@{
    var suggestions = new List<StarterPrompt>
    {
        new StarterPrompt { Label = "How do I prioritize my tasks?", Prompt = "How do I prioritize my tasks?" },
        new StarterPrompt { Label = "How can I improve my time management skills?", Prompt = "How can I improve my time management skills?" }
    };
}

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" 
        promptSuggestions="@suggestions" 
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
        setTimeout(() => {
            assistObj.addPromptResponse('Response for: ' + args.prompt);
        }, 2000);
    }
</script>
```

### Pattern 2: Markdown Response Rendering
```razor
@using Syncfusion.EJ2.InteractiveChat;
@using System.Text.Json;

@{
   var markdownData = new[]
    {
        new {
            prompt = "What is Markdown?",
            response = "# Markdown Guide\n\nMarkdown is a lightweight markup language:\n\n- **Headers:** Use `#`, `##`, `###`\n- **Bold:** `**text**` for bold\n- **Lists:** Use `-` for bullet points",
            suggestions = new string[] {"How do I use bold?"}
        }
    };
    var promptsJson = JsonSerializer.Serialize(markdownData);
}

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" 
        prompts="@markdownData" 
        promptRequest="onPromptRequest" 
        created="onCreated">
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    var prompts = @Html.Raw(promptsJson);
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            var foundPrompt = prompts.find(prompt => prompt.prompt == args.prompt);
            if (foundPrompt) {
                assistObj.addPromptResponse(foundPrompt.response);
            }
        }, 2000);
    }
</script>
```

### Pattern 3: File Attachments
```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" 
        enableAttachments="true" 
        promptRequest="onPromptRequest" 
        created="onCreated">
        <e-aiassistview-attachmentsettings 
            saveUrl=@Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Save") 
            removeUrl=@Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Remove")>
        </e-aiassistview-attachmentsettings>
    </ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('Processing your prompt with attachments');
        }, 2000);
    }
</script>
```
