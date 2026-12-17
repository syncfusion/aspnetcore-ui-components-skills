# Getting Started with ASP.NET Core Modern Rich Text Editor

How to install `Syncfusion.AspNetCore.RichTextEditorUI` in an ASP.NET Core app, render the `<ejs-richtexteditorui>` tag helper,
size and style it, and call its client API.
Applies to version `36.1.1` and later (the first version with the `extensions` property).

## Table of Contents

- [Prerequisites](#prerequisites)
- [Create an ASP.NET Core app](#create-an-aspnet-core-app)
- [Install the packages](#install-the-packages)
- [Add the tag helpers](#add-the-tag-helpers)
- [Add the theme and script](#add-the-theme-and-script)
- [Register the script manager](#register-the-script-manager)
- [First editor](#first-editor)
- [Run the app](#run-the-app)
- [Mental model: extensions + toolbar items](#mental-model-extensions--toolbar-items)
- [Full-featured starter](#full-featured-starter)
- [Client API access](#client-api-access)
- [Basic setup properties](#basic-setup-properties)
- [Appearance](#appearance)
- [Common use cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- Visual Studio with the ASP.NET and web development workload, or Visual Studio Code with the .NET SDK.
- An ASP.NET Core Web App (Razor Pages or controller views).

## Create an ASP.NET Core app

Create an **ASP.NET Core Web App** in Visual Studio with the Microsoft template or the Syncfusion ASP.NET Core Extension.
In Visual Studio Code, run:

```bash
dotnet new webapp -o RazorPagesMovie
code -r RazorPagesMovie
```

## Install the packages

Install `Syncfusion.AspNetCore.RichTextEditorUI` and `Syncfusion.AspNetCore.Themes`. In Visual Studio open
*Tools → NuGet Package Manager → Manage NuGet Packages for Solution*, search for both packages and install them. Or use the
Package Manager Console:

```cmd
Install-Package Syncfusion.AspNetCore.RichTextEditorUI -Version {version}
Install-Package Syncfusion.AspNetCore.Themes -Version {version}
```

In Visual Studio Code, run in the terminal:

```bash
dotnet add package Syncfusion.AspNetCore.RichTextEditorUI --version {version}
dotnet add package Syncfusion.AspNetCore.Themes --version {version}
```

Replace `{version}` with the Syncfusion version you use (`36.1.1` or later).

## Add the tag helpers

Open **~/Pages/_ViewImports.cshtml** (**~/Views/_ViewImports.cshtml** in a controller-and-views app) and import the tag helpers:

```cshtml
@addTagHelper *, Syncfusion.AspNetCore.Base
@addTagHelper *, Syncfusion.AspNetCore.RichTextEditorUI
```

## Add the theme and script

Add the theme stylesheet and the script to the `<head>` of **~/Pages/Shared/_Layout.cshtml**:

```cshtml
<head>
    ...
    <!-- Syncfusion ASP.NET Core controls styles -->
    <link rel="stylesheet" href="_content/Syncfusion.AspNetCore.Themes/styles/fluent2.css" />
    <!-- Needed for optional extensions such as VersionHistory (loads before the editor script) -->
    <script src="_content/Syncfusion.AspNetCore.Base/scripts/ej2.min.js"></script>
    <!-- Syncfusion ASP.NET Core Modern Rich Text Editor script -->
    <script src="_content/Syncfusion.AspNetCore.RichTextEditorUI/scripts/sf-richtexteditor-ui.min.js"></script>
</head>
```

The theme stylesheet already includes the styles of every control the editor uses (toolbar, dialogs, dropdowns, ...).

## Register the script manager

Add the script manager at the end of the `<body>` in **_Layout.cshtml**:

```cshtml
<body>
    ...
    <!-- ASP.NET Core Script Manager -->
    <ejs-scripts></ejs-scripts>
</body>
```

## First editor

**View (Index.cshtml)**

```cshtml
@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|",
        "Formats", "FontName", "FontSize", "LineHeight", "|",
        "Bold", "Italic", "Underline", "Strikethrough", "Subscript", "Superscript", "InlineCode", "|",
        "FontColor", "BackgroundColor", "ClearFormat", "FormatPainter", "|",
        "Alignment", "NumberFormatList", "BulletFormatList", "Checklist", "Indent", "Outdent", "|",
        "Link", "Image", "Video", "Audio", "Table", "CodeBlock", "Quote", "Callout", "HorizontalLine", "EmojiPicker", "|",
        "FindReplace", "SourceCode", "Print", "FullScreen"
    };
    ViewBag.imageSettingsAllowedTypes = new string[] { ".png", ".jpg", ".jpeg", ".webp" };
    ViewBag.value = "<h2>Welcome</h2><p>Start writing here.</p>";
}

<ejs-richtexteditorui id="editor"></ejs-richtexteditorui>
```

The editor needs a valid `id` (here `"editor"`); without it the control does not render.

With no options the editor loads `EditorExtension.Basic` (bold, italic, underline, strikethrough, headings/paragraph formats, quote,
link, numbered/bulleted lists, inline code, horizontal rule) and shows the default toolbar:

```text
Undo, Redo, |, Bold, Italic, Underline, Strikethrough, |, Formats, Quote, |,
NumberFormatList, BulletFormatList, |, Link, |, HorizontalLine, InlineCode
```

## Run the app

Press <kbd>Ctrl</kbd>+<kbd>F5</kbd> (Windows) or <kbd>⌘</kbd>+<kbd>F5</kbd> (macOS), or run `dotnet run` in the terminal. The editor appears in the browser.

## Mental model: extensions + toolbar items

Every feature (table, image, font color, emoji, find and replace, ...) is an **extension**. To use a feature you do two things:

1. Load its extension with the `extensions` attribute: a preset such as `EditorExtension.Standard`, or individual values such as `EditorExtension.Table`.
2. Add its item to the `items` of `<e-richtexteditorui-toolbarsettings>` (and/or the quick toolbar or slash menu). A preset does **not** change the toolbar.

If a toolbar item's extension is not loaded, the item is dropped and the browser console warns:
`RichTextEditorUI: toolbar item "Table" was ignored because the "table" extension is not loaded.`
`extensions` is read once when the editor renders; changing it later has no effect. See `extensions.md` for the full map.

Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view when you use enums such as `EditorExtension`.

## Full-featured starter

A typical "everything" editor: `EditorExtension.Standard`, a rich toolbar, HTML value, image settings, sizing. Item arrays and objects are declared in the view in a `@{ }` block and passed with `ViewBag`.

The samples are complete views: add the code to **~/Views/Home/Index.cshtml** (or **~/Pages/Index.cshtml** in a Razor Pages app), with the `ViewBag` values declared in the `@{ }` block at the top. No controller or page model change is needed. A controller class is used only where a sample receives data from the editor, such as an upload endpoint, or builds a view model.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<ejs-richtexteditorui id="editor" extensions="@(new EditorExtension[] { EditorExtension.Standard })" valueFormat="Html" value="@ViewBag.value" placeholder="Type something..." height="500" saveInterval="1000" change="onChange">
    <e-richtexteditorui-toolbarsettings type="Auto" enableFloating="true" items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
    <e-richtexteditorui-imagesettings allowedTypes="@ViewBag.imageSettingsAllowedTypes" maxFileSize="2000000" saveFormat="Base64"></e-richtexteditorui-imagesettings>
</ejs-richtexteditorui>

<script>
    function onChange(args) {
        // args.value is in the valueFormat format (an HTML string here).
        console.log(args.action, args.value);
    }
</script>
```

`EditorExtension.Standard` also loads: slash command (`/` menu), markdown, paste cleanup, counter (word/character footer), resize,
mention, AI Assist, import/export, print. Comments, Track Changes, Version History and Collaboration are **not** in any preset.

For a lighter bundle, list only what you need:

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|", "Formats", "|", "Link", "Image", "Table" };
}

<ejs-richtexteditorui id="editor" extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Table, EditorExtension.Image })">
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
</ejs-richtexteditorui>
```

## Client API access

Get the component instance from the host element, then call its methods:

```cshtml
<ejs-richtexteditorui id="editor" created="onCreated"></ejs-richtexteditorui>

<button id="bold">Bold</button>
<button id="signature">Signature</button>
<button id="logHtml">Log HTML</button>

<script>
    var editor;

    function onCreated() {
        editor = document.getElementById('editor').ej2_instances[0];
    }

    document.getElementById('bold').addEventListener('click', function () {
        editor.commands().bold().apply();
    });
    document.getElementById('signature').addEventListener('click', function () {
        editor.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
    });
    document.getElementById('logHtml').addEventListener('click', function () {
        console.log(editor.getHtml());
    });
</script>
```

- `commands()` returns a builder; every chain ends with `.apply()`, which returns a `Promise<CommandExecutedEventArgs>`.
- Value getters: `getHtml()`, `getText()`, `getMarkdown()` (needs `EditorExtension.Markdown`), `getDocument()`.
- Focus: `focusIn()`, `focusOut()`. UI actions: `editor.ui.print()`, `editor.ui.fullScreen.enter()`,
  `editor.ui.sourceCode.show()`, `editor.ui.counter.getWordCount()` (each getter is `undefined` when its extension is not loaded).

## Basic setup properties

Tag helper attributes use the camelCase form of the property names (`width`, `readOnly`, `enableRtl`, ...). Client-side instance properties use the same names.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string \| number` | `'100%'` | Editor width; number = pixels, or any CSS unit |
| `height` | `string \| number` | `'auto'` | Editor height; `'auto'` grows with content |
| `enabled` | `bool` | `true` | `false` disables input and all toolbar items |
| `readOnly` | `bool` | `false` | Content can be read/selected but not changed; content-changing toolbar items are disabled |
| `placeholder` | `string` | `''` | Hint text shown while the editor is empty (always-on core feature) |
| `cssClass` | `string` | `''` | Space-separated classes added to the root element |
| `htmlAttributes` | `Dictionary<string, object>` | `{}` | Attributes set on the root element (`title`, `aria-label`, `name`, ...) |
| `enableRtl` | `bool` | `false` | Right-to-left layout, toolbar and content |
| `locale` | `string` | `'en-US'` | Culture for UI strings (translations: see the globalization section of `editor-configuration.md`) |
| `value` | `string \| object` | `null` | Content in the format named by `valueFormat` |
| `valueFormat` | `ValueFormat` (`Html`, `Json`, `Markdown`) | `Json` | Format of `value` and `change` args; `Markdown` needs `EditorExtension.Markdown` |
| `saveInterval` | `int` | `10000` | ms after the last edit before `change` fires (blur flushes immediately) |
| `undoRedoSteps` | `int` | `30` | Undo history depth (always-on core) |
| `undoRedoTimer` | `int` | `300` | ms window that groups adjacent edits into one undo step |
| `enablePersistence` | `bool` | `false` | Persist editor state in local storage across reloads |
| `enableFormSupport` | `bool` | `false` | Renders a hidden `<textarea>` that carries the value in HTML form submit; enables `reset()` |
| `extensions` | `EditorExtension[]` | `[]` (loads `EditorExtension.Basic`) | Features to load; read once at render |

### Size

```cshtml
@{
    ViewBag.height = 400;
}

<ejs-richtexteditorui id="editor" width="800px" height="@ViewBag.height"></ejs-richtexteditorui>
```

### Disabled and read-only

```cshtml
<ejs-richtexteditorui id="readOnlyEditor" readOnly="true" valueFormat="Html" value="<p>This content cannot be edited.</p>"></ejs-richtexteditorui>

<ejs-richtexteditorui id="disabledEditor" enabled="false" placeholder="Disabled editor"></ejs-richtexteditorui>
```

Switch the state at runtime with `document.getElementById('readOnlyEditor').ej2_instances[0].readOnly = false;`.

In read-only mode tools that do not change content still work: source code view opens read-only, find and replace can
search but not replace.

### CSS classes and HTML attributes

```cshtml
@{
    ViewBag.htmlAttributes = new Dictionary<string, object> { { "title", "Article editor" }, { "name", "article" } };
}

<style>
    .e-custom-editor { border: 2px solid #4f46e5; }
</style>

<ejs-richtexteditorui id="editor" cssClass="e-custom-editor e-compact" htmlAttributes="@ViewBag.htmlAttributes"></ejs-richtexteditorui>
```

### Placeholder and RTL

```cshtml
<ejs-richtexteditorui id="editor" placeholder="Start typing your release notes..."></ejs-richtexteditorui>

<ejs-richtexteditorui id="rtlEditor" enableRtl="true" locale="ar"></ejs-richtexteditorui>
```

## Appearance

### Built-in themes

The editor ships with the Syncfusion themes (Tailwind 3, Fluent 2, Material 3, Bootstrap 5.3, ...). Reference the theme stylesheet from `Syncfusion.AspNetCore.Themes` in the `<head>` of **_Layout.cshtml**, followed by the editor script:

```cshtml
<link rel="stylesheet" href="_content/Syncfusion.AspNetCore.Themes/styles/tailwind3.css" />
<script src="_content/Syncfusion.AspNetCore.RichTextEditorUI/scripts/sf-richtexteditor-ui.min.js"></script>
```

Some popups (for example the emoji picker) are placed on the page body. Reference the theme in the layout page so they are styled too.

### Theme Studio

Use Syncfusion Theme Studio to change theme colors and download a custom theme that includes the Modern Rich Text Editor.

### Custom CSS

Scope your overrides with `cssClass`:

```cshtml
<style>
    .e-article-editor { border-radius: 8px; }
</style>

<ejs-richtexteditorui id="editor" cssClass="e-article-editor"></ejs-richtexteditorui>
```

### Tailwind CSS Preflight

Tailwind's Preflight resets list markers, heading sizes and other element styles the editor content relies on. If lists or
headings render unstyled inside the editor, exclude the editor content from Preflight or restore those styles inside the
editor (for example under your `cssClass`).

## Common use cases

| Need | How |
| --- | --- |
| Comment box, no toolbar | `<e-richtexteditorui-toolbarsettings enable="false">` with default `EditorExtension.Basic` |
| Fixed-height scrolling editor | `height="400"` (number = px) |
| Store HTML in a database | `valueFormat="Html"`, read `args.value` in `change`, or `editor.getHtml()` on save |
| Store/round-trip Markdown | `extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Markdown })"` + `valueFormat="Markdown"` |
| Faster `change` notifications | Lower `saveInterval` (e.g. `1000`) |
| Submit inside an HTML `<form>` | `enableFormSupport="true"`; the hidden textarea takes its `name` from `htmlAttributes` `name` |
| Show word/char count | Load `EditorExtension.Counter` (or `Standard`); configure `<e-richtexteditorui-countersettings>` |
| Arabic/Hebrew UI | `enableRtl="true" locale="ar"` (with translations loaded) |

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Editor renders without styles | The theme stylesheet is not referenced in `_Layout.cshtml` | Add the theme `<link>` to the `<head>` |
| The `<ejs-richtexteditorui>` tag is rendered as plain markup | The tag helpers are not registered | Add `@addTagHelper *, Syncfusion.AspNetCore.RichTextEditorUI` and `@addTagHelper *, Syncfusion.AspNetCore.Base` to **_ViewImports.cshtml** |
| Editor does not render | The script reference or the `<ejs-scripts>` script manager is missing, or the `id` attribute is not set | Add the script to the `<head>`, `<ejs-scripts>` at the end of the `<body>` and an `id` to the tag |
| `EditorExtension` or `ValueFormat` is not recognized | The enum namespace is not imported | Add `@using Syncfusion.EJ2.RichTextEditorUI` to the view |
| A toolbar item is missing; console says "toolbar item ... was ignored" | Its extension is not loaded | Add the extension (or `EditorExtension.Standard`) to `extensions` |
| HTML `value` shows as raw text / nothing | `valueFormat` defaults to `Json` | Set `valueFormat="Html"` |
| Changing `extensions` at runtime has no effect | `extensions` is read once at render | Decide the list up front and re-render the editor |
| Popups (emoji picker) unstyled | Theme stylesheet is not global | Reference the theme in `_Layout.cshtml` |
| Lists/headings unstyled with Tailwind | Tailwind Preflight resets | Restore the styles inside the editor's `cssClass` |
