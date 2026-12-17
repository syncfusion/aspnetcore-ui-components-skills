# Generative UI in AI AssistView

## Table of Contents

- [Enable Generative UI](#enable-generative-ui)
- [The UiSpec Shape](#the-uispec-shape)
- [Configure UI Templates](#configure-ui-templates)
- [Interactive Actions](#interactive-actions)
- [Configure AI for Generative UI Responses](#configure-ai-for-generative-ui-responses)
- [Properties and Methods](#properties-and-methods)
- [Limitations](#limitations)

## Enable Generative UI

Set `generativeUi` to `true` so the model can show cards, forms and buttons inside a response. The model does this through the built-in `show_ui` function. The UI arrives in the run stream as a `ui` part, which the component renders in the response. Leave `generativeUi` as `null` to use the provider option `generativeUi`.

The example below enables generative UI and sets prompt suggestions. Each suggestion is a `StarterPrompt`: `label` is the chip text and `prompt` is the text sent.

```razor
@model IndexModel
@using Syncfusion.EJ2.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      generativeUi="true"
                      promptSuggestionsHeader="Suggested Prompts"
                      promptSuggestions="@Model.PromptSuggestions"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>
```

```csharp
public List<StarterPrompt> PromptSuggestions { get; set; } = new List<StarterPrompt>
{
    new StarterPrompt { Label = "Weather in Paris", Prompt = "What is the weather in Paris today?" },
    new StarterPrompt { Label = "Dinner ideas", Prompt = "Suggest a vegetarian dinner recipe." }
};
```

## The UiSpec Shape

A generated interface is described by a `UiSpec` object. The model fills in the spec; the component renders it. Every field is data. Only `body` is Markdown.

| Field | Type | Description |
|-------|------|-------------|
| `type` | `string` | `card`, `form` or `buttons`, or a host type rendered by `uiTemplates`. |
| `title` | `string` | Optional heading. |
| `subtitle` | `string` | Optional text under the heading. |
| `body` | `string` | Markdown body. |
| `image` | `{ src: string; alt?: string }` | Optional image. |
| `facts` | `{ label: string; value: string }[]` | Label and value rows. |
| `fields` | `UiField[]` | Form inputs: `id`, `type` (`text`, `textarea`, `number`, `email`, `date`, `select`, `radio`, `checkbox`, `toggle`), `label`, and optional `placeholder`, `required`, `options`, `value`, `min`, `max`. |
| `actions` | `UiAction[]` | Buttons: `id`, `label`, optional `variant` (`primary`, `outline`, `ghost`, `danger`) and `url`. |
| `data` | `unknown` | Free data passed to a `uiTemplates` renderer. |

A `ui` part also carries `uiId`, a `status` (`active`, `submitted` or `cancelled`), and `blocking`. When `blocking` is `true`, the run waits for the user's choice before it continues. The part records the chosen `actionId` and the field `values` after submission.

## Configure UI Templates

Use `uiTemplates` to render your own interface types. It maps a `UiSpec.type` to a template: an HTML string or a function. The function receives `{ part, message, spec, data }` and returns the HTML to show. Types that have no template fall back to the built-in `card`, `form` and `buttons` rendering.

The example below renders a host type named `weather`. It escapes the spec values before it builds the HTML.

```html
<script>
    var assistObj;

    function escapeHtml(value) {
        return String(value == null ? '' : value)
            .replace(/&/g, '&amp;').replace(/</g, '&lt;')
            .replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    function onCreated() {
        assistObj = this;
        assistObj.uiTemplates = {
            'weather': function (ctx) {
                var spec = ctx.spec;
                return '<div class="e-card weather-card">' +
                    '<div class="e-card-header"><div class="e-card-header-title">' +
                    escapeHtml(spec.title) + '</div></div>' +
                    '<div class="e-card-content">' + escapeHtml(spec.subtitle) + '</div>' +
                    '<button class="e-btn e-primary" data-assist-action="ui-action" data-action="details">' +
                    'Show details</button></div>';
            }
        };
    }
</script>
```

A host template that has buttons marks each one with `data-assist-action="ui-action"` and `data-action="<id>"`. The `<id>` is the `id` of the action the button answers.

## Interactive Actions

When the user clicks a button in a `blocking` interface, the component sends the chosen `actionId` and the field `values` back to the run, and the part's `status` changes to `submitted`. An action that has a `url` raises the `uiLink` event with that URL and the `uiId` of the interface.

## Configure AI for Generative UI Responses

Set `generativeUi` to `true` and describe the interfaces you expect in your system prompt. The provider's `show_ui` function then produces a `UiSpec` that matches the type you name. The example below sends the prompt to your AI service and lets the component render the generated interface.

```razor
@model IndexModel
@using Syncfusion.EJ2.InteractiveChat

<div class="generative-ui-section">
    <ejs-aiassistview id="aiAssistView"
                      generativeUi="true"
                      promptRequest="onPromptRequest"
                      created="onCreated">
    </ejs-aiassistview>
</div>

<script>
    var assistObj = null;

    var systemPrompt = `
        You are an AI assistant. When the user asks about the weather, show a
        "weather" interface with a title (city), a subtitle (conditions) and
        a "details" action.
        Use the show_ui function for interfaces and plain Markdown for text.
    `;

    function onCreated() {
        assistObj = this;
        assistObj.uiTemplates = {
            'weather': function (ctx) {
                return '<div class="e-card"><div class="e-card-header">' +
                    '<div class="e-card-header-title">' + String(ctx.spec.title) + '</div>' +
                    '</div></div>';
            }
        };
    }

    function onPromptRequest(args) {
        // Send systemPrompt and args.prompt to your AI service with generative UI enabled.
        // Your server maps the model's reply to addPromptResponse, or the provider streams
        // the ui parts to the component directly.
    }
</script>
```

> **Note:** Your provider decides how the `show_ui` call is streamed back. The component renders `UiSpec` objects only; do not build a JSON block list for the response.

## Properties and Methods

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `generativeUi` | `boolean` | `null` | Lets the model show cards, forms and buttons (`show_ui`). Overrides the provider option `generativeUi` when set. |
| `uiTemplates` | `{ [type: string]: string \| Function }` | `null` | Renderers for generated interfaces of your own types, keyed by `UiSpec.type`. |
| `promptSuggestions` | `(string \| StarterPrompt)[]` | - | Prompt suggestions. Use `StarterPrompt` objects with `label` and `prompt`. |
| `promptSuggestionsHeader` | `string` | `''` | Heading shown above the prompt suggestions. |

## Limitations

- The UG describes a blocks-based API (`blockType`, `blocks` and `props`) for generative responses. The component source does not declare that API, so this reference does not document it. This skill follows the source: generated interfaces are `UiSpec` objects in `ui` parts, rendered through `generativeUi` and `uiTemplates`.
- The source also declares a `registerToolUI` method. This reference does not document it, because it is not used with the `ui` part flow described above.
