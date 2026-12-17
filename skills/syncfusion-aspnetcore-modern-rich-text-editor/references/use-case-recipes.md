# Use-Case Recipes for the ASP.NET Core Modern Rich Text Editor

Complete, copy-ready Razor view and script samples for the editor configurations people build most often. Each recipe lists the extensions it needs, the toolbar / slash items it uses, the view and controller code, a short "Why this config" list and "Variations". Combine recipes freely: every feature is an `EditorExtension` value plus its settings.

## Table of Contents
- [Ground rules for every recipe](#ground-rules-for-every-recipe)
- [1. Minimal comment / chat input](#1-minimal-comment--chat-input)
- [2. Blog / CMS article editor](#2-blog--cms-article-editor)
- [3. Email composer](#3-email-composer)
- [4. Notes / knowledge-base app (Markdown, auto-save)](#4-notes--knowledge-base-app-markdown-auto-save)
- [5. Full document editor](#5-full-document-editor)
- [6. Collaborative review editor (comments, track changes, version history)](#6-collaborative-review-editor-comments-track-changes-version-history)
- [7. Real-time collaborative editor with Yjs](#7-real-time-collaborative-editor-with-yjs)
- [8. AI writing assistant editor](#8-ai-writing-assistant-editor)
- [9. Read-only viewer / edit-preview toggle](#9-read-only-viewer--edit-preview-toggle)
- [10. Form field with validation and reset](#10-form-field-with-validation-and-reset)
- [11. Custom toolbar button, custom slash item, custom command](#11-custom-toolbar-button-custom-slash-item-custom-command)
- [12. Restricted / locked-down editor](#12-restricted--locked-down-editor)
- [13. Localized RTL editor (Arabic)](#13-localized-rtl-editor-arabic)
- [14. Editor inside a modal or tab](#14-editor-inside-a-modal-or-tab)
- [Quick decision table](#quick-decision-table)

## Ground rules for every recipe

- Packages: `Syncfusion.AspNetCore.RichTextEditorUI` and `Syncfusion.AspNetCore.Themes` (NuGet). Import the tag helpers in `_ViewImports.cshtml` with `@addTagHelper *, Syncfusion.AspNetCore.Base` and `@addTagHelper *, Syncfusion.AspNetCore.RichTextEditorUI`. Render with `<ejs-richtexteditorui id="editor"></ejs-richtexteditorui>`. Add `@using Syncfusion.EJ2.RichTextEditorUI` to any view that uses enums such as `EditorExtension`. The theme `<link>` and `sf-richtexteditor-ui.min.js` go in the `<head>` of `_Layout.cshtml`, and `<ejs-scripts></ejs-scripts>` goes before `</body>`. See the getting-started reference for the full setup.
- Features load through the `extensions` attribute: `extensions="@(new EditorExtension[] { ... })"`. Omitting `extensions` (or passing an empty array) loads `EditorExtension.Basic` only (bold, italic, underline, strikethrough, formats/headings, quote, link, lists, inline code, horizontal rule; undo/redo is always on). When you pass `extensions`, list **everything** you need, for example `new EditorExtension[] { EditorExtension.Basic, EditorExtension.Image }`.
- `EditorExtension.Standard` = basic + emoji, AI Assist, subscript, superscript, font color, background color, alignment, image, video, audio, table, clear format, lower/upper case, font family, font size, line height, code block, callout, checklist, collapsible, indent/outdent, markdown, slash command, import/export, paste cleanup, counter, resize, source code, full screen, print, find & replace, format painter, mention. The optional extensions `EditorExtension.Comments`, `EditorExtension.TrackChanges`, `EditorExtension.VersionHistory` and `EditorExtension.Collaboration` are added on top of a preset.
- A preset does **not** change the toolbar. The default toolbar is `Undo, Redo | Bold, Italic, Underline, Strikethrough | Formats, Quote | NumberFormatList, BulletFormatList | Link | HorizontalLine, InlineCode`. Add every other item to the toolbar `items` yourself. An item whose extension is not loaded is dropped with a console warning.
- Complex settings are child tags: `<e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>`, `<e-richtexteditorui-slashcommandsettings items="@ViewBag.slashCommandSettingsItems" itemSelect="fn"></e-richtexteditorui-slashcommandsettings>`. Declare item arrays and objects in the view in a `@{ }` block and pass them with `ViewBag`.
- `valueFormat` defaults to JSON. Set `valueFormat="Html"` or `valueFormat="Markdown"` (Markdown needs `EditorExtension.Markdown`) whenever you pass or read string content through `value` / `change`.
- `change` fires after `saveInterval` ms of inactivity (default `10000`) or on blur. To read the latest content at any moment use `getHtml()`, `getText()`, `getMarkdown()` or `getDocument()` on the instance; they include edits that have not raised `change` yet.
- Client API: `var editor = document.getElementById('editor').ej2_instances[0];` then `editor.commands().bold().apply()`, `editor.ui.print()`, and so on. `apply()` returns a `Promise`.
- Events are bound by JavaScript function **name**: `change="onChange"`, `beforeCommandExecute="onBeforeCommandExecute"`. Declare the function in a `<script>` block in the view. Events of a settings object sit on its child tag, for example `itemClicked="fn"` on `e-richtexteditorui-toolbarsettings`.
- Treat the editor as **uncontrolled**: pass an initial `value`, then read content through the instance or `change`. Writing `value` back on every change replaces the whole document (and the caret).
- Command hooks are `beforeCommandExecute` / `commandExecuted`.
- `extensions` is read when the editor is created. To switch feature sets, render a different editor (for example, a different view or partial).
- Properties that take JavaScript objects (providers, callbacks such as `canPerform`) are assigned in the `created` event: `editor.commentSettings.canPerform = ...; editor.dataBind();`.
- Controllers use `public IActionResult Index()` and pass data to the view with `ViewBag`.

---

## 1. Minimal comment / chat input

**Extensions:** `Bold`, `Italic`, `Link`, `Emoji`, `Mention`, `Counter`
**Toolbar:** hidden (`enable="false"` on the toolbar settings); text quick toolbar `['Bold', 'Italic', '|', 'Link', 'EmojiPicker']` appears on selection.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.quickToolbarSettingsText = new string[] { "Bold", "Italic", "|", "Link", "EmojiPicker" };
    ViewBag.mentionSettingsDataSource = new object[] {
        new { id = "u1", name = "Selma Rose" },
        new { id = "u2", name = "Maria Garcia" },
        new { id = "u3", name = "Robert Chen" }
    };
    ViewBag.mentionSettingsFields = new { text = "name", value = "id" };
    // 500-character hard limit, word counter hidden.
    ViewBag.counterSettingsCharacters = new { enable = true, limit = 500, autoTrim = true };
    ViewBag.counterSettingsWords = new { enable = false };
}

<div class="chat-input">
    <ejs-richtexteditorui id="editor" valueFormat="Html" placeholder="Write a message. Type @@ to mention someone." height="120" beforeKeyAction="onBeforeKeyAction"
        extensions="@(new EditorExtension[] {
            EditorExtension.Bold, EditorExtension.Italic, EditorExtension.Link,
            EditorExtension.Emoji, EditorExtension.Mention, EditorExtension.Counter
        })">
        <e-richtexteditorui-toolbarsettings enable="false"></e-richtexteditorui-toolbarsettings>
        <e-richtexteditorui-quicktoolbarsettings text="@ViewBag.quickToolbarSettingsText"></e-richtexteditorui-quicktoolbarsettings>
        <e-richtexteditorui-mentionsettings dataSource="@ViewBag.mentionSettingsDataSource" fields="@ViewBag.mentionSettingsFields"></e-richtexteditorui-mentionsettings>
        <e-richtexteditorui-countersettings characters="@ViewBag.counterSettingsCharacters" words="@ViewBag.counterSettingsWords"></e-richtexteditorui-countersettings>
    </ejs-richtexteditorui>
    <button type="button" onclick="sendMessage()">Send</button>
</div>

<script>
    function sendMessage() {
        var editor = document.getElementById('editor').ej2_instances[0];
        var text = editor.getText().trim();
        if (!text) { return; }
        fetch('/Chat/Send', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ html: editor.getHtml(), text: text })
        });
        editor.reset();          // restores the initial (empty) value
        editor.focusIn();
    }

    // Enter sends, Shift+Enter keeps the default (new line).
    function onBeforeKeyAction(args) {
        if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
            args.cancel = true;
            sendMessage();
        }
    }
</script>
```

**Why this config**
- Loading individual extensions (no preset) keeps headings, lists, quotes and inline code out of chat messages: their keyboard shortcuts and input rules are not even registered.
- `beforeKeyAction` fires for `'Enter' | 'Backspace' | 'Delete'` and is cancelable; `args.originalEvent` is the `KeyboardEvent`, so modifiers decide send vs. new line.
- `reset()` restores the value the editor was created with (empty here), so it doubles as "clear after send".
- The `characters` counter setting with `limit` + `autoTrim` enforces the length limit in the editor; validate again on the server.
- `getText()` gives plain text for empty-message checks and notifications; `getHtml()` gives the message body.
- In a Razor attribute value, write a literal `@` as `@@`.

**Variations**
- Ctrl/Cmd+Enter to send instead: `if (args.key === 'Enter' && (args.originalEvent.ctrlKey || args.originalEvent.metaKey))`.
- Visible mini toolbar at the bottom: `<e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems" position="Bottom"></e-richtexteditorui-toolbarsettings>` with `ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "Link", "EmojiPicker" };`.
- Read mention IDs for notifications with the `mentionInserted` event on `e-richtexteditorui-mentionsettings`; use `mentionChar` to change the trigger.
- When a mention or emoji popup is open, verify in your app that Enter selects the popup item before your send logic runs.

---

## 2. Blog / CMS article editor

**Extensions:** `EditorExtension.Standard` (images, tables, code blocks, callouts, slash commands, paste cleanup are all in it).
**Toolbar:** `Formats, Bold, Italic, Underline, InlineCode, Link, NumberFormatList, BulletFormatList, Quote, CodeBlock, Callout, Image, Table, HorizontalLine`.
**Slash items:** `Paragraph, Heading 1-3, BulletList, NumberedList, Blockquote, Table, Image, Info, Warning, Note`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.articleId = "42";
    ViewBag.initialHtml = "<p>Draft article</p>";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "|", "Bold", "Italic", "Underline", "InlineCode", "|",
        "Link", "|", "NumberFormatList", "BulletFormatList", "|",
        "Quote", "CodeBlock", "Callout", "|", "Image", "Table", "HorizontalLine"
    };
    ViewBag.imageSettingsAllowedTypes = new string[] { ".png", ".jpg", ".jpeg", ".webp" };
    ViewBag.codeBlockSettingsLanguages = new object[] {
        new { language = "plaintext", label = "Plain text" },
        new { language = "typescript", label = "TypeScript" },
        new { language = "bash", label = "Bash" },
        new { language = "json", label = "JSON" }
    };
    ViewBag.slashCommandSettingsItems = new string[] {
        "Paragraph", "Heading 1", "Heading 2", "Heading 3", "BulletList", "NumberedList",
        "Blockquote", "Table", "Image", "Info", "Warning", "Note"
    };
}

<ejs-richtexteditorui id="editor" valueFormat="Html" value="@ViewBag.initialHtml" height="600"
    placeholder="Start writing, or type / for blocks" saveInterval="1500"
    extensions="@(new EditorExtension[] { EditorExtension.Standard })"
    fileUploading="onFileUploading" fileUploadFailed="onFileUploadFailed" change="onChange">
    <e-richtexteditorui-toolbarsettings type="Expanded" items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
    <!-- uploadUrl: POST target. removeUrl: called when an uploaded image is removed or replaced. imageUrl: base URL used to build src from the returned file name. -->
    <e-richtexteditorui-imagesettings uploadUrl="/Images/Upload" removeUrl="/Images/Remove" imageUrl="/uploads/" allowedTypes="@ViewBag.imageSettingsAllowedTypes" maxFileSize="5000000" display="Break"></e-richtexteditorui-imagesettings>
    <e-richtexteditorui-codeblocksettings defaultLanguage="typescript" languages="@ViewBag.codeBlockSettingsLanguages"></e-richtexteditorui-codeblocksettings>
    <e-richtexteditorui-slashcommandsettings items="@ViewBag.slashCommandSettingsItems"></e-richtexteditorui-slashcommandsettings>
</ejs-richtexteditorui>

<button type="button" id="saveButton" onclick="saveArticle()">Saved</button>

<script>
    var dirty = false;

    function getToken() { return sessionStorage.getItem('token') || ''; }

    function onFileUploading(args) {
        args.currentRequest.setRequestHeader('Authorization', 'Bearer ' + getToken());
    }

    function onFileUploadFailed(args) {
        console.error(args.source + ' upload failed');
    }

    function onChange() {
        dirty = true;
        document.getElementById('saveButton').textContent = 'Save';
    }

    function saveArticle() {
        var editor = document.getElementById('editor').ej2_instances[0];
        var html = editor.getHtml();
        fetch('/Articles/Save/@ViewBag.articleId', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json', Authorization: 'Bearer ' + getToken() },
            body: JSON.stringify({ html: html })
        }).then(function () {
            dirty = false;
            document.getElementById('saveButton').textContent = 'Saved';
        });
    }
</script>
```

**Why this config**
- `EditorExtension.Standard` already loads image, table, code block, callout, slash command and paste cleanup; only the toolbar and slash lists decide what users see.
- `valueFormat="Html"` is required because `value` is an HTML string (the default is JSON).
- With `uploadUrl` set, images are POSTed to the server; `imageUrl` + the returned file name becomes the image `src`. Without `uploadUrl`, images are kept as Blob URLs (lost on reload); set `uploadUrl` for a CMS.
- `fileUploading` exposes `args.currentRequest` (the `XMLHttpRequest`) for auth headers; `beforeFileUpload` can cancel.
- Save reads `getHtml()` directly, so unsaved edits inside the `saveInterval` window are included. Sanitize HTML on the server before publishing.

**Variations**
- Store the structured document instead: leave `valueFormat` at its JSON default and save `editor.getDocument()`.
- Prevent losing work: call `editor.getHtml()` in a `beforeunload` handler when `dirty` is `true`.
- Restrict callout variants in the toolbar: use `'CalloutInfo'`, `'CalloutWarning'`, `'CalloutNote'` as separate items.
- Insert a block programmatically: `editor.commands().callout().callout('warning').apply()`.

---

## 3. Email composer

**Extensions:** `Basic`, `FontFamily`, `FontSize`, `FontColor`, `BackgroundColor`, `Alignment`, `Image`, `PasteCleanup`
**Toolbar:** `FontName, FontSize, FontColor, BackgroundColor | Bold, Italic, Underline | Alignment | NumberFormatList, BulletFormatList | Link, Image | custom "insertSignature"`

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.initialHtml = "<p></p><p>Best regards,<br>Alex Morgan<br>Customer Success</p>";
    ViewBag.toolbarSettingsItems = new object[] {
        "FontName", "FontSize", "FontColor", "BackgroundColor", "|",
        "Bold", "Italic", "Underline", "|", "Alignment", "|",
        "NumberFormatList", "BulletFormatList", "|", "Link", "Image", "|",
        new { actionId = "insertSignature", tooltipText = "Insert signature", text = "Signature" }
    };
    // Email-safe font list.
    ViewBag.fontFamilyItems = new object[] {
        new { text = "Default", value = "Default" },
        new { text = "Arial", value = "Arial" },
        new { text = "Georgia", value = "Georgia" },
        new { text = "Tahoma", value = "Tahoma" },
        new { text = "Verdana", value = "Verdana" }
    };
    ViewBag.imageSettingsAllowedTypes = new string[] { ".png", ".jpg", ".jpeg", ".gif" };
    // Keep formatting from Word/Outlook but drop scripts and embeds.
    ViewBag.pasteCleanupSettingsDeniedTags = new string[] { "script", "iframe", "object", "embed" };
}

<div class="composer">
    <input id="to" placeholder="To" />
    <input id="subject" placeholder="Subject" />
    <ejs-richtexteditorui id="editor" valueFormat="Html" value="@ViewBag.initialHtml" height="400"
        extensions="@(new EditorExtension[] {
            EditorExtension.Basic, EditorExtension.FontFamily, EditorExtension.FontSize,
            EditorExtension.FontColor, EditorExtension.BackgroundColor, EditorExtension.Alignment,
            EditorExtension.Image, EditorExtension.PasteCleanup
        })">
        <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems" itemClicked="onToolbarSettingsItemClicked"></e-richtexteditorui-toolbarsettings>
        <e-richtexteditorui-fontfamily items="@ViewBag.fontFamilyItems"></e-richtexteditorui-fontfamily>
        <!-- saveFormat="Base64" embeds images as data URIs (no upload server). -->
        <e-richtexteditorui-imagesettings saveFormat="Base64" allowedTypes="@ViewBag.imageSettingsAllowedTypes" maxFileSize="1048576"></e-richtexteditorui-imagesettings>
        <e-richtexteditorui-pastecleanupsettings keepFormat="true" deniedTags="@ViewBag.pasteCleanupSettingsDeniedTags"></e-richtexteditorui-pastecleanupsettings>
    </ejs-richtexteditorui>
    <button type="button" onclick="sendMail()">Send</button>
</div>

<script>
    var signatureHtml = '<p>Best regards,<br>Alex Morgan<br>Customer Success</p>';

    function onToolbarSettingsItemClicked(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (args.item && args.item.id === 'insertSignature') {
            editor.commands().insertContent().content(signatureHtml).apply();
        }
    }

    function sendMail() {
        var editor = document.getElementById('editor').ej2_instances[0];
        if (!editor.getText().trim()) { return; }
        fetch('/Mail/Send', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                to: document.getElementById('to').value,
                subject: document.getElementById('subject').value,
                html: editor.getHtml(),
                text: editor.getText()
            })
        });
    }
</script>
```

**Why this config**
- `insertContent().content(html).apply()` inserts HTML at the cursor; it is the API for signatures, templates and snippets.
- Custom toolbar items are objects with `actionId`; the editor uses `actionId` as the item `id` when you don't set one, so the toolbar `itemClicked` event matches on `args.item.id`.
- `saveFormat="Base64"` on the image settings embeds images without a server (the default, Blob, produces object URLs that are useless in an email).
- Send both `getHtml()` and `getText()` so the mail service can build a multipart (HTML + plain text) message.

**Variations**
- Inline CSS for email clients on the server, with your mail library, before sending.
- Templates dropdown: add several custom items (`actionId = "tplWelcome"`, `"tplFollowUp"`) and switch on `args.item.id`.
- Limit colors: the `e-richtexteditorui-fontcolor` and `e-richtexteditorui-backgroundcolor` child tags configure the color picker (see the font-and-color reference).
- Reply mode: set `value` to `"<p></p><blockquote>" + originalHtml + "</blockquote>"`.

---

## 4. Notes / knowledge-base app (Markdown, auto-save)

**Extensions:** `Basic`, `Checklist`, `Collapsible`, `Markdown`, `SlashCommand`, `Emoji`
**Toolbar:** `Formats, Bold, Italic, InlineCode, Link, BulletFormatList, NumberFormatList, Checklist, Collapsible, Quote, HorizontalLine`
**Slash items:** `Paragraph, Heading 1-3, BulletList, NumberedList, Checklist, Blockquote, Collapsible Paragraph, Collapsible Heading 2, Emoji`

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.noteId = Context.Request.Query["id"].FirstOrDefault() ?? "welcome";
    ViewBag.initialMarkdown = "# Untitled\n\n";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "InlineCode", "Link", "|",
        "BulletFormatList", "NumberFormatList", "Checklist", "|", "Collapsible", "Quote", "HorizontalLine"
    };
    ViewBag.slashCommandSettingsItems = new string[] {
        "Paragraph", "Heading 1", "Heading 2", "Heading 3", "BulletList", "NumberedList", "Checklist",
        "Blockquote", "Collapsible Paragraph", "Collapsible Heading 2", "Emoji"
    };
}

<ejs-richtexteditorui id="editor" valueFormat="Markdown" value="@ViewBag.initialMarkdown" saveInterval="1000"
    height="calc(100vh - 80px)" placeholder="Type / for commands" change="onChange" created="onCreated"
    extensions="@(new EditorExtension[] {
        EditorExtension.Basic, EditorExtension.Checklist, EditorExtension.Collapsible,
        EditorExtension.Markdown, EditorExtension.SlashCommand, EditorExtension.Emoji
    })">
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
    <e-richtexteditorui-slashcommandsettings items="@ViewBag.slashCommandSettingsItems"></e-richtexteditorui-slashcommandsettings>
    <e-richtexteditorui-listsettings checklistType="Circle"></e-richtexteditorui-listsettings>
</ejs-richtexteditorui>

<small id="status">Not saved yet</small>

<script>
    var storageKey = 'note:@ViewBag.noteId';

    function onChange(args) {
        localStorage.setItem(storageKey, args.value);   // markdown string
        document.getElementById('status').textContent = 'Saved ' + new Date().toLocaleTimeString();
    }

    function onCreated() {
        var saved = localStorage.getItem(storageKey);
        if (saved) {
            var editor = document.getElementById('editor').ej2_instances[0];
            editor.value = saved;
            editor.dataBind();
        }
    }

    // Flush edits still inside the saveInterval window when the page closes.
    window.addEventListener('beforeunload', function () {
        var editor = document.getElementById('editor').ej2_instances[0];
        localStorage.setItem(storageKey, editor.getMarkdown());
    });
</script>
```

**Why this config**
- `valueFormat="Markdown"` requires `EditorExtension.Markdown`; `change` then delivers `args.value` as a Markdown string and `getMarkdown()` returns the same.
- `saveInterval="1000"` makes `change` fire one second after typing stops (default is 10 s); blur flushes immediately; `beforeunload` covers the rest.
- Slash items only appear when their extension is loaded: `Checklist` needs `EditorExtension.Checklist`, `Collapsible ...` needs `EditorExtension.Collapsible`, `Emoji` needs `EditorExtension.Emoji`.
- Each note URL renders its own editor, so each note gets its own initial value and undo history.

**Variations**
- Markdown has no standard syntax for collapsible blocks; confirm in your app that collapsible sections round-trip through `getMarkdown()` before relying on it. To keep every node, store `getDocument()` JSON instead (leave `valueFormat` at its JSON default).
- Server sync: debounce a `fetch` in `onChange` to save to your server, with or without localStorage.
- Built-in persistence: `enablePersistence="true"` with a stable editor `id` keeps the value across reloads.
- Add tables / code blocks: append `EditorExtension.Table`, `EditorExtension.CodeBlock` and their `Table` / `CodeBlock` items.

---

## 5. Full document editor

**Extensions:** `EditorExtension.Standard` (covers everything below, including print, find & replace, source code, full screen, counter, import/export).
**Toolbar:** MultiRow with every major group, plus `ImportWord`, `ExportWord`, `ExportPDF`, `Print`, `FindReplace`, `SourceCode`, `FullScreen`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "FontName", "FontSize", "LineHeight", "|",
        "Bold", "Italic", "Underline", "Strikethrough", "Subscript", "Superscript", "InlineCode", "|",
        "FontColor", "BackgroundColor", "FormatPainter", "ClearFormat", "|",
        "Alignment", "Indent", "Outdent", "|", "NumberFormatList", "BulletFormatList", "Checklist", "|",
        "Link", "Image", "Video", "Audio", "Table", "|", "CodeBlock", "Quote", "Callout", "HorizontalLine", "|",
        "ImportWord", "ExportWord", "ExportPDF", "Print", "|", "FindReplace", "SourceCode", "FullScreen"
    };
}

<div class="app-actions">
    <button onclick="exportPdf()">Download PDF</button>
    <button onclick="printDocument()">Print</button>
    <button onclick="toggleFullScreen()">Full screen</button>
    <button onclick="toggleSource()">HTML source</button>
    <button onclick="showCounts()">Count</button> <span id="counts"></span>
</div>

<ejs-richtexteditorui id="editor" valueFormat="Html" value="<h1>Quarterly report</h1><p>Start typing...</p>" height="720"
    fullScreenMode="Document" documentExporting="onDocumentExporting"
    extensions="@(new EditorExtension[] { EditorExtension.Standard })">
    <e-richtexteditorui-toolbarsettings type="MultiRow" items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
    <e-richtexteditorui-importexportsettings importWord="@(new { serviceUrl = "https://example.com/api/document/import" })"
        exportWord="@(new { serviceUrl = "https://example.com/api/document/exportword", fileName = "Report.docx" })"
        exportPDF="@(new { serviceUrl = "https://example.com/api/document/exportpdf", fileName = "Report.pdf" })"></e-richtexteditorui-importexportsettings>
    <e-richtexteditorui-imagesettings uploadUrl="/Images/Upload" imageUrl="/uploads/"></e-richtexteditorui-imagesettings>
</ejs-richtexteditorui>

<script>
    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    // Word / PDF export request: add an auth header.
    function onDocumentExporting(args) {
        args.currentRequest = [{ Authorization: 'Bearer ' + (sessionStorage.getItem('token') || '') }];
    }

    function exportPdf() { getEditor().ui.importExport.exportPdf(); }
    function printDocument() { getEditor().ui.print(); }
    function toggleFullScreen() { getEditor().ui.fullScreen.toggle(); }
    function toggleSource() { getEditor().ui.sourceCode.toggle(); }

    function showCounts() {
        var counter = getEditor().ui.counter;
        document.getElementById('counts').textContent =
            counter.getWordCount() + ' words, ' + counter.getCharacterCount() + ' characters';
    }
</script>
```

**Why this config**
- `type="MultiRow"` wraps a long toolbar onto several rows so every item stays visible (`Auto` is the default; `Expanded` and `Scrollable` are the others).
- Word import and Word/PDF export need conversion services (`serviceUrl` inside each `importexportsettings` object); HTML/Markdown import/export (`ImportHTML`, `ExportHTML`, `ImportMarkdown`, `ExportMarkdown`) run in the browser. Use `Import` / `Export` for a single dropdown each.
- `editor.ui.*` members (`importExport`, `fullScreen`, `sourceCode`, `counter`) are available when their extension is loaded. `ui.print()` needs `EditorExtension.Print`.
- `EditorExtension.Counter` (in the standard preset) shows word/character counts in the footer automatically.
- `fullScreenMode`: `FullView` or `Document`.

**Variations**
- Cancel or log Word import: `wordImporting="fn"` (set `args.cancel = true`); add form fields to exports with `args.customFormData`.
- Paged look: combine with `cssClass="..."` and your own CSS for the content area.
- Smaller bundle: replace `EditorExtension.Standard` with the exact list (`Basic, Table, Image, ImportExport, Print, FindReplace, SourceCode, FullScreen, Counter, ...`).
- Open find & replace from the `FindReplace` toolbar item; its shortcut is configurable through `keyBindings`.

---

## 6. Collaborative review editor (comments, track changes, version history)

**Extensions:** `Standard`, `Comments`, `TrackChanges`, `VersionHistory` (the three review extensions are opt-in).
**Toolbar:** `AddComment`, `ViewComments`, `TrackChanges`, `VersionHistory`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.documentId = Context.Request.Query["documentId"].FirstOrDefault() ?? "article-42";
    ViewBag.userId = "u1";
    ViewBag.role = "author";                      // or "reviewer"
    ViewBag.initialHtml = "<p>Draft text to review.</p>";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "Underline", "|", "BulletFormatList",
        "NumberFormatList", "Link", "Table", "|", "AddComment", "ViewComments", "TrackChanges", "VersionHistory"
    };
    // One identity, passed to every review feature.
    ViewBag.commentSettingsUser = new { id = "u1", name = "Alex Morgan" };
    ViewBag.trackChangesSettingsUser = new { id = "u1", name = "Alex Morgan", color = "#2563EB" };
    ViewBag.versionHistorySettingsAutoSnapshot = new { enable = true, debounceMs = 5000 };
    ViewBag.versionHistorySettingsRetention = new { enable = true, maxCount = 100 };
    // Author names / colors can also come from the mention data source.
    ViewBag.mentionSettingsDataSource = new object[] {
        new { id = "u1", name = "Alex Morgan", color = "#2563EB" },
        new { id = "u2", name = "Maria Garcia", color = "#16A34A" }
    };
    ViewBag.mentionSettingsFields = new { text = "name", value = "id", color = "color" };
}

<div class="review-actions">
    <button onclick="acceptAll()">Accept all</button>
    <button onclick="rejectAll()">Discard all</button>
    <button onclick="saveVersion()">Save version</button>
</div>

<ejs-richtexteditorui id="editor" valueFormat="Html" value="@ViewBag.initialHtml" height="700" created="onCreated"
    extensions="@(new EditorExtension[] {
        EditorExtension.Standard, EditorExtension.Comments,
        EditorExtension.TrackChanges, EditorExtension.VersionHistory
    })">
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
    <e-richtexteditorui-commentsettings user="@ViewBag.commentSettingsUser" documentId="@ViewBag.documentId" commentChange="onCommentChange"></e-richtexteditorui-commentsettings>
    <e-richtexteditorui-trackchangessettings user="@ViewBag.trackChangesSettingsUser" changeResolved="onChangeResolved"></e-richtexteditorui-trackchangessettings>
    <e-richtexteditorui-versionhistorysettings documentId="@ViewBag.documentId" storage="@("versionHistoryStorage")" user="@ViewBag.commentSettingsUser" autoSnapshot="@ViewBag.versionHistorySettingsAutoSnapshot" retention="@ViewBag.versionHistorySettingsRetention"></e-richtexteditorui-versionhistorysettings>
    <e-richtexteditorui-mentionsettings dataSource="@ViewBag.mentionSettingsDataSource" fields="@ViewBag.mentionSettingsFields"></e-richtexteditorui-mentionsettings>
</ejs-richtexteditorui>

<script>
    // Storage script from collaboration.md ("Set the storage at initial render only") goes before the editor tag:
    // var versionHistoryStorage = new ej.richtexteditorui.IndexedDbVersionHistoryStorage('review-app');
    var currentUser = { id: '@ViewBag.userId', role: '@ViewBag.role' };

    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    function onCommentChange(args) { console.log('comment', args.action, args.threadId); }
    function onChangeResolved(args) { console.log(args.action, args.resolvedIds); }

    function onCreated() {
        var editor = getEditor();
        // Replace IndexedDb storage with a server-backed provider / RemoteVersionHistoryStorage in production.
        editor.commentSettings.provider = new ej.richtexteditorui.IndexedDbCommentProvider('review-app');
        editor.commentSettings.canPerform = function (action, actor) {
            return action === 'create' || actor.id === currentUser.id || currentUser.role === 'reviewer';
        };
        editor.trackChangesSettings.canResolve = function () { return currentUser.role === 'reviewer'; };
        editor.versionHistorySettings.canPerform = function (action) {
            return action !== 'delete' || currentUser.role === 'reviewer';
        };
        editor.dataBind();
        // Authors start in suggesting mode.
        if (currentUser.role === 'author') { editor.ui.trackChanges.enableTrackChanges(); }
    }

    function acceptAll() { getEditor().ui.trackChanges.acceptAllTrackedChanges(); }
    function rejectAll() { getEditor().ui.trackChanges.rejectAllTrackedChanges(); }
    function saveVersion() { getEditor().ui.versionHistory.createVersion({ name: 'Review round' }); }
</script>
```

**Why this config**
- Comments, track changes and version history are never part of a preset; add each extension and its toolbar item(s).
- Each feature has its own `user` (comment, track changes and version history settings); use the same stable app user ID everywhere. Comment changes require the comment settings `user`.
- `commentSettings.canPerform(action, actor)` (`'create' | 'edit' | 'delete' | 'resolve' | 'reopen'`), `trackChangesSettings.canResolve(change, action)` and `versionHistorySettings.canPerform(action)` implement roles. Callback and provider properties are JavaScript objects, so assign them in `created` and call `editor.dataBind()`.
- Track changes starts off; users toggle it from the `TrackChanges` menu (Ctrl+Shift+Y) or you call `ui.trackChanges.enableTrackChanges()` (here in `created`).
- `IndexedDbCommentProvider` / `IndexedDbVersionHistoryStorage` keep data in one browser profile only. For multi-user review implement a `CommentProvider` against your server and use `RemoteVersionHistoryStorage`.

**Variations**
- Programmatic comments: `editor.ui.comment.addThread({ format: 'text', value: 'Please check this figure.' })` (the selection is the anchor), `resolve(threadId)`, `getThreads('open')`.
- Reviewers who may still comment: comment changes are refused when the editor is read-only, so keep `readOnly` off and use `canPerform` / `beforeCommandExecute` to restrict editing.
- Changes panel: `ui.trackChanges.showChangesPanel()`; versions panel: `ui.versionHistory.showPanel()`.
- Live co-editing: add recipe 7 (`EditorExtension.Collaboration`); then use `RemoteVersionHistoryStorage` (browser-only storage is rejected in collaborative mode).

---

## 7. Real-time collaborative editor with Yjs

**Extensions:** `Standard`, `Collaboration` (opt-in). Requires `npm install yjs y-websocket` (Yjs `>=13.5.38 <14`), a script bundle that exposes `Y` and `WebsocketProvider` to the page, and a y-websocket (or other provider) server.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.room = Context.Request.Query["room"].FirstOrDefault() ?? "article-42";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "Underline", "|",
        "BulletFormatList", "NumberFormatList", "Checklist", "|", "Link", "Image", "Table"
    };
    ViewBag.collaborationSettingsCursor = new { user = new { id = "u1", name = "Alex Morgan", color = "#2563EB" } };
}

<ejs-richtexteditorui id="editor" height="600" created="onCreated"
    extensions="@(new EditorExtension[] { EditorExtension.Standard, EditorExtension.Collaboration })">
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
    <e-richtexteditorui-collaborationsettings cursor="@ViewBag.collaborationSettingsCursor" avatarPosition="Right" maxVisibleUsers="4"></e-richtexteditorui-collaborationsettings>
</ejs-richtexteditorui>

<script>
    // One Yjs doc and provider per room; the room name must match on every client.
    var doc = new Y.Doc();
    var provider = new WebsocketProvider('wss://example.com/collab', '@ViewBag.room', doc);

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.collaborationSettings.yjs = Y;
        editor.collaborationSettings.fragment = doc.getXmlFragment('prosemirror');   // same name on every client
        editor.collaborationSettings.awareness = provider.awareness;
        editor.collaborationSettings.synced = new Promise(function (resolve) {
            provider.once('sync', function () { resolve(); });
        });
        editor.dataBind();
    }

    window.addEventListener('beforeunload', function () {
        provider.destroy();
        doc.destroy();
    });
</script>
```

**Why this config**
- Do **not** set `value`: the shared Yjs fragment is the source of truth. Persist content on the Yjs server.
- `yjs`, `fragment`, `awareness` and `synced` are JavaScript objects, so they are assigned in `created` followed by `editor.dataBind()`.
- `awareness` + `cursor.user` drive remote cursors and the collaborators bar (`avatarPosition`: `'Left' | 'Center' | 'Right'`; `maxVisibleUsers` default 3).
- Every client must load the **same extensions**, server URL, room name and `fragment` name; a client with fewer extensions becomes read-only and stops syncing.
- Undo/redo only affect the local user's edits.

**Variations**
- Shared comments: add `EditorExtension.Comments`, set `comments="true"` on `e-richtexteditorui-collaborationsettings` and **don't** set `commentSettings.provider` (a provider takes precedence and disables Yjs sharing). `synced` must resolve before comments can change.
- Track changes: add `EditorExtension.TrackChanges`; pending changes sync with the content, nothing else to configure.
- Version history: add `EditorExtension.VersionHistory` and configure `versionHistorySettings.storage` at initial render (never in `created` or another event; see collaboration.md, "Set the storage at initial render only") with `new ej.richtexteditorui.OfflineQueueVersionHistoryStorage({ remote: new ej.richtexteditorui.RemoteVersionHistoryStorage({ baseUrl: 'https://example.com/api/history' }) })` (browser-only storage fails with `operationFailed`, `operation: 'init'`).
- Two copies of Yjs on the page cause "fragment comes from another Yjs copy"; make sure the bundle contains a single `yjs`.

---

## 8. AI writing assistant editor

**Extensions:** `Basic`, `AiAssist` (also part of `Standard`). Provider classes come from `@syncfusion/ej2-interactive-chat` (`ej.interactivechat`).
**Toolbar:** `AIAssist` (chat panel in the sidebar), `AIQuickActions` (menu of one-click prompts).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "AIQuickActions", "AIAssist", "|", "Undo", "Redo", "|", "Formats", "Bold", "Italic", "|",
        "BulletFormatList", "NumberFormatList", "Link"
    };
    ViewBag.aiAssistSettingsModels = new object[] {
        new { id = "gpt-4o", name = "GPT-4o" },
        new { id = "gpt-4o-mini", name = "GPT-4o mini" }
    };
    ViewBag.aiAssistSettingsPromptSuggestions = new string[] {
        "Summarize this document", "Suggest a title", "Fix grammar and spelling"
    };
    ViewBag.aiAssistSettingsQuickActions = new object[] {
        new { id = "improve", text = "Improve writing", prompt = "Improve the writing of the text", context = "Selection" },
        new {
            id = "tone",
            text = "Change tone",
            items = new object[] {
                new { id = "formal", text = "Formal", prompt = "Rewrite the text in a formal tone", context = "Selection" },
                new { id = "friendly", text = "Friendly", prompt = "Rewrite the text in a friendly tone", context = "Selection" }
            }
        },
        new { separator = true },
        new { id = "summary", text = "Summarize document", prompt = "Summarize this document", context = "Document" }
    };
    ViewBag.aiAssistSettingsAttachmentSettings = new { enable = false };
}

<button onclick="fixGrammar()">Fix grammar</button>

<ejs-richtexteditorui id="editor" valueFormat="Html" value="<p>Draft your text here, select it and pick an AI action.</p>" height="560"
    beforeAIPromptSend="onBeforeAIPromptSend" aiResponseError="onAiResponseError" beforeCommandExecute="onBeforeCommandExecute" created="onCreated"
    extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.AiAssist })">
    <e-richtexteditorui-aiassistsettings models="@ViewBag.aiAssistSettingsModels" selectedModel="gpt-4o-mini"
        promptPlaceholder="Ask AI to write, rewrite or summarize..." promptSuggestions="@ViewBag.aiAssistSettingsPromptSuggestions"
        quickActions="@ViewBag.aiAssistSettingsQuickActions" attachmentSettings="@ViewBag.aiAssistSettingsAttachmentSettings"></e-richtexteditorui-aiassistsettings>
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
</ejs-richtexteditorui>

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        // The URL is YOUR server route; it adds the API key and forwards to the AI service. Never ship keys to the browser.
        editor.aiAssistSettings.provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/chat' });
        editor.dataBind();
    }

    function fixGrammar() {
        document.getElementById('editor').ej2_instances[0].executeAIPrompt('Fix grammar and spelling', 'Selection');
    }

    function onBeforeAIPromptSend(args) {
        if (args.context.content.length > 20000) { args.cancel = true; }   // guard token cost
    }

    function onAiResponseError(args) {
        console.error('AI error', args.code, args.error);
    }

    function onBeforeCommandExecute(args) {
        if (args.command === 'insertAIContent') {
            console.log('Inserting AI response, mode:', args.value.mode);   // 'Insert' | 'Replace'
        }
    }
</script>
```

**Why this config**
- `aiAssistSettings.provider` is required for prompts to work. Assign it in `created` and point it at your own server route that holds the API key (backend proxy).
- Quick actions use `context`: `'Selection' | 'Document' | 'None' | 'Auto'`; `items` makes a submenu, `{ separator = true }` a divider.
- `executeAIPrompt(prompt, context?)` opens AI Chat and sends a prompt from your own UI (context defaults to `'Auto'`).
- Inserting a response is a normal command (`'insertAIContent'`); inspect or cancel it in `beforeCommandExecute`; it is undoable.
- `beforeAIPromptSend` (cancelable; `prompt`, `context`, `skill`, `connectors`, `quickAction`) is the place for quotas and PII checks.

**Variations**
- Fully custom backend protocol: assign a `CallbackTransport` subclass from `@syncfusion/ej2-interactive-chat` as `provider`; its callback receives `(req, sink)` and streams with `sink.started(id)`, `sink.text(chunk)`, `sink.finish('complete')`, honoring `sink.cancelled` / `sink.onCancel` (see the interactive-chat docs for the full contract).
- Store chat history on your server with `persistenceAdapter` (default stores in local storage; `LocalPersistence` from interactive-chat takes a key).
- Hide history / enable dictation: `enableHistory="false"`, `enableSpeechToText="true"` on `e-richtexteditorui-aiassistsettings`.
- Using `EditorExtension.Standard`? AI Assist is already loaded; still set the provider and add the two toolbar items.

---

## 9. Read-only viewer / edit-preview toggle

**Extensions:** whatever the content needs to render (content with tables needs `EditorExtension.Table`, etc.). Use the same set as the authoring editor, typically `EditorExtension.Standard`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.html = "<h2>Release notes</h2><p>This content is shown in preview mode.</p>";
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "Underline", "|", "Link", "Image", "Table"
    };
}

<button id="modeButton" type="button" onclick="toggleMode()">Edit</button>

<ejs-richtexteditorui id="editor" valueFormat="Html" value="@ViewBag.html" readOnly="true" cssClass="article-preview"
    extensions="@(new EditorExtension[] { EditorExtension.Standard })">
    <e-richtexteditorui-toolbarsettings enable="false" items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
</ejs-richtexteditorui>

<script>
    var editing = false;

    function toggleMode() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editing = !editing;
        editor.readOnly = !editing;
        editor.toolbarSettings.enable = editing;
        editor.cssClass = editing ? '' : 'article-preview';
        editor.dataBind();
        document.getElementById('modeButton').textContent = editing ? 'Preview' : 'Edit';
    }
</script>
```

**Why this config**
- `readOnly` keeps content selectable/copyable but not editable, and disables toolbar items; it can be toggled at runtime.
- Hiding the toolbar (`enable="false"` on the toolbar settings) gives a clean viewer; toggling both properties switches modes without re-rendering, so content and undo history stay.
- `enabled="false"` disables the whole component (greyed out, not focusable); use it for "form field disabled", not for previews.
- Load the same extensions as the authoring side; content nodes whose extension isn't loaded are not kept.

**Variations**
- Static rendering without an editor instance: output saved HTML into a `div` after sanitizing it on the server (for example with HtmlSanitizer) and include the theme's content CSS; cheaper for long lists.
- Pure viewer with no chrome and no quick toolbars: also add `<e-richtexteditorui-quicktoolbarsettings enable="false"></e-richtexteditorui-quicktoolbarsettings>`.
- Read-only for some users, comment-only for others: see recipe 6.

---

## 10. Form field with validation and reset

**Extensions:** `Basic`, `Counter` (for the length rule).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.htmlAttributes = new Dictionary<string, object> {
        { "name", "description" },
        { "aria-labelledby", "desc-label" }
    };
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "|", "BulletFormatList", "NumberFormatList", "|", "Link"
    };
    ViewBag.counterSettingsCharacters = new { limit = 2000 };
    ViewBag.counterSettingsWords = new { enable = false };
}

<form id="feedbackForm" action="/Feedback/Save" method="post" novalidate>
    <label>Title <input name="title" id="title" required /></label>
    <label id="desc-label">Description</label>
    <ejs-richtexteditorui id="editor" enableFormSupport="true" valueFormat="Html" saveInterval="500" height="250"
        placeholder="Describe the issue" htmlAttributes="@ViewBag.htmlAttributes" change="onChange" blur="onBlur"
        extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Counter })">
        <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
        <e-richtexteditorui-countersettings characters="@ViewBag.counterSettingsCharacters" words="@ViewBag.counterSettingsWords"></e-richtexteditorui-countersettings>
    </ejs-richtexteditorui>
    <div id="fieldError" role="alert" class="field-error"></div>
    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
</form>

<script>
    var touched = false;

    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    function validate() {
        var text = getEditor().getText().trim();
        if (!text) { return 'Description is required.'; }
        if (text.length < 20) { return 'Please write at least 20 characters.'; }
        return null;
    }

    function showError() {
        var message = validate();
        var editorElement = document.getElementById('editor');
        document.getElementById('fieldError').textContent = message || '';
        editorElement.setAttribute('aria-invalid', String(!!message));
        editorElement.classList.toggle('e-error', !!message);
        return message;
    }

    function onChange() { if (touched) { showError(); } }
    function onBlur() { touched = true; showError(); }

    document.getElementById('feedbackForm').addEventListener('submit', function (e) {
        touched = true;
        if (showError()) {
            e.preventDefault();
            getEditor().focusIn();
        }
    });

    document.getElementById('feedbackForm').addEventListener('reset', function () {
        touched = false;
        document.getElementById('fieldError').textContent = '';
    });
</script>
```

**Why this config**
- Validate with `getText().trim()`: `getHtml()` of an "empty" editor still contains an empty paragraph.
- Read content at submit time from the instance; it includes edits not yet reported by `change`.
- `enableFormSupport="true"` + `htmlAttributes` `name` renders a hidden `<textarea name="description">` kept in sync on each `change`, and binds the form's native `reset` to the editor, which restores the initial value. Use `valueFormat="Html"` so the submitted value is HTML.
- `blur` flushes pending `change` and is the natural "touched" moment.
- `cssClass` / `htmlAttributes` carry error styling and ARIA state.
- On the server, bind the posted `description` field and validate again. Treat the HTML as untrusted input: sanitize it (for example with HtmlSanitizer) before storing or rendering it, and include antiforgery validation (`[ValidateAntiForgeryToken]`) on the action.

**Variations**
- Submit with `fetch`: call `editor.getHtml()` and send it as JSON.
- Clear from code: `editor.reset()` restores the initial value (or clears the editor when none was given).
- Disable while submitting: `editor.enabled = false; editor.dataBind();` or `editor.readOnly = true; editor.dataBind();`.

---

## 11. Custom toolbar button, custom slash item, custom command

**Extensions:** `EditorExtension.Standard` (for slash commands). Custom items need no extension.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new object[] {
        "Undo", "Redo", "|", "Formats", "Bold", "Italic", "|",
        new { actionId = "meetingTemplate", text = "Template", tooltipText = "Insert meeting template" },
        new { actionId = "insertDate", text = "Date", tooltipText = "Insert today's date" },
        new { actionId = "h2", text = "H2", tooltipText = "Heading 2" }
    };
    ViewBag.slashCommandSettingsItems = new object[] {
        "Paragraph", "Heading 1", "Heading 2", "BulletList", "Table",
        new {
            text = "Meeting notes",
            command = "meetingTemplate",
            iconCss = "e-icons e-description",
            type = "Templates",
            description = "Insert the meeting-notes template"
        },
        new {
            text = "Today",
            command = "insertDate",
            iconCss = "e-icons e-day",
            type = "Templates",
            description = "Insert today's date"
        }
    };
}

<ejs-richtexteditorui id="editor" valueFormat="Html"
    extensions="@(new EditorExtension[] { EditorExtension.Standard })">
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems" itemClicked="onToolbarSettingsItemClicked"></e-richtexteditorui-toolbarsettings>
    <e-richtexteditorui-slashcommandsettings items="@ViewBag.slashCommandSettingsItems" itemSelect="onSlashCommandSettingsItemSelect"></e-richtexteditorui-slashcommandsettings>
</ejs-richtexteditorui>

<script>
    var meetingTemplate =
        '<h2>Meeting notes</h2><p><strong>Date:</strong> </p><h3>Attendees</h3><ul><li><p></p></li></ul>' +
        '<h3>Action items</h3><ul><li><p></p></li></ul>';

    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    function insertTemplate() {
        getEditor().commands().insertContent().content(meetingTemplate).apply();
    }

    function insertDate() {
        getEditor().commands().insertContent().content(new Date().toLocaleDateString()).apply();
    }

    function onToolbarSettingsItemClicked(args) {
        switch (args.item && args.item.id) {
            case 'meetingTemplate': insertTemplate(); break;
            case 'insertDate': insertDate(); break;
            case 'h2': getEditor().commands().heading2().apply(); break;
        }
    }

    function onSlashCommandSettingsItemSelect(args) {
        if (args.itemData.command === 'meetingTemplate') { insertTemplate(); }
        if (args.itemData.command === 'insertDate') { insertDate(); }
    }
</script>
```

**Why this config**
- Custom toolbar items are `{ actionId, text?, tooltipText?, prefixIcon? }` (plus other ej2 toolbar `ItemModel` fields); the item id defaults to `actionId`; the toolbar `itemClicked` event reports clicks (use `beforeCommandExecute` to cancel built-in commands).
- Custom slash items are `{ text, command, iconCss, type, description? }`; handle them in the slash command `itemSelect` event via `args.itemData.command` (`args.cancel` is available).
- `commands()` builders cover built-ins: `heading1()`-`heading4()`, `paragraph()`, `bold()`, `link().url(...).text(...)`, `fontColor().color('#d00')`, `setTextAlign().align('center')`, `table().insertTable({...})`, `insertContent().content(...)`, and so on. Always end with `.apply()`.
- A custom command is a function that runs one or more builders, as `insertTemplate()` does above; call it from a toolbar item, a slash item or a button on the page.

**Variations**
- Custom items in quick toolbars: add the same `{ actionId = ... }` objects to the `text`, `link`, `image`, `table`, `video` or `audio` attribute of `e-richtexteditorui-quicktoolbarsettings`.
- Enable/disable a custom item at runtime: `editor.updateToolbarItems([{ action: 'disable', itemId: 'meetingTemplate' }])` (`'add' | 'remove' | 'show' | 'hide' | 'enable' | 'disable'`).
- Reflect formatting state on your own buttons: the toolbar `updatedToolbarStatus` event gives `activeMarks`, `blockFormats`, `styles`.
- Rebind built-in shortcuts with the `keyBindings` property (see the keyboard-shortcuts reference).

---

## 12. Restricted / locked-down editor

**Extensions (allow-list):** `Bold`, `Italic`, `Underline`, `Link`, `List`, `PasteCleanup`. Nothing else is loaded, so nothing else can be created by shortcuts, input rules or paste.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "Underline", "|", "BulletList", "NumberedList", "|", "Link"
    };
    ViewBag.quickToolbarSettingsLink = new string[] { "Open", "Edit", "Remove" };
    // Paste as plain text and strip dangerous tags/attributes.
    ViewBag.pasteCleanupSettingsDeniedTags = new string[] { "script", "iframe", "object", "embed", "style" };
    ViewBag.pasteCleanupSettingsDeniedAttrs = new string[] { "style", "class", "id", "onclick", "onerror" };
    // Only https and mailto links; https is prefixed when the user types "example.com".
    ViewBag.linkSettingsAllowedProtocols = new string[] { "https", "mailto" };
    // Keep only these inline CSS properties in value / insertContent / paste.
    ViewBag.allowedCssProperties = new string[] { "text-align" };
}

<ejs-richtexteditorui id="editor" valueFormat="Html" allowedCssProperties="@ViewBag.allowedCssProperties" beforeCommandExecute="onBeforeCommandExecute"
    extensions="@(new EditorExtension[] {
        EditorExtension.Bold, EditorExtension.Italic, EditorExtension.Underline,
        EditorExtension.Link, EditorExtension.List, EditorExtension.PasteCleanup
    })">
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems" enableFloating="false"></e-richtexteditorui-toolbarsettings>
    <e-richtexteditorui-quicktoolbarsettings link="@ViewBag.quickToolbarSettingsLink"></e-richtexteditorui-quicktoolbarsettings>
    <e-richtexteditorui-pastecleanupsettings plainText="true" deniedTags="@ViewBag.pasteCleanupSettingsDeniedTags" deniedAttrs="@ViewBag.pasteCleanupSettingsDeniedAttrs"></e-richtexteditorui-pastecleanupsettings>
    <e-richtexteditorui-linksettings allowedProtocols="@ViewBag.linkSettingsAllowedProtocols" defaultProtocol="https" autoPrependProtocol="true" defaultTarget="_blank"></e-richtexteditorui-linksettings>
    <e-richtexteditorui-interactionsettings enableAutoFormat="false" enableTabKeyIndent="false"></e-richtexteditorui-interactionsettings>
</ejs-richtexteditorui>

<script>
    // Last line of defense: block anything not on the allow-list, whatever its source.
    var allowedCommands = ['bold', 'italic', 'underline', 'link', 'bulletList', 'numberedList', 'undo', 'redo'];

    function onBeforeCommandExecute(args) {
        if (args.source !== 'api' && allowedCommands.indexOf(args.command) === -1) {
            console.warn('Blocked command', args.command, 'from', args.source);
            args.cancel = true;
        }
    }
</script>
```

**Why this config**
- The extension list is the real allow-list: a feature whose extension isn't loaded has no toolbar item, no shortcut, no input rule, and its nodes are dropped from loaded/pasted content.
- Paste cleanup settings: `plainText="true"` pastes text only; `keepFormat="false"` keeps structure but drops styling; `deniedTags` / `deniedAttrs` strip specific markup; `prompt="true"` asks the user each time. Paste cleanup requires `EditorExtension.PasteCleanup`.
- `allowedCssProperties` replaces the default CSS allow-list for the value, `insertContent()` and paste; an empty array keeps only `list-style-type` / `list-style`.
- `allowedProtocols` on the link settings (default `['http', 'https', 'mailto', 'tel']`) rejects other schemes such as `javascript:`.
- `beforeCommandExecute` sees `command`, `source` (`'toolbar' | 'quickToolbar' | 'keyboard' | 'slashCommand' | 'contextMenu' | 'sidebar' | 'dialog' | 'api' | 'inputRule'`) and can cancel. Confirm the exact command names in the allow-list (`'bulletList'`, `'numberedList'`, `'link'`) by logging `args.command` in `commandExecuted`.

**Variations**
- Restrict uploads: add `EditorExtension.Image` and `<e-richtexteditorui-imagesettings allowedTypes="@ViewBag.imageSettingsAllowedTypes" maxFileSize="2097152" uploadUrl="/Images/Upload"></e-richtexteditorui-imagesettings>` with `ViewBag.imageSettingsAllowedTypes = new string[] { ".png" };`, and an auth header in `fileUploading`.
- Block drag-and-drop files: `beforeFileDrop="onBeforeFileDrop"` with `args.cancel = true`.
- Disable a single keyboard shortcut: `keyBindings` (see the keyboard-shortcuts reference) or cancel in `beforeCommandExecute` when `args.source === 'keyboard'`.
- Always sanitize again on the server; client restrictions are UX, not security.

---

## 13. Localized RTL editor (Arabic)

**Extensions:** any; here `EditorExtension.Basic`. Uses `L10n` from `ej.base` (key `'richtexteditor-ui'`).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "Undo", "Redo", "|", "Bold", "Italic", "Underline", "Strikethrough", "|",
        "Formats", "Quote", "|", "BulletList", "NumberedList", "|", "Link"
    };
}

<ejs-richtexteditorui id="editor" locale="ar" enableRtl="true" placeholder="اكتب هنا..." valueFormat="Html" value="<p>مرحبا بكم في المحرر.</p>"
    extensions="@(new EditorExtension[] { EditorExtension.Basic })">
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
</ejs-richtexteditorui>

<script>
    // Load before the editor is created. Keys you don't translate fall back to English.
    ej.base.L10n.load({
        'ar': {
            'richtexteditor-ui': {
                undo: 'تراجع',
                redo: 'إعادة',
                bold: 'غامق',
                italic: 'مائل',
                underline: 'تسطير',
                strikethrough: 'يتوسطه خط',
                formats: 'التنسيقات',
                paragraph: 'فقرة',
                blockquote: 'اقتباس',
                link: 'رابط',
                bulletList: 'قائمة نقطية',
                numberedList: 'قائمة مرقمة',
                openLink: 'فتح الرابط',
                editLink: 'تعديل الرابط',
                removeLink: 'إزالة الرابط',
                copyLink: 'نسخ الرابط'
            }
        }
    });
</script>
```

**Why this config**
- `enableRtl` mirrors the toolbar, popups and content direction; `locale` selects the translation set loaded with `L10n.load` under `'richtexteditor-ui'`.
- Locale keys are camelCase tooltip/label names (for example `undo`, `bold`, `formats`, `bulletList`, `openLink`); slash menu labels use keys like `slashCommandItemHeadingOneText`. See the globalization reference for the full key list.
- `locale` and `enableRtl` can change at runtime; the toolbar and quick toolbars update.
- `placeholder` is not localized automatically; pass the translated string.
- Place the `L10n.load` script so it runs before the editor initializes: the `<script>` after the tag runs before `<ejs-scripts>` in the layout creates the component.

**Variations**
- Language switcher: set `editor.locale = lang; editor.enableRtl = lang === 'ar'; editor.dataBind();`.
- Mixed-direction content inside an LTR editor: keep `enableRtl="false"` and allow the `direction` CSS property (it is in the default `allowedCssProperties`).
- Load CLDR data separately if you also format dates/numbers with other Syncfusion components.

---

## 14. Editor inside a modal or tab

**Extensions:** `EditorExtension.Standard` (any). Key settings: dialog settings, quick toolbar `enableAppendToBody`, toolbar `enableFloating`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.html = "<p>Hello</p>";
    ViewBag.toolbarSettingsItems = new string[] {
        "Bold", "Italic", "Underline", "|", "BulletFormatList", "NumberFormatList", "|", "Link", "Image", "Table"
    };
}

<div id="noteHtml">@Html.Raw(ViewBag.html)</div>
<button type="button" onclick="openModal()">Edit</button>

<div id="noteModal" class="modal-backdrop" style="display:none; position:fixed; inset:0; z-index:1000; background:rgba(0,0,0,.4);">
    <div role="dialog" aria-modal="true" class="modal" style="max-height:80vh; overflow:auto;">
        <ejs-richtexteditorui id="editor" valueFormat="Html" value="@ViewBag.html" height="360"
            extensions="@(new EditorExtension[] { EditorExtension.Standard })">
            <e-richtexteditorui-dialogsettings target="body" modalMode="Modal" zIndex="2000"></e-richtexteditorui-dialogsettings>
            <e-richtexteditorui-quicktoolbarsettings enableAppendToBody="true"></e-richtexteditorui-quicktoolbarsettings>
            <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems" enableFloating="false"></e-richtexteditorui-toolbarsettings>
        </ejs-richtexteditorui>
        <button type="button" onclick="saveNote()">Save</button>
        <button type="button" onclick="closeModal()">Cancel</button>
    </div>
</div>

<script>
    function getEditor() { return document.getElementById('editor').ej2_instances[0]; }

    function openModal() {
        document.getElementById('noteModal').style.display = 'block';
        getEditor().focusIn();
    }

    function closeModal() {
        document.getElementById('noteModal').style.display = 'none';
    }

    function saveNote() {
        var html = getEditor().getHtml();
        // Sanitize on the server before storing or rendering; this sample shows the saved text only.
        document.getElementById('noteHtml').textContent = html;
        closeModal();
    }
</script>
```

**Why this config**
- Dialog settings `target`: `null` (default) keeps editor dialogs inside the editor, where a small or scrolling modal clips them; `"body"`, a CSS selector or an element moves them. `zIndex` (default `1005`) must exceed your modal's (1000 here); `modalMode`: `Auto`, `Modal` or `NonModal`.
- Quick toolbar `enableAppendToBody="true"` mounts quick toolbars on `document.body` so `overflow: auto` containers don't clip them.
- `enableFloating="false"` keeps the toolbar from sticking to the page while the modal body scrolls.
- Read content through the instance before closing.
- No manual `refresh()` is needed when a hidden container becomes visible: the editor observes its own size (ResizeObserver) and recalculates toolbar overflow.

**Variations**
- Tabs: keep the editor rendered and hide inactive tabs with CSS so content and undo history survive tab switches, or save content on tab change via `getHtml()`.
- Syncfusion Dialog as the modal: same settings; set the editor dialog settings `zIndex` above the dialog's z-index.
- Cancel the editor's own dialogs inside your modal: `beforeDialogOpen="fn"` (`args.source` names the feature, `args.cancel = true`); close one from code with `editor.closeDialog(ej.richtexteditorui.DialogType.InsertLink)`.
- Full screen from inside a modal: `fullScreenMode="FullView"` covers the viewport.

---

## Quick decision table

| Requirement | Extension(s) | Toolbar / slash item | Setting / API |
| --- | --- | --- | --- |
| Images (server upload) | `EditorExtension.Image` | `Image` / slash `Image` | image settings `uploadUrl`, `imageUrl`; `fileUploading` for headers |
| Images embedded | `EditorExtension.Image` | `Image` | image settings `saveFormat="Base64"` |
| Tables | `EditorExtension.Table` | `Table` / slash `Table` | table settings; `commands().table().insertTable({...})` |
| Code blocks | `EditorExtension.CodeBlock` | `CodeBlock` | code block settings `languages`, `defaultLanguage` |
| Callouts | `EditorExtension.Callout` | `Callout`, `CalloutInfo`... / slash `Info`, `Warning`, `Error`, `Success`, `Note` | `commands().callout().callout('info')` |
| Checklists | `EditorExtension.Checklist` | `Checklist` / slash `Checklist` | list settings `checklistType` |
| Collapsible | `EditorExtension.Collapsible` | `Collapsible` / slash `Collapsible ...` | `commands().collapsible()` |
| Slash menu | `EditorExtension.SlashCommand` | type `/` | slash command settings `items`, `itemSelect` |
| Mentions | `EditorExtension.Mention` | type `@` | mention settings `dataSource`, `fields` |
| Emoji | `EditorExtension.Emoji` | `EmojiPicker` / slash `Emoji` | emoji settings |
| Word/char count, limits | `EditorExtension.Counter` | footer | counter settings `characters` / `words` `limit` |
| Markdown value | `EditorExtension.Markdown` | - | `valueFormat="Markdown"`, `getMarkdown()` |
| Import/export | `EditorExtension.ImportExport` | `Import`, `Export`, `ImportWord`, `ExportPDF`... | import/export settings; `ui.importExport.exportPdf()` |
| Print | `EditorExtension.Print` | `Print` | `ui.print()` |
| Find & replace | `EditorExtension.FindReplace` | `FindReplace` | `keyBindings` for shortcuts |
| Source view | `EditorExtension.SourceCode` | `SourceCode` | `ui.sourceCode.toggle()` |
| Full screen | `EditorExtension.FullScreen` | `FullScreen` | `fullScreenMode`; `ui.fullScreen.toggle()` |
| Paste control | `EditorExtension.PasteCleanup` | - | paste cleanup settings |
| Comments | `EditorExtension.Comments` (opt-in) | `AddComment`, `ViewComments` | comment settings `user`, `provider`; `ui.comment` |
| Track changes | `EditorExtension.TrackChanges` (opt-in) | `TrackChanges` | track changes settings `user`; `ui.trackChanges` |
| Version history | `EditorExtension.VersionHistory` (opt-in) | `VersionHistory` | version history settings `storage`; `ui.versionHistory` |
| Real-time co-editing | `EditorExtension.Collaboration` (opt-in) | - | collaboration settings `yjs`, `fragment`, `awareness` |
| AI | `EditorExtension.AiAssist` | `AIAssist`, `AIQuickActions` | AI assist settings `provider`; `executeAIPrompt()` |
| Enter-to-send | any | - | `beforeKeyAction` (`args.key === 'Enter'`, `args.cancel`) |
| Block/inspect commands | any | - | `beforeCommandExecute` / `commandExecuted` |
| Custom button | any | `{ actionId, ... }` | toolbar settings `itemClicked` |
| Read-only | any | - | `readOnly`, toolbar settings `enable="false"` |
| Form post / reset | any | - | `enableFormSupport`, `htmlAttributes` `name`, `reset()` |
| RTL / language | any | - | `enableRtl`, `locale` + `ej.base.L10n.load({ xx: { 'richtexteditor-ui': {...} } })` |
| Modal / clipped popups | any | - | dialog settings `target`, `zIndex`; quick toolbar `enableAppendToBody` |

