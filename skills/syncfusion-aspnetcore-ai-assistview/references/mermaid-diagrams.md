# Mermaid Diagrams in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Rendering Diagrams](#rendering-diagrams)
- [Loading Mermaid](#loading-mermaid)
- [Configuration Example](#configuration-example)
- [Supported Diagram Types](#supported-diagram-types)
- [Diagram Cards](#diagram-cards)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Limitations](#limitations)

## Overview

The AI AssistView renders Mermaid code in responses as diagrams. The UG page is **Mermaid diagrams**.

## Rendering Diagrams

A fenced code block with the `mermaid` language in a response is rendered as a diagram.

````markdown
```mermaid
flowchart LR
    A[Question] --> B[Answer]
```
````

Diagram source that fails to render is retried once after a repair of common label syntax errors. When rendering still fails, the raw code stays visible.

## Loading Mermaid

`libraryLoaders` specifies how Mermaid is loaded. Set `libraryLoaders.mermaid` to a function that returns a promise resolving to Mermaid. The default value is `null`; in that case Mermaid is loaded by AMD `require` or taken from the global object.

Mermaid is loaded when the first diagram is shown and runs at Mermaid's strict security level. If Mermaid cannot be loaded, the diagram source is shown with a notice and a `renderError` runtime event is reported through the `assistEvent` event with the library name.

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

<script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
<script>
    var assistObj;
    function onCreated() {
        assistObj = this;
        assistObj.libraryLoaders = { mermaid: loadMermaid };
    }
    function loadMermaid() {
        return Promise.resolve(window.mermaid);
    }
    function onAssistEvent(args) {
        if (args.eventName === 'renderError') {
            console.warn('Library failed to load:', args.payload);
        }
    }
    function onPromptRequest(args) {
        setTimeout(() => {
            assistObj.addPromptResponse('```mermaid\nflowchart LR\n  A[Prompt] --> B[Response]\n```');
        }, 2000);
    }
</script>
```

## Supported Diagram Types

The AI AssistView does not restrict the diagram type. The source is passed to the loaded Mermaid library, so the diagram types supported by that Mermaid version are rendered. A `%%` comment line may appear before the diagram keyword.

| Diagram type | Source keyword |
|--------------|----------------|
| Flowchart | `flowchart` or `graph` |
| Sequence diagram | `sequenceDiagram` |
| Class diagram | `classDiagram` |
| State diagram | `stateDiagram-v2` |
| Entity-relationship diagram | `erDiagram` |
| XY chart | `xychart-beta` |
| Gantt chart | `gantt` |
| Pie chart | `pie` |
| User journey | `journey` |
| Mind map | `mindmap` |
| Timeline | `timeline` |
| Git graph | `gitGraph` |
| Quadrant chart | `quadrantChart` |
| Sankey diagram | `sankey-beta` |
| Block diagram | `block-beta` |

A diagram type that the loaded Mermaid version does not support fails to render and is handled as described in [Rendering Diagrams](#rendering-diagrams).

## Diagram Cards

A Mermaid block in a response is shown as a diagram card with these header actions:

| Action | Description |
|--------|-------------|
| Diagram | Shows the rendered diagram. |
| Code | Shows the Mermaid source. |
| Copy diagram source | Copies the Mermaid source. |
| Open diagram in canvas | Opens the diagram in the canvas. |

While the response is being written, the card shows a progress message instead of the actions. When Mermaid cannot render the diagram or cannot be loaded, the card shows the source with a notice.

## Properties, Events and Methods

| Name | Kind | Type | Default | Description |
|------|------|------|---------|-------------|
| `libraryLoaders.mermaid` | Property (function) | `() => Promise<MermaidLike>` | `null` | Loads Mermaid on first use. `null` uses AMD `require` or the global object. |
| `assistEvent` | Event | `EmitType<AssistEventArgs>` | - | Reports `renderError` with the library name when Mermaid fails to load. |

## Default Behavior

- A `mermaid` fenced block is rendered as a diagram card.
- Mermaid is loaded on the first diagram, not when the control starts.

## Edge Cases and Restrictions

- A failed render is retried once after a repair of common label errors; then the raw code stays visible.
- Diagram types are limited to those in the loaded Mermaid version.
- Mermaid runs at its strict security level, so diagram features that need unsafe settings are not available.

## Best Practices

- Pin the Mermaid version in your loader URL, so that diagram syntax does not change under the model.
- Use `assistEvent` in development to catch a loader that failed.

## Limitations

- Diagrams are rendered only when a `mermaid` loader is set in `libraryLoaders`; the EJ2 source declares no other diagram setting.
- The list of supported diagram types is the list in the UG; the set actually rendered depends on the Mermaid version that is loaded.
