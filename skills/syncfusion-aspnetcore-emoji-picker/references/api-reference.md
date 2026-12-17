# API Reference for the ASP.NET Core Emoji Picker

All properties, item fields, event argument interfaces and CSS classes of the Emoji Picker tag helper in one place. Events and methods are described in [events.md](events.md) and [methods.md](methods.md).

## Table of Contents

- [Tag helper properties](#tag-helper-properties)
- [Items and emoji item fields](#items-and-emoji-item-fields)
- [Event argument interfaces](#event-argument-interfaces)
- [Types](#types)
- [CSS classes](#css-classes)

## Tag helper properties

Each property is an attribute of `<ejs-emojipicker>`. Use the camelCase name shown in the first column.

| Attribute | Type | Default | Description |
|---|---|---|---|
| `items` | item list (`<e-emojipicker-items>`) | Empty. The built-in emoji set is used. | Custom items. See [Items and emoji item fields](#items-and-emoji-item-fields). |
| `enableSearch` | `bool` | `true` | Shows the search box in the popup. |
| `showRecent` | `bool` | `true` | Shows the Recently Used category. |
| `enablePersistence` | `bool` | `false` | Keeps recent items in local storage, keyed by the `id` of the element. The docs say the recent items are lost on reload by default. |
| `popupWidth` | `string` | `auto` | Width of the popup, such as `320px`. The docs also allow a number of pixels. |
| `popupHeight` | `string` | `auto` | Height of the popup, such as `360px`. The docs also allow a number of pixels. |
| `showButton` | `bool` | `true` | Renders the built-in button. |
| `relateTo` | `string` | Not set | CSS selector of the element that the popup is positioned against, such as `#trigger`. |
| `focusOnClose` | `bool` | `true` | Moves the focus back to the Emoji Picker when the popup closes. |
| `iconCss` | `string` | `e-icons e-emoji` | CSS classes of the button icon. |
| `cssClass` | `string` | Empty | CSS classes added to the button and the popup. |
| `disabled` | `bool` | `false` | Disables the Emoji Picker. |
| `itemTemplate` | `string` | Not set | Template string, or the CSS selector of a template element, for each item. See [item-template.md](item-template.md). |
| `locale` | `string` | Inherited from the base component. The docs do not state a value. | Culture of the localized texts, such as `de-DE`. See [localization.md](localization.md). |
| `enableRtl` | `bool` | `false` | Right-to-left layout. |

## Items and emoji item fields

Add items with `<e-emojipicker-items>` and one `<e-emojipicker-item>` for each item. The docs show `value`, `name` and `groupBy` in the tag helper samples. The `keywords` field is set in the HTML helper builder for MVC. The `keywords` attribute on the tag helper is not confirmed in the docs.

| Field | Type | Tag helper | Description |
|---|---|---|---|
| `value` | `string` | `value` | The emoji or character that is shown and inserted. |
| `name` | `string` | `name` | The name used as the tooltip, accessible name and search text. |
| `keywords` | `string[]` | Not confirmed | More search words. |
| `groupBy` | `string` | `groupBy` | The category name. Items without it are shown in a flat grid, or under **Other** when some items have a category. |

```cshtml
@page
@model IndexModel

<ejs-emojipicker id="element">
    <e-emojipicker-items>
        <e-emojipicker-item value="🍕" name="Pizza" groupBy="Food & Drink"></e-emojipicker-item>
        <e-emojipicker-item value="☕" name="Coffee" groupBy="Work"></e-emojipicker-item>
    </e-emojipicker-items>
</ejs-emojipicker>
```

## Event argument interfaces

These interfaces describe the JavaScript objects that the events receive. They are the same in every platform.

| Interface | Fields |
|---|---|
| `EmojiSelectEventArgs` | `item: EmojiPickerItemModel`, `element: HTMLElement`, `source: EmojiSelectSource`, `event?: Event`, `cancel?: boolean` |
| `EmojiPickerBeforeOpenCloseEventArgs` | `element: HTMLElement`, `event: Event`, `cancel?: boolean` |
| `EmojiPickerOpenCloseEventArgs` | `element: HTMLElement` |
| `EmojiSearchEventArgs` | `query: string`, `items: EmojiPickerItemModel[]` |

## Types

| Type | Values |
|---|---|
| `EmojiSelectSource` | `'Category'`, `'Recent'`, `'Search'` |

## CSS classes

| CSS class | Element |
|---|---|
| `e-emoji-picker` | The Emoji Picker button. |
| `e-emoji-picker-popup` | The popup. |
| `e-emoji-picker-header` | The header that contains the search box. |
| `e-emoji-picker-search` | The search box. |
| `e-emoji-picker-toolbar` | The category toolbar. |
| `e-emoji-picker-category` | A category button in the toolbar. |
| `e-emoji-picker-content` | The scrollable area of the palette. |
| `e-emoji-picker-grid` | The grid of items. |
| `e-emoji-picker-item` | An item in the grid. |
| `e-emoji-picker-selected` | The last selected item. |
| `e-emoji-picker-no-result` | The message shown when the search finds no items. |
| `e-emoji-picker-footer` | The footer that shows the focused item and the Esc to close hint. |
