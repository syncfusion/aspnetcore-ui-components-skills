# DOM Virtualization in Tree Grid

## Table of Contents

- [When to Use This Feature](#when-to-use-this-feature)
- [Enable DOM Virtualization](#enable-dom-virtualization)
- [Height Requirement](#height-requirement)
- [DOM Virtualization Settings](#dom-virtualization-settings)
- [Row Height](#row-height)
- [Limit Maximum Rendered Rows](#limit-maximum-rendered-rows)
- [Detail Template Support](#detail-template-support)
- [Massive Row Counts (100,000+)](#massive-row-counts-100000)
- [Performance Best Practices](#performance-best-practices)
- [Troubleshooting](#troubleshooting)
- [DOM Virtualization vs Virtual Scroll Mode](#dom-virtualization-vs-virtual-scroll-mode)

---

## When to Use This Feature

Use DOM virtualization for large datasets (1,000+ rows) when rendering every row would slow the page. It renders only the rows in the viewport plus a buffer, so memory use stays roughly constant regardless of dataset size.

---

## Enable DOM Virtualization

Set `enableDomVirtualization` to `true`. The official guide also requires injecting the **DomVirtualization** module, which manages DOM pooling.

```cshtml
<ejs-treegrid id="TreeGrid" enableDomVirtualization="true" height="500"
              childMapping="subtasks" dataSource="@ViewBag.data">
    <e-treegrid-columns>
        <e-treegrid-column field="taskID" headerText="Task ID" width="100"></e-treegrid-column>
        <e-treegrid-column field="taskName" headerText="Task Name" width="150"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>
```

---

## Height Requirement

Set a fixed `height` on the TreeGrid. Virtualization uses the viewport height to decide how many rows are visible, so the height is mandatory.

---

## DOM Virtualization Settings

Configure the `domVirtualizationSettings` property. All settings are optional.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `virtualDomType` | string | `'Row'` | Virtualization dimension. Only `'Row'` is supported. |
| `rowBuffer` | number | `5` | Extra rows rendered above and below the viewport. |
| `scrollThrottle` | number | `0` | Scroll event debounce, in milliseconds. |
| `maxPoolSize` | number | `500` | Maximum number of DOM rows rendered at once. |
| `autoRowHeight` | boolean | `false` | Measure each visible row's height after rendering. Use for variable-height rows with column templates or text wrap. |

The official guide lists these settings as properties of `domVirtualizationSettings` but does not show the markup for them. Set them in the same way as other TreeGrid settings, and confirm the exact form against the API reference before you rely on it. The `rowBuffer` and `scrollThrottle` values in the table above are the defaults.

---

## Row Height

Use one of these approaches. A fixed row height gives the most predictable scrolling.

- **Fixed height:** set `rowHeight` on the TreeGrid. This is the recommended approach for very large datasets.
- **Automatic measurement:** set `autoRowHeight: true` in `domVirtualizationSettings`. Rows are measured as they enter the viewport, so the scroll range can change while scrolling.
- **Callback:** set `setRowHeight` to a function that returns a height for each row. It is called for visible rows during scrolling.

```cshtml
<ejs-treegrid id="TreeGrid" enableDomVirtualization="true" setRowHeight="setRowHeight"
              height="500" dataSource="@ViewBag.data">
</ejs-treegrid>

<script>
    function setRowHeight(row) {
        return row.data.Priority === 'High' ? 80 : 40;
    }
</script>
```

With variable heights, scrolling speed and scrollbar position can vary. Keep heights consistent where possible.

---

## Limit Maximum Rendered Rows

`maxPoolSize` caps the number of DOM rows rendered at any time. The default is `500`. Buffer rows are also capped at this value. Keep the default for best performance. Values above 1000 increase memory use.

---

## Detail Template Support

Detail templates are supported with DOM virtualization. Set `detailTemplateHeight` in pixels. The TreeGrid needs this height to calculate scroll positions.

```cshtml
<ejs-treegrid id="TreeGrid" enableDomVirtualization="true" height="500"
              detailTemplateHeight="120" dataSource="@ViewBag.data" childMapping="subtasks">
    <e-treegrid-columns>
        <e-treegrid-column field="taskID" headerText="Task ID" width="100"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>
```

---

## Massive Row Counts (100,000+)

For datasets of 100,000+ rows, keep the DOM small:

- Set a small `rowBuffer` (2 to 3) to reduce the number of DOM nodes.
- Keep `maxPoolSize` at its default.
- Use a fixed `rowHeight` and avoid `autoRowHeight`.

Browsers limit the height of a single DOM element (roughly 17.5 to 33.5 million pixels, depending on the browser). DOM virtualization keeps the rendered height within these limits.

---

## Performance Best Practices

- Enable DOM virtualization for datasets of 1,000+ rows.
- Tune `rowBuffer` to the scroll pattern: larger buffers (8 to 10) reduce gaps during fast scrolling with local data; smaller buffers (2 to 3) reduce memory on constrained devices.
- Use a fixed `rowHeight` for very large datasets.
- In column templates, use simple text or lightweight inline elements. Avoid `autoRowHeight` with 100,000+ rows where possible.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Blank rows or gaps while scrolling | `rowBuffer` too small for the scroll pattern | Increase `rowBuffer` to 8 to 10. |
| Grid freezes or becomes unresponsive (100,000+ rows) | Too many DOM nodes, buffer too large | Reduce `rowBuffer` to 2 to 3. |
| Scrollbar position looks wrong or jumps | Inconsistent row heights | Use a fixed `rowHeight`, or a `setRowHeight` callback that returns consistent values. |
| Memory grows during long scrolling | Buffer too large | Reduce `rowBuffer` to 2 to 3. |
| Data misaligned after sorting or filtering | Stale rendering after data change | Call `refresh()` on the TreeGrid. |

---

## DOM Virtualization vs Virtual Scroll Mode

These are two different features:

- **DOM virtualization** (`enableDomVirtualization`, `domVirtualizationSettings`): renders only visible rows from the full local dataset.
- **Virtual scroll mode** (`enableVirtualization`, see [scrolling.md](scrolling.md)): loads rows from the server as the user scrolls.

Do not describe one as the other. Set one or the other according to where the data lives.
