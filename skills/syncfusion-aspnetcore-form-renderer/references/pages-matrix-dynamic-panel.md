# Pages, Matrix, and Dynamic Panel

The ASP.NET Core Form Renderer reads pages, matrix fields, and dynamic panels from the schema passed to the `schema` tag-helper attribute. Keep field definitions at the root of `properties`; use `layout` to place fields and containers.

## Wizard pages

Each wizard step is a `page` node in `layout`. It can define `pageTitle` and `pageSubtitle`, and its `children` contain field or container nodes that reference root property keys. Set `settings.formType` to `"wizard"`:

```json
{
  "version": "0.1.0",
  "properties": {
    "firstName": {
      "id": "textbox_first_name",
      "name": "firstName",
      "type": "string",
      "label": "First Name",
      "widget": "textbox"
    },
    "email": {
      "id": "textbox_email",
      "name": "email",
      "type": "string",
      "label": "Email Address",
      "widget": "textbox"
    }
  },
  "layout": [
    {
      "type": "page",
      "id": "page_contact",
      "name": "contact",
      "pageTitle": "Contact",
      "pageSubtitle": "Your contact details",
      "children": [
        { "type": "field", "propertyId": "firstName" },
        { "type": "field", "propertyId": "email" }
      ]
    }
  ],
  "settings": {
    "name": "Contact Form",
    "formType": "wizard"
  }
}
```

Keep the field definitions in root `properties`. Every child `propertyId` must match one of its keys.

## Matrix

A matrix field uses `type: "matrix"` and `widget: "matrix"`. Set `inputType` for the response control, supply row objects in `matrixRows` with stable `name` values and visible `label`s, and define the choice columns in `matrixOptions`.

```json
{
  "satisfaction": {
    "id": "matrix_satisfaction",
    "name": "satisfaction",
    "type": "matrix",
    "label": "Satisfaction",
    "widget": "matrix",
    "inputType": "radio",
    "matrixRows": [
      { "name": "service", "label": "Service" },
      { "name": "quality", "label": "Quality" }
    ],
    "matrixOptions": ["Poor", "Good", "Excellent"]
  }
}
```

Reference the matrix as a regular field layout node, for example `{ "type": "field", "propertyId": "satisfaction" }`.

## Dynamic panel

A dynamic panel models a repeatable field group. Define its property in `properties` with `type: "array"` and `widget: "dynamicPanel"`. Its layout node uses `type: "dynamicPanel"` and contains the repeated child field nodes. Child field definitions remain in root `properties`.

```json
{
  "contacts": {
    "id": "dynamicPanel_contacts",
    "name": "contacts",
    "type": "array",
    "label": "Contacts",
    "widget": "dynamicPanel",
    "viewType": "list"
  },
  "contactName": {
    "id": "textbox_contact_name",
    "name": "contactName",
    "type": "string",
    "label": "Contact Name",
    "widget": "textbox"
  },
  "contactEmail": {
    "id": "textbox_contact_email",
    "name": "contactEmail",
    "type": "string",
    "label": "Contact Email",
    "textboxType": "email",
    "widget": "textbox"
  }
}
```

Place the group in `layout` with child references:

```json
{
  "type": "dynamicPanel",
  "propertyId": "contacts",
  "children": [
    { "type": "field", "propertyId": "contactName" },
    { "type": "field", "propertyId": "contactEmail" }
  ]
}
```

The examples use `viewType: "list"`. Keep repeated fields inside the panel's `children`, not as siblings in the root layout.

## Complete Razor Pages example

This PageModel demonstrates a two-step wizard with a matrix on the first page and a repeatable contact group on the second. Use `Dictionary<string, object>` and `List<object>` for the schema so anonymous field and layout objects can retain these extended properties.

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
                    ["satisfaction"] = new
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
                    },
                    ["submit"] = new
                    {
                        id = "submit_button",
                        name = "submit",
                        type = "button",
                        label = "Submit",
                        buttonType = "submit",
                        widget = "button"
                    }
                },
                Layout = new List<object>
                {
                    new
                    {
                        type = "page",
                        id = "page_feedback",
                        name = "feedback",
                        pageTitle = "Feedback",
                        pageSubtitle = "",
                        children = new object[]
                        {
                            new { type = "field", propertyId = "satisfaction" }
                        }
                    },
                    new
                    {
                        type = "page",
                        id = "page_contacts",
                        name = "contactsPage",
                        pageTitle = "Contacts",
                        pageSubtitle = "",
                        children = new object[]
                        {
                            new
                            {
                                type = "dynamicPanel",
                                propertyId = "contacts",
                                children = new object[]
                                {
                                    new { type = "field", propertyId = "contactName" },
                                    new { type = "field", propertyId = "contactEmail" }
                                }
                            },
                            new { type = "field", propertyId = "submit" }
                        }
                    }
                },
                Settings = new SchemaSettings
                {
                    Name = "Feedback Form",
                    FormType = "wizard"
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

            [JsonProperty("formType")]
            public string FormType { get; set; }
        }
    }
}
```

Render and submit from the Razor Page:

```cshtml
@page
@model NetCore_Test.Pages.IndexModel
@using Syncfusion.EJ2.FormRenderer

<ejs-formrenderer id="form-renderer-control"
                  schema="@Model.FormSchema"
                  submit="onSubmit">
</ejs-formrenderer>

<script>
    function onSubmit(args) {
        if (args && args.isValid) {
            console.log(args.data);
        }
    }
</script>
```

Register the Form Renderer tag helpers and scripts as shown in [Getting Started](getting-started.md). For the complete widget inventory and other containers, see [Form Schema](form-schema.md).
