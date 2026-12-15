# Matrix and Dynamic Panel

Use these schema patterns when an ASP.NET Core form needs a matrix question or a repeatable field group. The PageModel pattern uses `Dictionary<string, object>` for properties and `List<object>` for layout so additional widget and container properties survive JSON serialization.

- A matrix is a field definition referenced by a regular `field` layout node.
- A dynamic panel has a property definition and a `dynamicPanel` layout node; its `children` contain the repeated field nodes.

## Matrix

Set `type` and `widget` to `"matrix"`. `matrixRows` contains objects with stable row `name` values and visible `label`s. `matrixOptions` contains column labels; `inputType` selects the response control.

```json
{
  "matrix": {
    "id": "matrix_1797061495342_887",
    "name": "matrix_192",
    "type": "matrix",
    "label": "Matrix",
    "widget": "matrix",
    "inputType": "radio",
    "matrixRows": [
      { "name": "row1", "label": "Row 1" },
      { "name": "row_2", "label": "Row 2" },
      { "name": "row_3", "label": "Row 3" }
    ],
    "matrixOptions": ["Column 1", "Column 2", "Column 3"]
  }
}
```

Add it to `layout` as `{ "type": "field", "propertyId": "matrix" }`. A matrix is a field, not a layout container.

## Dynamic panel

A dynamic panel models a repeatable group. Its property uses `type: "array"` and `widget: "dynamicPanel"`. The layout node uses `type: "dynamicPanel"` and includes `children`; each child field definition remains at the root of `properties`.

```json
{
  "dynamicPanel": {
    "id": "dynamicPanel_1797061528622_276",
    "name": "dynamicPanel_109",
    "type": "array",
    "label": "Dynamic Panel",
    "widget": "dynamicPanel",
    "viewType": "list"
  },
  "emailAddress": {
    "id": "textbox_1797061544335_328",
    "name": "emailAddress",
    "type": "string",
    "label": "Email Address",
    "textboxType": "email",
    "required": true,
    "widget": "textbox"
  },
  "password": {
    "id": "textbox_1797061544335_66",
    "name": "password",
    "type": "string",
    "label": "Password",
    "textboxType": "password",
    "required": true,
    "minLength": 6,
    "widget": "textbox"
  },
  "rememberMe": {
    "id": "checkbox_1797061544335_714",
    "name": "remember",
    "type": "boolean",
    "label": "Remember Me",
    "widget": "checkbox"
  }
}
```

Place the group in `layout` using the property key and repeated child references:

```json
{
  "type": "dynamicPanel",
  "propertyId": "dynamicPanel",
  "children": [
    { "type": "field", "propertyId": "emailAddress" },
    { "type": "field", "propertyId": "password" },
    { "type": "field", "propertyId": "rememberMe" }
  ]
}
```

This example uses `viewType: "list"`. Keep the repeated fields inside the panel's `children`, not as siblings in the root layout.

## Complete Razor Pages example

The PageModel below defines a matrix and repeatable contact group in one schema. The anonymous field and layout objects are serialized with their lower-camel-case property names.

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Newtonsoft.Json;

namespace NetCore_Test.Pages
{
    public class IndexModel : PageModel
    {
        public FormSchemaData FormSchema { get; set; }

        public void OnGet()
        {
            FormSchema = new FormSchemaData
            {
                Version = "0.1.0",
                Properties = new Dictionary<string, object>
                {
                    ["matrix"] = new
                    {
                        id = "matrix_satisfaction",
                        name = "satisfaction",
                        type = "matrix",
                        label = "Satisfaction",
                        widget = "matrix",
                        inputType = "radio",
                        matrixRows = new[]
                        {
                            new { name = "service", label = "Service" },
                            new { name = "quality", label = "Quality" }
                        },
                        matrixOptions = new[] { "Poor", "Good", "Excellent" }
                    },
                    ["contacts"] = new
                    {
                        id = "dynamicPanel_contacts",
                        name = "contacts",
                        type = "array",
                        label = "Contacts",
                        widget = "dynamicPanel",
                        viewType = "list"
                    },
                    ["contactName"] = new
                    {
                        id = "textbox_contact_name",
                        name = "contactName",
                        type = "string",
                        label = "Contact Name",
                        widget = "textbox"
                    },
                    ["contactEmail"] = new
                    {
                        id = "textbox_contact_email",
                        name = "contactEmail",
                        type = "string",
                        label = "Contact Email",
                        textboxType = "email",
                        widget = "textbox"
                    }
                },
                Layout = new List<object>
                {
                    new { type = "field", propertyId = "matrix" },
                    new
                    {
                        type = "dynamicPanel",
                        propertyId = "contacts",
                        children = new object[]
                        {
                            new { type = "field", propertyId = "contactName" },
                            new { type = "field", propertyId = "contactEmail" }
                        }
                    }
                },
                Settings = new SchemaSettings
                {
                    Name = "Feedback and Contacts",
                    ValidationMode = "description"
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
            public SchemaSettings Settings { get; set; }
        }

        public class SchemaSettings
        {
            [JsonProperty("name")]
            public string Name { get; set; }

            [JsonProperty("validationMode")]
            public string ValidationMode { get; set; }
        }
    }
}
```

Bind the PageModel schema in the Razor page:

```cshtml
@page
@model NetCore_Test.Pages.IndexModel

<ejs-form-builder id="form-builder-control"
                  schema="@Model.FormSchema">
</ejs-form-builder>
```

The schema keeps all field definitions in `Properties`; the dynamic-panel layout node points to the panel property and nests references to its repeated fields. For wizard pages, see [Interactive Authoring and Design](interactive-design-features.md). For the overall schema model, see [Form Schema](form-schema.md).
