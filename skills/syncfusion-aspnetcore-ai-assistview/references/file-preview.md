# File Preview in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Opening a File Preview](#opening-a-file-preview)
- [Supported File Types](#supported-file-types)
- [File Types the Assistant Can Create](#file-types-the-assistant-can-create)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

When the assistant generates a file, the response shows a file card. Clicking the card opens the file in a preview pane beside the conversation, when the file type can be previewed. The preview depends on the extension and MIME type of the file, not on a property. The UG page is **File preview**.

## Opening a File Preview

The file card shows the file name and its kind, for example `Markdown · MD`. Your own backend adds a generated file to the running response with the `addResponseFile` method, which takes the `name`, `size`, `mimeType` and `url` of the file. Click the card to open the preview pane; its close button removes the pane.

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button onclick="addReport()">Add report</button>
    <ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function addReport() {
        assistObj.addResponseFile({
            name: 'report.html',
            size: 2048,
            mimeType: 'text/html',
            url: '/files/report.html'
        });
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('The report is ready.');
        }, 1000);
    }
</script>
```

## Supported File Types

A type is matched by its MIME type and extension.

| Handling | File types | Behavior |
|----------|------------|----------|
| Preview: PDF | `.pdf`, `application/pdf` | Shown in the pane. |
| Preview: image | `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, any `image/*` type | Shown in the pane. |
| Preview: Markdown | `.md`, `.markdown`, `text/markdown` | Shown as rendered Markdown, with a **Code** tab for the source and a **Preview** tab that returns to the rendered view. |
| Preview: HTML | `.html`, `.htm`, `text/html` | Shown as a rendered page, with a **Code** tab and a **Preview** tab. |
| Preview: text | `.txt`, `.csv`, `.json`, `.log`, `.xml`, any `text/*`, JSON or XML type | Shown as text. |
| New browser tab | `.docx`, `.xlsx`, `.pptx`, `.zip`, `.bin` | Opened in a new tab instead of the pane. |
| Download only | Any other type | The pane says the file type cannot be previewed; use the download action. |

If a file's link has expired or cannot be loaded, the preview shows a message and the file can still be downloaded.

## File Types the Assistant Can Create

The built-in `create_file` tool creates files in these formats: `md`, `txt`, `csv`, `json`, `xml`, `html` and `svg`. The tool writes text content only, up to 512 KB. PDF, DOCX, XLSX and image files are not generated. Each created file is added to the response as a file card with the MIME type of its format, and is previewed as described in [Supported File Types](#supported-file-types).

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `addResponseFile(file)` | Method | `void` | - | Adds a file card to the running response. `file` has `name`, `size`, `mimeType` and `url`. |

The preview type is decided from the file, so there is no property to set it.

## Default Behavior

- A file card opens the preview pane for previewable types, and a new tab or a download for the others.

## Edge Cases and Restrictions

- The `create_file` tool writes text only, up to 512 KB.
- Expired links show a message in the pane; the file must be added again with a fresh `url`.
- A type not in the table is download only.

## Best Practices

- Serve the `url` of a file from your own backend with the correct `mimeType`, so the right preview is used.
- Keep generated files small; large text files should be paged or linked.

## Limitations

- The UG lists the preview types above; the set of file types is not a property of the control.
- The `addResponseFile` argument shape is the one in the UG; the source's `FilePart` type carries these fields.
