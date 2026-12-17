# Popup Configuration

The Emoji Picker shows its palette in a popup that opens below the button. This guide explains how to size the popup, open it from your own element, and control focus.

## Popup size

`PopupWidth` (`popupWidth` attribute) and `PopupHeight` (`popupHeight` attribute) set the popup size. The value can be a number of pixels or a string with a CSS unit, such as `320px`. The default value `auto` uses the size from the theme.

```cshtml
@page
@model IndexModel

<div class='wrap'>
    <h4>Choose an emoji</h4>
    <ejs-emojipicker id="element" popupWidth="320px" popupHeight="360px"></ejs-emojipicker>
</div>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

When the popup is too narrow for all the category buttons, the category toolbar scrolls.

## Open the popup from a custom trigger

By default, the control renders a button that opens and closes the popup. To use your own element:

- Set `showButton` to `false`, so the built-in button is not rendered.
- Set `relateTo` to the element, or to a CSS selector for it. The popup is positioned relative to it.
- Call `toggle()`, `show()` or `hide()` from your element.

```cshtml
@page
@model IndexModel

<div class='wrap'>
    <h4>Add an emoji</h4>
    <button id="trigger" class="e-btn">Open emoji list</button>
    <ejs-emojipicker id="element" showButton="false" relateTo="#trigger"></ejs-emojipicker>
</div>

<script>
    document.getElementById('trigger').addEventListener('click', function () {
        document.getElementById('element').ej2_instances[0].toggle();
    });
</script>

<style>
    .wrap {
        margin: 0 auto;
        width: 300px;
        text-align: center;
    }
</style>
```

A click on the `relateTo` element does not count as an outside click. The custom trigger can therefore toggle the popup.

## Focus when the popup closes

By default, the focus moves back to the Emoji Picker when the popup closes. Set `focusOnClose` to `false` to keep the focus where it is.

## When the popup closes

The popup closes in these cases:

- An item is selected, unless the `select` event is canceled.
- The Esc key is pressed.
- The user clicks outside the popup and the Emoji Picker.
- The button is clicked again, or `hide()` or `toggle()` is called.

The `beforeOpen` and `beforeClose` events can be canceled. See [events.md](events.md).

## See also

- [Methods](methods.md)
- [Events](events.md)
