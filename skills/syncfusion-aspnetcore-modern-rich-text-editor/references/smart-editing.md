# Smart Editing: Slash Commands, Emoji Picker and Mentions in ASP.NET Core

Inline, keyboard-first insertion in the ASP.NET Core Modern Rich Text Editor (`<ejs-richtexteditorui>`): the `/` command popup (`slashCommandSettings`), the emoji picker and `:` emoji completion (`emojiSettings`), and `@` mentions (`mentionSettings`). Each feature is an extension that must be in the `extensions` list. `EditorExtension.Standard` contains all three; `EditorExtension.Basic` contains none of them.

## Table of Contents
- [Extensions required](#extensions-required)
- [Slash commands](#slash-commands)
  - [SlashCommandSettings](#slashcommandsettings)
  - [Built-in slash items](#built-in-slash-items)
  - [Configure items and popup size](#configure-items-and-popup-size)
  - [Custom slash items and ItemSelect](#custom-slash-items-and-itemselect)
- [Emoji picker](#emoji-picker)
  - [EmojiSettings](#emojisettings)
  - [Toolbar, slash and colon entry points](#toolbar-slash-and-colon-entry-points)
  - [Custom emoji set and ItemSelect](#custom-emoji-set-and-itemselect)
- [Mentions](#mentions)
  - [MentionSettings](#mentionsettings)
  - [Local data source and fields](#local-data-source-and-fields)
  - [Templates](#templates)
  - [Remote search with filtering](#remote-search-with-filtering)
  - [Mention events](#mention-events)
  - [How mentions are stored](#how-mentions-are-stored)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Extensions required

| Feature | Extension value | Settings | Entry points |
| --- | --- | --- | --- |
| Slash commands | `EditorExtension.SlashCommand` | `slashCommandSettings` | Type `/` |
| Emoji picker | `EditorExtension.Emoji` | `emojiSettings` | `EmojiPicker` toolbar item, `Emoji` slash item, type `:` |
| Mentions | `EditorExtension.Mention` | `mentionSettings` | Type the `mentionChar` (default `@`) |

All three are in `EditorExtension.Standard`. With `EditorExtension.Basic`, add them explicitly:

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.SlashCommand, EditorExtension.Emoji, EditorExtension.Mention })">
</ejs-richtexteditorui>
```

Slash items are also filtered by extension: an item whose owning extension is not loaded is dropped from the popup (with a console warning).

## Slash commands

Typing `/` opens a popup of block and insert commands, grouped by type. The user filters by typing (spaces allowed) and picks with mouse, arrow keys and Enter. On selection, the `/query` text is removed before the command runs.

### SlashCommandSettings

Configured with the child tag `<e-richtexteditorui-slashcommandsettings items="..." popupWidth="..." itemSelect="fn"></e-richtexteditorui-slashcommandsettings>`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | array of item names and custom item objects | `['Paragraph', 'Emoji', 'Heading 1', 'Heading 2', 'Heading 3', 'Heading 4', 'NumberedList', 'BulletList', 'Checklist', 'Blockquote', 'Table', 'Link', 'Image', 'Collapsible Paragraph', 'Collapsible Heading 1', 'Collapsible Heading 2', 'Collapsible Heading 3', 'Collapsible Heading 4', 'Info', 'Warning', 'Error', 'Success', 'Note']` | Items in order; built-in names and custom objects can be mixed. |
| `popupWidth` | string or number | `'300px'` | Popup width; a number means pixels; percentages allowed. |
| `popupHeight` | string or number | `'320px'` | Popup height. |
| `itemSelect` | event (JS function name) | - | Raised when an item is picked. |

All three properties can be changed at runtime through the client instance.

### Built-in slash items

Item names and the extension that must be loaded:

| Item | Action | Group | Extension |
| --- | --- | --- | --- |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | Converts the block | Basic Block | `EditorExtension.Basic` |
| `Blockquote` | Quote block | Basic Block | `EditorExtension.Basic` |
| `NumberedList`, `BulletList` | List | Basic Block | `EditorExtension.Basic` |
| `Checklist` | Checklist | Basic Block | `EditorExtension.Checklist` |
| `Info`, `Warning`, `Error`, `Success`, `Note` | Callout of that variant | Basic Block | `EditorExtension.Callout` |
| `Collapsible Paragraph`, `Collapsible Heading 1` ... `Collapsible Heading 4` | Collapsible block | Basic Block | `EditorExtension.Collapsible` |
| `Table` | Opens the insert table dialog | Basic Block | `EditorExtension.Table` |
| `Link` | Opens the link dialog | Inline | `EditorExtension.Basic` |
| `Image` | Opens the insert image dialog | Media | `EditorExtension.Image` |
| `Emoji` | Opens the emoji picker at the caret | Inline | `EditorExtension.Emoji` |

Slash items are the names in this table (the block-quote item is named `Blockquote`). Unknown strings are skipped silently. For other actions such as video, audio, code blocks or horizontal lines, add a custom item that calls the matching `commands()` builder (for example `commands().video()`) or opens your own UI.

### Configure items and popup size

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.slashCommandSettingsItems = new string[] {
        "Paragraph", "Heading 1", "Heading 2", "BulletList", "NumberedList",
        "Checklist", "Table", "Image", "Info", "Warning"
    };
}

<ejs-richtexteditorui id="editor" extensions="@(new EditorExtension[] { EditorExtension.Standard })">
    <e-richtexteditorui-slashcommandsettings items="@ViewBag.slashCommandSettingsItems" popupWidth="360px" popupHeight="400px"></e-richtexteditorui-slashcommandsettings>
</ejs-richtexteditorui>
```

To turn slash commands off while keeping `EditorExtension.Standard`, set `items` to an empty array or build the extension list without `EditorExtension.SlashCommand`.

### Custom slash items and ItemSelect

A custom item is an object with these fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Label shown and matched while filtering. |
| `command` | string | yes | Your identifier; read it in `itemSelect` as `args.itemData.command`. |
| `iconCss` | string | yes | Icon classes, e.g. `'e-icons e-signature'` (include `e-icons` for built-in glyphs). |
| `type` | string | yes | Group heading. Reuse `'Basic Block'`, `'Inline'` or `'Media'` to join a built-in group, or use your own. |
| `description` | string | no | Second line under the label. |

`itemSelect` arguments:

| Field | Type | Description |
| --- | --- | --- |
| `itemData` | object | Selected item (`text`, `command`, `iconCss`, `type`, `description`). For built-in items `command` is the item name, e.g. `'Heading 1'`. |
| `item` | `HTMLLIElement` | The list element. |
| `isInteracted` | boolean | `true` for a user selection. |
| `originalEvent` | `MouseEvent`, `KeyboardEvent` or `TouchEvent` | Triggering event. |
| `cancel` | boolean | Set `true` to skip the built-in action. |

Behavior: the editor never runs anything for a custom item; it removes the `/query` text, raises `itemSelect`, and closes the popup. Your handler does the work, typically with `commands()`. For built-in items, `args.cancel = true` stops the default action.

Example: custom slash actions that insert a template.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.slashCommandSettingsItems = new object[] {
        "Paragraph",
        "Heading 1",
        "Heading 2",
        "BulletList",
        "Checklist",
        "Table",
        new {
            text = "Meeting notes",
            command = "meetingNotes",
            iconCss = "e-icons e-notes",
            type = "Templates",
            description = "Insert a meeting notes outline"
        },
        new {
            text = "Signature",
            command = "signature",
            iconCss = "e-icons e-signature",
            type = "Templates",
            description = "Insert your signature"
        },
        new {
            text = "Today's date",
            command = "today",
            iconCss = "e-icons e-day",
            type = "Inline"
        }
    };
}

<ejs-richtexteditorui id="editor" extensions="@(new EditorExtension[] { EditorExtension.Standard })">
    <e-richtexteditorui-slashcommandsettings items="@ViewBag.slashCommandSettingsItems" itemSelect="onSlashCommandSettingsItemSelect"></e-richtexteditorui-slashcommandsettings>
</ejs-richtexteditorui>

<script>
    var MEETING_NOTES =
        '<h2>Meeting notes</h2>' +
        '<p><strong>Date:</strong> </p>' +
        '<h3>Attendees</h3><ul><li></li></ul>' +
        '<h3>Action items</h3><ul><li></li></ul>';

    function onSlashCommandSettingsItemSelect(args) {
        var editor = document.getElementById('editor').ej2_instances[0];
        switch (args.itemData.command) {
        case 'meetingNotes':
            editor.commands().insertContent().content(MEETING_NOTES).apply();
            break;
        case 'signature':
            editor.commands().insertContent().content('<p>Best regards,<br>Alex</p>').apply();
            break;
        case 'today':
            editor.commands().insertContent().content(new Date().toLocaleDateString()).apply();
            break;
        }
    }
</script>
```

Block a built-in item conditionally:

```javascript
function onSlashCommandSettingsItemSelect(args) {
    if (args.itemData.command === 'Image' && !userCanUpload) {
        args.cancel = true;
        alert('You do not have permission to add images.');
    }
}
```

Run a different built-in command from a custom item (for example a code block, which is not a slash item):

```javascript
// custom item: { text: 'Code block', command: 'codeBlock', iconCss: 'e-icons e-code-view', type: 'Basic Block' }
function onSlashCommandSettingsItemSelect(args) {
    var editor = document.getElementById('editor').ej2_instances[0];
    if (args.itemData.command === 'codeBlock') {
        editor.commands().codeBlock().apply(); // needs EditorExtension.CodeBlock
    }
}
```

## Emoji picker

`EditorExtension.Emoji` adds a categorized, searchable emoji palette with a Special characters group (such as ©, ™, §, ¶) and colon-triggered completion. It inserts literal Unicode characters.

### EmojiSettings

Configured with the child tag `<e-richtexteditorui-emojisettings items="..." showRecent="false" itemSelect="fn"></e-richtexteditorui-emojisettings>`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | array of emoji objects | `[]` | Custom emoji. Empty uses the built-in emoji set. Special characters are always appended. |
| `enableSearch` | boolean | `true` | Shows the search box in the picker. |
| `showRecent` | boolean | `true` | Shows and records a Recent group (in memory only, never persisted, max 16). |
| `popupWidth` | string or number | `'380px'` | Picker width. |
| `popupHeight` | string or number | `'400px'` | Picker height. |
| `itemSelect` | event (JS function name) | - | Raised before an emoji is inserted. |

Emoji item fields used by the editor:

| Field | Type | Description |
| --- | --- | --- |
| `value` | string | Character(s) inserted. Items need a non-empty `value`. |
| `name` | string | Display name, used by search and colon completion. |
| `keywords` | string array | Extra search terms. |
| `groupBy` | string | Category; items without one go into `'Other'`. |

`itemSelect` arguments: `item` (the emoji item) and `cancel` (boolean). Cancelling keeps the picker or colon popup open and does not record the item in Recent.

### Toolbar, slash and colon entry points

1. Toolbar: add `"EmojiPicker"` to the `toolbarSettings` items.
2. Slash: keep `'Emoji'` in the `slashCommandSettings` `items` (requires `EditorExtension.SlashCommand` as well). The `/` text is removed and the picker opens at the caret.
3. Colon: type `:` at the start of a block or after a space, then part of a name (`:smile`). Arrow keys move, Enter inserts, Esc/Space/Tab dismisses and keeps the typed text. Colons inside words, times, URLs and email addresses do not trigger it. Colon completion is active whenever `EditorExtension.Emoji` is loaded.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "EmojiPicker" };
}

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Emoji, EditorExtension.SlashCommand })">
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
</ejs-richtexteditorui>
```

### Custom emoji set and ItemSelect

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.emojiSettingsItems = new object[] {
        new { value = "👍", name = "Thumbs up", keywords = new string[] { "approve", "ok" }, groupBy = "Reactions" },
        new { value = "❤️", name = "Heart", keywords = new string[] { "love" }, groupBy = "Reactions" },
        new { value = "✅", name = "Done", keywords = new string[] { "check", "complete" }, groupBy = "Status" },
        new { value = "⏳", name = "In progress", keywords = new string[] { "wait", "pending" }, groupBy = "Status" }
    };
    ViewBag.toolbarSettingsItems = new string[] { "Bold", "Italic", "|", "EmojiPicker" };
}

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Emoji })">
    <e-richtexteditorui-emojisettings items="@ViewBag.emojiSettingsItems" showRecent="false" popupWidth="320px" popupHeight="300px" itemSelect="onEmojiSettingsItemSelect"></e-richtexteditorui-emojisettings>
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
</ejs-richtexteditorui>

<script>
    function onEmojiSettingsItemSelect(args) {
        if (args.item.value === '👎') {
            args.cancel = true; // block an emoji
        }
    }
</script>
```

To insert an emoji programmatically, use `editor.commands().insertContent().content('🎉').apply()`.

## Mentions

Typing the mention character opens a suggestion list. Picking a person inserts an atomic mention that stores the person's id and a snapshot of the label. The application supplies the people; the editor takes them only from `mentionSettings`.

### MentionSettings

Configured with the child tag `<e-richtexteditorui-mentionsettings dataSource="..." fields="..."></e-richtexteditorui-mentionsettings>`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `mentionChar` | string | `'@'` | Character that opens the popup and is shown before the label. One character per editor. |
| `dataSource` | array of objects | `[]` | People (or other entities) that can be mentioned. Can be replaced at runtime. |
| `fields` | object `{ text, value, kind, iconCss, groupBy, avatarUrl, color }` | `{ text: 'text', value: 'value' }` | Field mapping (see below). |
| `itemTemplate` | string | `null` | Template string for each suggestion. Display only. |
| `noRecordsTemplate` | string | `null` | Template when nothing matches (defaults to localized text). |
| `popupWidth` | string or number | `'300px'` | Popup width. |
| `popupHeight` | string or number | `'300px'` | Popup height. |
| `minLength` | number | `0` | Characters after the trigger before searching. |
| `suggestionCount` | number | `25` | Maximum suggestions. |
| `allowSpaces` | boolean | `true` | Allow spaces in the query (full names). |
| `filterType` | `'Contains'`, `'StartsWith'` or `'EndsWith'` | `'Contains'` | Local matching against `fields.text` (case-insensitive). |
| `filteringDelay` | number | `300` | Debounce in ms before `filtering` fires. |
| `pastePolicy` | `'text'` or `'trusted'` | `'text'` | `'text'`: mentions pasted from other sources become plain text (copies within this editor keep structure). `'trusted'`: keep pasted mentions. |
| `unavailableIds` | string array | `[]` | Ids of deleted or deactivated people; their mentions keep the stored label and get the `e-mention-unavailable` class. |
| `filtering` | event (JS function name) | - | Remote search. When it is not handled, `dataSource` is filtered locally. |
| `mentionSelecting` | event (JS function name) | - | Before insertion; can change `id`/`label`/`kind` or cancel. |
| `mentionInserted` | event (JS function name) | - | After the local user inserted a mention from the popup. |
| `mentionClick` | event (JS function name) | - | A mention in the content is clicked or activated with Enter. |

### Local data source and fields

| `fields` key | Used for |
| --- | --- |
| `text` | Label stored in the mention and matched by filtering. |
| `value` | Id stored in the mention. |
| `kind` | Optional mention kind stored with the mention (default `'user'`). |
| `iconCss`, `groupBy` | Popup display only (icon, group headers). |
| `avatarUrl`, `color` | Person avatar and color read by other features (e.g. Track Changes); default keys `avatarUrl` and `color`; not shown in the popup. |

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.mentionSettingsDataSource = new object[] {
        new { id = "u1", name = "Selma Rose", email = "selma@example.com", team = "Design" },
        new { id = "u2", name = "Maria Garcia", email = "maria@example.com", team = "Engineering" },
        new { id = "u3", name = "Robert Chen", email = "robert@example.com", team = "Engineering" }
    };
    ViewBag.mentionSettingsFields = new { text = "name", value = "id", groupBy = "team" };
}

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Mention })">
    <e-richtexteditorui-mentionsettings dataSource="@ViewBag.mentionSettingsDataSource" fields="@ViewBag.mentionSettingsFields" filterType="StartsWith" suggestionCount="10"></e-richtexteditorui-mentionsettings>
</ejs-richtexteditorui>
```

Update people at runtime by assigning a new `dataSource` through the client instance (`editor.mentionSettings.dataSource = [...]`).

### Templates

`itemTemplate` and `noRecordsTemplate` are template strings. Use `${field}` placeholders for data-source fields.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.mentionSettingsDataSource = new object[] {
        new { id = "u1", name = "Selma Rose", email = "selma@example.com" },
        new { id = "u2", name = "Maria Garcia", email = "maria@example.com" },
        new { id = "u3", name = "Robert Chen", email = "robert@example.com" }
    };
    ViewBag.mentionSettingsFields = new { text = "name", value = "id" };
    ViewBag.mentionSettingsItemTemplate = "<div class=\"mention-item\"><span class=\"name\">${name}</span><span class=\"email\">${email}</span></div>";
    ViewBag.mentionSettingsNoRecordsTemplate = "<span>No matching team members</span>";
}

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Mention })">
    <e-richtexteditorui-mentionsettings dataSource="@ViewBag.mentionSettingsDataSource" fields="@ViewBag.mentionSettingsFields" itemTemplate="@ViewBag.mentionSettingsItemTemplate" noRecordsTemplate="@ViewBag.mentionSettingsNoRecordsTemplate"></e-richtexteditorui-mentionsettings>
</ejs-richtexteditorui>
```

Only the id, label and kind are stored in the document; nothing from the template is stored.

### Remote search with filtering

`filtering` arguments: `text` (query after the trigger), `signal` (`AbortSignal` or `null`, aborted when a newer query supersedes this one), `updateData(items)` (supply matches; ignored if the query is stale), `cancel` (keep current suggestions).

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.mentionSettingsFields = new { text = "name", value = "id" };
}

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Mention })">
    <e-richtexteditorui-mentionsettings fields="@ViewBag.mentionSettingsFields" minLength="1" filteringDelay="250" filtering="onMentionSettingsFiltering"></e-richtexteditorui-mentionsettings>
</ejs-richtexteditorui>

<script>
    function onMentionSettingsFiltering(args) {
        fetch('/api/users?search=' + encodeURIComponent(args.text), { signal: args.signal || undefined })
            .then(function (response) { return response.json(); })
            .then(function (users) { return args.updateData(users); })
            .catch(function () { /* aborted or failed: ignore */ });
    }
</script>
```

Authenticate the endpoint on the server (cookie or anti-forgery based session); do not place tokens in the view.

### Mention events

| Event | Raised | Arguments |
| --- | --- | --- |
| `filtering` | Query changes (debounced by `filteringDelay`) | `text`, `signal`, `updateData`, `cancel` |
| `mentionSelecting` | A suggestion is picked, before insertion | `itemData`, `id`, `label` (without the trigger char), `kind`, `cancel` |
| `mentionInserted` | After the local user inserted from the popup; not raised for load, paste, undo/redo or remote changes | `id`, `label`, `kind`, `origin` (always `'user'`) |
| `mentionClick` | A mention is clicked or activated with Enter | `id`, `label`, `kind`, `element` (for positioning a card), `originalEvent` |

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.mentionSettingsDataSource = new object[] {
        new { id = "u1", name = "Selma Rose", active = true },
        new { id = "u2", name = "Maria Garcia", active = false }
    };
    ViewBag.mentionSettingsFields = new { text = "name", value = "id" };
    ViewBag.mentionSettingsUnavailableIds = new string[] { "u2" };
}

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Mention })">
    <e-richtexteditorui-mentionsettings dataSource="@ViewBag.mentionSettingsDataSource" fields="@ViewBag.mentionSettingsFields" unavailableIds="@ViewBag.mentionSettingsUnavailableIds" mentionSelecting="onMentionSelecting" mentionInserted="onMentionInserted" mentionClick="onMentionClick"></e-richtexteditorui-mentionsettings>
</ejs-richtexteditorui>

<div id="profileCard" style="position: absolute; display: none;"></div>

<script>
    function onMentionSelecting(args) {
        if (args.itemData.active === false) {
            args.cancel = true; // do not allow mentioning inactive people
        }
    }

    function onMentionInserted(args) {
        console.log('UI hint only: mentioned', args.label, args.id);
    }

    function onMentionClick(args) {
        var rect = args.element.getBoundingClientRect();
        var card = document.getElementById('profileCard');
        card.textContent = 'Profile of ' + args.id;
        card.style.top = (rect.bottom + window.scrollY) + 'px';
        card.style.left = (rect.left + window.scrollX) + 'px';
        card.style.display = 'block';
        card.onclick = function () { card.style.display = 'none'; };
    }
</script>
```

### How mentions are stored

A mention is one atomic inline node holding `id`, `label` and (when not `'user'`) `kind`. In the rendered content it is an element with class `e-mention-node` and attributes `data-mention-id` and `data-mention-kind`, showing `mentionChar + label`. To notify people, parse the mention ids from the saved document on the server, check permissions and de-duplicate there. `mentionInserted` is a UI hint only (it is not raised for paste, undo/redo or collaboration).

`mentionChar` is a single string and each editor has one mention popup. See the use cases below for ways to mix several entity types.

## Common use cases

1. User tagging in comments: `EditorExtension.Mention` + `dataSource` of workspace members, `fields` `{ text = "name", value = "id" }`, `itemTemplate` with avatar and email, server-side notification from saved ids.
2. Tagging tickets with `#`: set `mentionChar="#"` and a `kind` field so stored mentions are marked as tickets.

   ```cshtml
@{
    ViewBag.ticketMentions = new object[] {
           new { key = "T-101", title = "T-101 Login fails on Safari", type = "ticket" },
           new { key = "T-142", title = "T-142 Export PDF margins", type = "ticket" }
       };
       ViewBag.ticketFields = new { text = "title", value = "key", kind = "type" };
}

   <ejs-richtexteditorui id="editor"
       extensions="@(new EditorExtension[] { EditorExtension.Basic, EditorExtension.Mention })">
       <e-richtexteditorui-mentionsettings mentionChar="#" dataSource="@ViewBag.ticketMentions" fields="@ViewBag.ticketFields" allowSpaces="false" mentionClick="onTicketClick"></e-richtexteditorui-mentionsettings>
   </ejs-richtexteditorui>

   <script>
       function onTicketClick(args) {
           window.open('/tickets/' + encodeURIComponent(args.id), '_blank');
       }
   </script>
   ```

   

   To offer people and tickets together, use (a) one source that mixes people and tickets with a `kind` field and `groupBy` for headers; or (b) a custom slash item "Link ticket" that opens your own picker and inserts a link via `commands().insertContent()`.
3. Large directory: `filtering` with `fetch(..., { signal: args.signal })` and `args.updateData(...)`; set `minLength` to `1` or `2`.
4. Deactivated users: keep their ids in `unavailableIds`; existing mentions remain but render as unavailable.
5. Custom slash action that inserts a template: custom slash item + `itemSelect` calling `commands().insertContent().content(html).apply()` (see above).
6. Restrict block types in a simple editor: `slashCommandSettings` items `new string[] { "Paragraph", "BulletList", "NumberedList" }`.
7. Team reactions palette: `emojiSettings` `items` with a small curated list, `showRecent="false"`, `EmojiPicker` on the toolbar.
8. Block an emoji or a slash item: `args.cancel = true` in the `emojiSettings` or `slashCommandSettings` `itemSelect` handler.

## Pitfalls and troubleshooting

- Nothing happens on `/`, `:` or `@`: the extension is not loaded (`EditorExtension.Basic` has none of them). Add `EditorExtension.SlashCommand`, `EditorExtension.Emoji`, `EditorExtension.Mention`, or use `EditorExtension.Standard`.
- A slash item is missing: its owning extension is not loaded (for example `Table` needs `EditorExtension.Table`, `Checklist` needs `EditorExtension.Checklist`), or the name is not one of the built-in slash items listed above.
- Custom slash item does nothing: the editor never executes custom items; handle `args.itemData.command` in `itemSelect`.
- The `/` text is already removed when `itemSelect` runs for a custom item, and the caret is where the `/` was, so `insertContent` lands in the right place.
- Choose a `mentionChar` other than `/` or `:`; those belong to slash commands and emoji completion.
- The mention trigger needs a space or line start before it; `name@company` does not open the popup.
- `itemTemplate` / `noRecordsTemplate` are plain strings with `${field}` placeholders.
- Event handlers are referenced by function name: declare them as global functions in a `<script>` block (for example `function onMentionClick(args) { ... }`).
- Changing `fields`, `itemTemplate`, `mentionChar`, `minLength`, `suggestionCount`, `allowSpaces` or `filterType` at runtime rebuilds the popup; set them once where possible.
- Notify mentioned people from the server after save, using the ids in the saved content.
- Emoji Recent history is in memory only and resets on reload.
- Use `beforeCommandExecute` / `commandExecuted` on the component to observe commands triggered from slash items and the emoji picker.
