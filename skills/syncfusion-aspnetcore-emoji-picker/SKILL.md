---
name: syncfusion-aspnetcore-emoji-picker
description: "Implements the Syncfusion ASP.NET Core Emoji Picker (ejs-emojipicker tag helper) in Razor Pages and MVC views. Use this skill for the emoji palette popup, custom items and categories, search, recent emojis with persistence, popup size and custom triggers, icon and CSS styling, disabled state, accessibility, and handling the select, search and popup events."
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
  category: "Inputs"
---

# Implementing the Syncfusion ASP.NET Core Emoji Picker

The Syncfusion ASP.NET Core Emoji Picker (`<ejs-emojipicker>`) renders a button. Selecting the button opens a popup with a palette of emojis. The user selects an emoji, and the popup closes. The control can also show your own items, such as quick reactions or special characters.

## When to Use This Skill

- Adding an emoji palette to an ASP.NET Core Razor Pages or MVC view
- Showing custom items or categories instead of the built-in emoji set
- Showing a flat grid of quick reactions
- Turning search on or off, or changing the search box
- Keeping recent emojis across page loads
- Changing the popup size or opening the popup from your own button
- Changing the button icon, adding CSS classes, or disabling the control
- Handling the `select`, `search`, `open` and `close` events
- Calling `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent` or `destroy` from JavaScript
- Making the control accessible and right-to-left ready

## Documentation and Navigation Guide

### Getting Started
**Read:** [references/getting-started.md](references/getting-started.md)
- NuGet packages for ASP.NET Core
- Tag helper registration in `_ViewImports.cshtml`
- Theme stylesheet, script and script manager in `_Layout.cshtml`
- Basic `<ejs-emojipicker>` on a page

### Appearance
**Read:** [references/appearance.md](references/appearance.md)
- Custom button icon with `IconCss`
- Extra CSS classes with `CssClass`
- Disabled state with `Disabled`
- Theme and CSS class names for styling

### Emoji Items and Categories
**Read:** [references/emoji-items.md](references/emoji-items.md)
- Built-in emoji set and its categories
- Custom items with `value`, `name`, `groupBy` and `keywords`
- Flat grid without categories

### Search
**Read:** [references/search.md](references/search.md)
- Search box with `EnableSearch`
- How items are matched
- Keyboard use in the search box
- Disabling search

### Popup
**Read:** [references/popup.md](references/popup.md)
- Popup size with `PopupWidth` and `PopupHeight`
- Custom trigger with `ShowButton` and `RelateTo`
- Focus on close with `FocusOnClose`
- When the popup opens and closes

### Recent Emojis
**Read:** [references/recent-emojis.md](references/recent-emojis.md)
- Recent category with `ShowRecent`
- Persistence with `EnablePersistence`
- Adding items with `recordRecent`

### Accessibility
**Read:** [references/accessibility.md](references/accessibility.md)
- WAI-ARIA roles and attributes
- Keyboard interaction for the button, popup and grid
- Announcing the selected emoji
- Right-to-left support with `EnableRtl`

### Events
**Read:** [references/events.md](references/events.md)
- Event list: `created`, `beforeOpen`, `open`, `beforeClose`, `close`, `select`, `search`, `destroyed`
- Event arguments and cancelling `beforeOpen`, `beforeClose` and `select`

### Methods
**Read:** [references/methods.md](references/methods.md)
- Client-side methods: `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, `destroy`
- Getting the instance with `ej2_instances[0]`

### Editor Integration
**Read:** [references/insert-emoji.md](references/insert-emoji.md)
- Inserting the selected emoji at the caret of a text area
- Keeping focus in the text area with `focusOnClose` and the `close` event

### Globalization
**Read:** [references/localization.md](references/localization.md)
- Translated texts with `locale` and `ej.base.L10n.load`
- Right-to-left layout with `enableRtl`

### Item Template
**Read:** [references/item-template.md](references/item-template.md)
- Custom item rendering with `itemTemplate`

### API Reference
**Read:** [references/api-reference.md](references/api-reference.md)
- Every property, item field, event argument interface and CSS class in one table

## Quick Start

1. Install the packages. See [references/getting-started.md](references/getting-started.md).

```text
Install-Package Syncfusion.AspNetCore.EmojiPicker
Install-Package Syncfusion.AspNetCore.Themes
```

2. Register the tag helpers in `Pages/_ViewImports.cshtml`:

```cshtml
@addTagHelper *, Syncfusion.AspNetCore.Base
@addTagHelper *, Syncfusion.AspNetCore.EmojiPicker
```

3. Add the theme, the script and the script manager to `Pages/Shared/_Layout.cshtml`. See [references/getting-started.md](references/getting-started.md).

4. Add the control to a page:

```cshtml
@page
@model IndexModel

<ejs-emojipicker id="element"></ejs-emojipicker>
```

## Common Patterns

### Custom items grouped into categories

```cshtml
@page
@model IndexModel

<div class='wrap'>
    <h4>Choose an item</h4>
    <ejs-emojipicker id="element">
        <e-emojipicker-items>
            <e-emojipicker-item value="🍕" name="Pizza" groupBy="Food & Drink"></e-emojipicker-item>
            <e-emojipicker-item value="🍣" name="Sushi" groupBy="Food & Drink"></e-emojipicker-item>
            <e-emojipicker-item value="🚀" name="Rocket" groupBy="Travel & Places"></e-emojipicker-item>
            <e-emojipicker-item value="💼" name="Briefcase" groupBy="Work"></e-emojipicker-item>
            <e-emojipicker-item value="☕" name="Coffee" groupBy="Work"></e-emojipicker-item>
        </e-emojipicker-items>
    </ejs-emojipicker>
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

### Search, recent emojis and events

```cshtml
@page
@model IndexModel

<div class='wrap'>
    <h4>Choose an emoji</h4>
    <ejs-emojipicker id="element" enablePersistence="true" showRecent="true" select="onSelect" search="onSearch"></ejs-emojipicker>
</div>

<script>
    function onSelect(args) {
        console.log('select', args.item.value, args.item.name);
    }

    function onSearch(args) {
        console.log('search', args.query);
    }
</script>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

## Key Properties

| Property (tag helper attribute) | Type | Purpose |
|---|---|---|
| `items` (`e-emojipicker-items`) | list of items | Custom items. Each item has `value`, `name`, `keywords` and `groupBy`. |
| `enableSearch` | bool | Shows or hides the search box. Default is `true`. |
| `showRecent` | bool | Shows or hides the recently used category. |
| `enablePersistence` | bool | Keeps recent items in local storage. |
| `popupWidth` | string or number | Popup width, such as `320px`. |
| `popupHeight` | string or number | Popup height, such as `360px`. |
| `showButton` | bool | Shows or hides the built-in button. |
| `relateTo` | string | Element or CSS selector that the popup is positioned to. |
| `focusOnClose` | bool | Moves the focus back to the control when the popup closes. |
| `iconCss` | string | CSS classes of the button icon. Default is `e-icons e-emoji`. |
| `cssClass` | string | Extra CSS classes added to the button and the popup. |
| `disabled` | bool | Disables the control. |
| `itemTemplate` | string | Template string or CSS selector for each item. See [references/item-template.md](references/item-template.md). |
| `locale` | string | Culture of the localized texts, such as `de-DE`. See [references/localization.md](references/localization.md). |
| `enableRtl` | bool | Right-to-left layout. |

## Key Events

| Event | Arguments | When it triggers |
|---|---|---|
| `created` | `Event` | The control is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Before the popup opens. Set `cancel` to `true` to stop it. |
| `open` | `EmojiPickerOpenCloseEventArgs` | After the popup opens. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Before the popup closes. Set `cancel` to `true` to stop it. |
| `close` | `EmojiPickerOpenCloseEventArgs` | After the popup closes. |
| `select` | `EmojiSelectEventArgs` | An item is selected. Set `cancel` to `true` to keep the popup open. |
| `search` | `EmojiSearchEventArgs` | The search text changes. |
| `destroyed` | `Event` | The control is destroyed. |

## Key Methods

| Method | Purpose |
|---|---|
| `show()` | Opens the popup. |
| `hide()` | Closes the popup. |
| `toggle()` | Opens the popup when closed, and closes it when open. |
| `isOpen()` | Returns `true` when the popup is open. |
| `focusIn()` | Sets the focus to the control. |
| `recordRecent(item)` | Adds an item with a `value` string to the recent emojis. |
| `destroy()` | Removes the control and its popup. |

Get the instance from the element with `document.getElementById('element').ej2_instances[0]`.

## Common Use Cases

- **Reaction bar:** use a flat grid of quick reactions. See [references/emoji-items.md](references/emoji-items.md).
- **Message composer:** insert the selected emoji into a text box in the `select` event, and call `recordRecent` when the emoji is inserted by another action. See [references/events.md](references/events.md) and [references/recent-emojis.md](references/recent-emojis.md).
- **Special character picker:** use any character as the `value` of an item. See [references/emoji-items.md](references/emoji-items.md).
- **Own trigger button:** hide the built-in button and call `toggle()` from your button. See [references/popup.md](references/popup.md).
- **Accessible picker:** announce the selected emoji in a live region. See [references/accessibility.md](references/accessibility.md).
