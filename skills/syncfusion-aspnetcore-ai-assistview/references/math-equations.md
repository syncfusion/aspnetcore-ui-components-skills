# Math Equations in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Supported Syntax](#supported-syntax)
- [Loading KaTeX](#loading-katex)
- [Configuration Example](#configuration-example)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

The AI AssistView renders LaTeX in responses as math equations using KaTeX. The UG page is **Math equations**. Rendering is part of the response; no switch turns it on or off.

## Supported Syntax

| Form | Syntax |
|------|--------|
| Inline math | `\(...\)` or `$...$` |
| Block math | Between `$$` lines, or between `\[` and `\]` lines |

The `$...$` form follows a currency-safe rule, so that amounts such as prices are not treated as math. While a block is still streaming, a typesetting placeholder is shown until the block is complete.

## Loading KaTeX

`libraryLoaders` specifies how KaTeX is loaded. Set `libraryLoaders.katex` to a function that returns a promise resolving to KaTeX. The default value is `null`; in that case KaTeX is loaded by AMD `require` or taken from the global object.

If the library fails to load, the `assistEvent` event reports a `renderError` with the library name, and the TeX stays readable as code with a note that it is not typeset.

## Configuration Example

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView"
                      promptRequest="onPromptRequest"
                      assistEvent="onAssistEvent"
                      created="onCreated">
    </ejs-aiassistview>
</div>

<script src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
        assistObj.libraryLoaders = { katex: loadKatex };
    }
    function loadKatex() {
        return Promise.resolve(window.katex);
    }
    function onAssistEvent(args) {
        if (args.eventName === 'renderError') {
            console.warn('Library failed to load:', args.payload);
        }
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('The area of a circle is $A = \\pi r^2$.\n\n$$E = mc^2$$');
        }, 2000);
    }
</script>
```

The loader can also load KaTeX from a bundle your application ships; it only has to return a promise that resolves to the KaTeX object.

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `libraryLoaders.katex` | Property (function) | `() => Promise<KatexLike>` | `null` | Loads KaTeX. `null` uses AMD `require` or the global object. |
| `assistEvent` | Event | `EmitType<AssistEventArgs>` | - | Reports `renderError` with the library name when KaTeX fails to load. |

## Default Behavior

- Math in responses is typeset when KaTeX is available.
- While a block streams, a placeholder is shown.

## Edge Cases and Restrictions

- Dollar signs in ordinary text, such as prices, are not treated as math.
- If KaTeX cannot be loaded, the TeX is shown as code with a note.

## Best Practices

- Load KaTeX from a version you control, and pin the version in the loader URL.
- Listen to `assistEvent` in development to catch a loader that failed.

## Limitations

- Math is rendered only when a `katex` loader is set in `libraryLoaders`; the EJ2 source declares no other math setting.
- The UG shows a CDN loader in its sample; the source uses AMD `require` or the global when `libraryLoaders.katex` is `null`.
