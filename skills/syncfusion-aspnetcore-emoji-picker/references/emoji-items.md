# Emoji Items and Categories

The Emoji Picker uses its built-in emoji set when no items are set. Set the `items` property to show your own items. In the tag helper, use `<e-emojipicker-items>` with one `<e-emojipicker-item>` for each item.

## Built-in emoji set

The built-in items are grouped into these categories:

- Smiley's & People
- Animals & Nature
- Food & Drink
- Activities
- Travel & Places
- Objects
- Symbols

The category toolbar at the top of the popup has one button for each category. Selecting a button scrolls the palette to that category.

## Item fields

| Field (attribute) | Type | Description |
|---|---|---|
| `value` | string | The emoji or character that is shown and returned when the item is selected. |
| `name` | string | The item name. It is used as the tooltip, the accessible name, and the search text. |
| `keywords` | string array | More words used by the search. The tag helper does not set this field in the samples; use the HTML helper item builder for it. |
| `groupBy` | string | The category the item belongs to. |

Items with the same `groupBy` value are shown together. Categories appear in the order in which they first appear in the list.

## Custom items grouped into categories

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

When `groupBy` matches the name of a built-in category, such as `Food & Drink`, the category uses the built-in icon. Otherwise, the default emoji icon is used. Items without a `groupBy` value are shown in a localized **Other** category when some items do have one.

## Flat grid without categories

When no item has a `groupBy` value, the items are shown in one grid. The category toolbar is not shown. Use a flat grid for a short list of quick reactions.

```cshtml
@page
@model IndexModel

<div class='wrap'>
    <h4>Quick reactions</h4>
    <ejs-emojipicker id="element">
        <e-emojipicker-items>
            <e-emojipicker-item value="👍" name="Thumbs up"></e-emojipicker-item>
            <e-emojipicker-item value="👎" name="Thumbs down"></e-emojipicker-item>
            <e-emojipicker-item value="❤️" name="Red heart"></e-emojipicker-item>
            <e-emojipicker-item value="😂" name="Face with tears of joy"></e-emojipicker-item>
            <e-emojipicker-item value="😮" name="Face with open mouth"></e-emojipicker-item>
            <e-emojipicker-item value="😢" name="Crying face"></e-emojipicker-item>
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

## Special characters

An item is not limited to emojis. Any character, such as a currency symbol or an arrow, can be the `value` of an item. The Emoji Picker can then work as a special character picker.

## See also

- [Search](search.md)
- [Recent emojis](recent-emojis.md)
- [Events](events.md)
