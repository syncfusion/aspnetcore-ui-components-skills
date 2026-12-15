# Interactive Authoring and Design

This reference covers the AI Assistant, inline editing, wizard paging, design toolbar placement, and complete-schema import in ASP.NET Core Razor Pages. Use the tag-helper properties for settings and JavaScript callback names for events.

## AI Assistant

The AI Assistant is configured through the `AIAssistantSettings` model and the `aiAssistantPromptRequest` callback. This sample uses a local prompt-to-schema mapping so it works without an external AI service. For production, replace the fixed response with a call to your server-side AI service and validate its response before applying it.

### Page model

The `Schema` class uses a dictionary of `object` and a list of `object`, following the Razor Pages model pattern. That keeps the schema flexible for all field and layout nodes.

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Newtonsoft.Json;
using Syncfusion.EJ2.FormBuilder;

namespace NetCore_Test.Pages
{
    public class IndexModel : PageModel
    {
        public Schema FormSchema { get; set; }
        public AIAssistantSettings AiAssistantSettings { get; set; }

        public void OnGet()
        {
            FormSchema = new Schema
            {
                Version = "0.1.0",
                Properties = new Dictionary<string, object>(),
                Layout = new List<object>(),
                Settings = new SchemaSettings
                {
                    Name = "Untitled Form",
                    Width = "100%"
                }
            };

            AiAssistantSettings = new AIAssistantSettings
            {
                Enable = true,
                Placeholder = "Ask AI to create or update your form",
                PromptSuggestions = new[]
                {
                    "Create a customer feedback form"
                }
            };
        }

        public class Schema
        {
            [JsonProperty("version")]
            public string Version { get; set; }

            [JsonProperty("properties")]
            public Dictionary<string, object> Properties { get; set; }

            [JsonProperty("layout")]
            public List<object> Layout { get; set; }

            [JsonProperty("settings")]
            public SchemaSettings Settings { get; set; }
        }

        public class SchemaSettings
        {
            [JsonProperty("name")]
            public string Name { get; set; }

            [JsonProperty("width")]
            public string Width { get; set; }
        }
    }
}
```

### Razor Page

Bind the PageModel settings and callback to the Form Builder tag helper:

```cshtml
@page
@model NetCore_Test.Pages.IndexModel
@using Syncfusion.EJ2.FormBuilder

<ejs-form-builder id="ai-form-builder-control"
                  schema="@Model.FormSchema"
                  aiAssistantSettings="@Model.AiAssistantSettings"
                  aiAssistantPromptRequest="onAIAssistantPromptRequest">
</ejs-form-builder>
```

The callback below handles a known prompt locally, updates the form schema in build mode, and supplies preview values in preview mode:

```html
<script>
    var contactSchema = {
        version: "0.1.0",
        properties: {
            fullName: {
                id: "textbox_full_name",
                name: "fullName",
                type: "string",
                label: "Full Name",
                widget: "textbox",
                required: true
            },
            email: {
                id: "textbox_email",
                name: "email",
                type: "string",
                label: "Email Address",
                textboxType: "email",
                widget: "textbox",
                required: true
            },
            submit: {
                id: "submit_button",
                name: "submit",
                type: "button",
                label: "Submit",
                buttonType: "submit",
                widget: "button"
            }
        },
        layout: [
            { type: "field", propertyId: "fullName" },
            { type: "field", propertyId: "email" },
            { type: "field", propertyId: "submit" }
        ],
        settings: { name: "Customer Feedback" }
    };

    function onAIAssistantPromptRequest(args) {
        var element = document.getElementById("ai-form-builder-control");
        var builder = element && element.ej2_instances[0];

        if (!builder) {
            console.error("The Form Builder instance is not available.");
            return;
        }

        if (!args || args.prompt !== "Create a customer feedback form") {
            builder.addAIPromptResponse(
                "Try the suggested prompt: Create a customer feedback form.",
                true,
                true
            );
            return;
        }

        if (args.source === "build") {
            builder.setSchema(contactSchema);
        } else if (args.source === "preview") {
            builder.setPreviewFormData({
                fullName: "Ada Lovelace",
                email: "ada@example.com"
            });
        }

        builder.addAIPromptResponse("The form is ready.", true, true);
    }
</script>
```

The event arguments contain `prompt`, `request`, and `source` (`build` or `preview`). Use `setSchema` for generated forms and `setPreviewFormData` for preview values. The code above is a deterministic integration sample, not a hosted AI service.

## Inline editing

Inline editing allows authors to change supported canvas text, including field labels and descriptions, without opening the property panel. Bind a populated schema and enable the tag-helper setting:

```cshtml
@page
@model NetCore_Test.Pages.WizardModel

<ejs-form-builder id="form-builder-control"
                  schema="@Model.FormSchema"
                  enableInlineEditing="true">
</ejs-form-builder>
```

This uses the populated `FormSchema` from the wizard PageModel example below. Bind any populated schema with fields before testing inline edits.

## Wizard paging

Use the design toolbar's **Add page** action to start a page-based form or add another page. Authors can navigate to a page and collapse or expand its content from the page toolbar. Each `page` node stores `pageTitle`, `pageSubtitle`, and child layout nodes. Set `settings.formType` to `"wizard"` for wizard behavior.

Page-specific settings control progress and the post-submission experience:

- `showProgressbar: true` displays a progress bar for a multi-page wizard. Set `progressbarPosition` to `Top` or `Bottom`.
- `showThankYouPage: true` displays a completion page after successful submission. Use `thankYouPageContent` to customize its HTML content.
- `showRestartButton: true` enables the restart button on the completion page. `restartButton` is an array of button options; each option can set `label`, `type`, `style`, `iconCss`, `iconPosition`, and `disabled`.

These settings are schema-level settings, not page-node properties. The complete sample below configures the page-specific options, including a customized restart button.

The PageModel can represent each page and its children as anonymous objects in `List<object>`:

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Newtonsoft.Json;

namespace NetCore_Test.Pages
{
    public class WizardModel : PageModel
    {
        public FormSchemaData FormSchema { get; set; }

        public void OnGet()
        {
            FormSchema = new FormSchemaData
            {
                Version = "0.1.0",
                Properties = new Dictionary<string, object>
                {
                    ["firstName"] = new
                    {
                        id = "textbox_first_name",
                        name = "firstName",
                        type = "string",
                        label = "First Name",
                        widget = "textbox"
                    },
                    ["email"] = new
                    {
                        id = "textbox_email",
                        name = "email",
                        type = "string",
                        label = "Email Address",
                        widget = "textbox"
                    }
                },
                Layout = new List<object>
                {
                    new
                    {
                        type = "page",
                        id = "page_contact",
                        name = "contact",
                        pageTitle = "Contact",
                        pageSubtitle = "Your contact details",
                        children = new object[]
                        {
                            new { type = "field", propertyId = "firstName" }
                        }
                    },
                    new
                    {
                        type = "page",
                        id = "page_account",
                        name = "account",
                        pageTitle = "Account",
                        pageSubtitle = "",
                        children = new object[]
                        {
                            new { type = "field", propertyId = "email" }
                        }
                    }
                },
                Settings = new WizardSettings
                {
                    Name = "Registration",
                    FormType = "wizard",
                    ShowProgressbar = true,
                    ProgressbarPosition = "Bottom",
                    ShowThankYouPage = true,
                    ShowRestartButton = true,
                    RestartButton = new List<object>
                    {
                        new
                        {
                            label = "Restart form",
                            style = "success",
                            iconCss = "",
                            iconPosition = "Left",
                            disabled = false
                        }
                    }
                }
            };
        }

        public class FormSchemaData
        {
            [JsonProperty("version")]
            public string Version { get; set; }

            [JsonProperty("properties")]
            public Dictionary<string, object> Properties { get; set; }

            [JsonProperty("layout")]
            public List<object> Layout { get; set; }

            [JsonProperty("settings")]
            public WizardSettings Settings { get; set; }
        }

        public class WizardSettings
        {
            [JsonProperty("name")]
            public string Name { get; set; }

            [JsonProperty("formType")]
            public string FormType { get; set; }

            [JsonProperty("showProgressbar")]
            public bool ShowProgressbar { get; set; }

            [JsonProperty("progressbarPosition")]
            public string ProgressbarPosition { get; set; }

            [JsonProperty("showThankYouPage")]
            public bool ShowThankYouPage { get; set; }

            [JsonProperty("thankYouPageContent")]
            public string ThankYouPageContent { get; set; }

            [JsonProperty("showRestartButton")]
            public bool ShowRestartButton { get; set; }

            [JsonProperty("restartButton")]
            public List<object> RestartButton { get; set; }
        }
    }
}
```

Bind it in `Pages/Wizard.cshtml`:

```cshtml
@page
@model NetCore_Test.Pages.WizardModel

<ejs-form-builder id="wizard-form-builder"
                  schema="@Model.FormSchema">
</ejs-form-builder>
```

Keep every field definition at the root of `properties`. Each page's `children` must reference a property key that exists there.

## Design toolbar positioning

Configure `designToolbarSettings` with a `DesignToolbarSettings` model in the PageModel. The default is horizontal at `BottomCenter`; valid positions are `TopCenter`, `BottomCenter`, `TopLeft`, `TopRight`, `BottomLeft`, and `BottomRight`. For vertical orientation, choose a corner position.

```csharp
using Microsoft.AspNetCore.Mvc.RazorPages;
using Syncfusion.EJ2.FormBuilder;

public class IndexModel : PageModel
{
    public DesignToolbarSettings DesignToolbarSettings { get; set; }

    public void OnGet()
    {
        DesignToolbarSettings = new DesignToolbarSettings
        {
            Orientation = ToolbarOrientation.Vertical,
            Position = ToolbarPosition.TopRight
        };
    }
}
```

```cshtml
@page
@model IndexModel

<ejs-form-builder id="form-builder-control"
                  designToolbarSettings="@Model.DesignToolbarSettings">
</ejs-form-builder>
```

Use `ToolbarOrientation.Horizontal` or `ToolbarOrientation.Vertical` for orientation.
Use `ToolbarPosition.TopCenter`, `ToolbarPosition.BottomCenter`,
`ToolbarPosition.TopLeft`, `ToolbarPosition.TopRight`,
`ToolbarPosition.BottomLeft`, or `ToolbarPosition.BottomRight` for position.
`TopCenter` and `BottomCenter` are horizontal positions.

## Import a complete schema

Pass the complete schema through the `schema` attribute so its `properties`, `layout`, and `settings` remain together. Enable file selection in the import dialog with `enableFileUploadImport="true"`:

```cshtml
@page
@model NetCore_Test.Pages.IndexModel
@using Syncfusion.EJ2.FormBuilder

<ejs-form-builder id="form-builder-control"
                  schema="@Model.FormSchema"
                  enableFileUploadImport="true">
</ejs-form-builder>
```

The default is `false`; the existing schema paste/import action remains available. When importing page or dynamic panel schemas, preserve nested layout nodes and their property references. See [Matrix and Dynamic Panel](matrix-and-dynamic-panel.md) for those schema patterns.
