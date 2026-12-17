# Sources and Citations in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Adding Sources](#adding-sources)
- [Citation Markers](#citation-markers)
- [Showing or Hiding Citations](#showing-or-hiding-citations)
- [Opening Sources](#opening-sources)
- [Link Confirmation](#link-confirmation)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

The AI AssistView can show the sources a response is based on and turn numbered references in the response text into citation markers. The UG page is **Sources and citations**.

## Adding Sources

Pass `sources` in the details object of the `addPromptResponse` method, or set it on a prompt item. Each source has:

| Field | Required | Description |
|-------|----------|-------------|
| `title` | Yes | Title of the source. |
| `url` | Yes | Link to the source. |
| `domain` | Yes | Domain shown on the source card. |
| `snippet` | No | Short excerpt shown on the source card. |
| `index` | No | The number used by `[n]` markers. |

```razor
@using Syncfusion.EJ2.InteractiveChat;

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <ejs-aiassistview id="aiAssistView" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
</div>

<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('Syncfusion supports ASP.NET Core [1] and ASP.NET MVC [2].', true, {
                sources: [
                    { title: 'ASP.NET Core docs', url: 'https://learn.microsoft.com/aspnet/core', domain: 'learn.microsoft.com', snippet: 'Overview of ASP.NET Core.', index: 1 },
                    { title: 'ASP.NET MVC docs', url: 'https://learn.microsoft.com/aspnet/mvc', domain: 'learn.microsoft.com', index: 2 }
                ]
            });
        }, 2000);
    }
</script>
```

## Citation Markers

When the response text contains `[n]`, the marker becomes a citation chip if a source matches it. The number `n` is the source `index`; when `index` is not set, it is the 1-based position of the source in `sources`. Hover over a chip or click it to open the source preview.

## Showing or Hiding Citations

`showCitations` (default `true`) specifies whether `[n]` references render as citation chips. When it is `false`, the `[n]` text stays as written.

```razor
<ejs-aiassistview id="aiAssistView" showCitations="true" promptRequest="onPromptRequest" created="onCreated"></ejs-aiassistview>
```

## Opening Sources

Clicking a citation chip opens the sources panel, which lists every source of the response and highlights the one that was clicked. Hovering over a chip shows a source card with the domain, title, snippet and a **Copy link** button. A title is a link only when the `url` of the source is a safe URL, and it opens in a new tab.

## Link Confirmation

When a link in the sources panel is opened, `confirmExternalLinks` (default `true`) decides whether the user is asked to confirm before the site opens in a new tab. A link whose domain is listed in `trustedLinkDomains` opens without the confirmation.

```razor
<ejs-aiassistview id="aiAssistView"
                  confirmExternalLinks="true"
                  trustedLinkDomains="@trustedDomains"
                  promptRequest="onPromptRequest"
                  created="onCreated">
</ejs-aiassistview>

@{
    var trustedDomains = new string[] { "learn.microsoft.com", "syncfusion.com" };
}
```

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `showCitations` | Property | `boolean` | `true` | Renders `[n]` references as citation chips. |
| `confirmExternalLinks` | Property | `boolean` | `true` | Asks before a source link opens. |
| `trustedLinkDomains` | Property | `string[]` | `[]` | Domains that open without confirmation. |
| `addPromptResponse(response, isFinalUpdate, details)` | Method | `void` | - | Adds the response; `details.sources` holds the sources (the third argument). |

## Default Behavior

- Citations render as chips, because `showCitations` is `true`.
- Source links ask for confirmation, because `confirmExternalLinks` is `true`.
- A response without `sources` shows no citation chips.

## Edge Cases and Restrictions

- A `[n]` marker with no matching source stays as plain text.
- A source with an unsafe `url` is shown without a link.
- `trustedLinkDomains` only skips the confirmation; the link still opens in a new tab.

## Best Practices

- Number the sources in the order the response cites them, and set `index` when the numbers come from a retrieval step.
- Keep `confirmExternalLinks` at `true` unless every source is an internal site.
- Use `snippet` to show why a source is relevant.

## Limitations

- The UG describes sources as one object with `title`, `url`, `domain`, `snippet` and `index`; the source file defines the `Source` type with these fields, and the same fields are used here.
- `showCitations`, `confirmExternalLinks` and `trustedLinkDomains` are declared in the EJ2 source with the defaults above.
