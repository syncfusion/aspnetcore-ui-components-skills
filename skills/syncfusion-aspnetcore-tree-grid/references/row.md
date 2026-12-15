# Row Customization — Syncfusion ASP.NET Core TreeGrid

## Table of Contents

- [Customize Row Appearance](#customize-row-appearance)
- [Alternate Row Styling](#alternate-row-styling)
- [Row Template](#row-template)
- [Detail Template](#detail-template)
- [Row Drag and Drop](#row-drag-and-drop)
- [Row Height](#row-height)
- [Row Spanning](#row-spanning)
- [Indent and Outdent](#indent-and-outdent)

---

## When to Use This Skill

Use this reference when you need to:
- Customize the appearance of rows based on data conditions
- Apply alternate row styling for better readability
- Use row templates for complex row layouts
- Implement detail templates for expandable rows
- Enable row drag-and-drop functionality
- Adjust row height or implement row spanning
- Implement indent/outdent operations for hierarchical data

---

## Customize Row Appearance

Use the `rowDataBound` event to apply conditional styling to rows:

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.datasource" childMapping="Children"
              treeColumnIndex="1" rowDataBound="onRowDataBound">
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId"   headerText="Task ID"   width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="200"></e-treegrid-column>
        <e-treegrid-column field="Duration" headerText="Duration"  textAlign="Right" width="110"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>

<script>
    function onRowDataBound(args) {
        // Highlight rows where Duration > 5
        if (args.data['Duration'] > 5) {
            args.row.style.backgroundColor = '#f9d6d6';
        }
    }
</script>
```

---

## Alternate Row Styling

Override the `.e-altrow` CSS class to change the background color of every other row:

```css
.e-treegrid .e-altrow {
    background-color: #ffd800;
}
```

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.datasource" childMapping="Children"
              treeColumnIndex="1" enableAltRow="true">
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId"   headerText="Task ID"   width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="200"></e-treegrid-column>
        <e-treegrid-column field="Duration" headerText="Duration"  textAlign="Right" width="110"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>
```

---

## Row Template

Replace the entire row rendering with a custom template using `rowTemplate`. When using `rowTemplate`, the template receives the bound data record.

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.datasource" childMapping="Children"
              treeColumnIndex="0" rowTemplate="#rowtemplate" height="335">
    <e-treegrid-columns>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="220"></e-treegrid-column>
        <e-treegrid-column field="StartDate" headerText="Start Date" width="130"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>

<script id="rowtemplate" type="text/x-template">
    <tr>
        <td class="border-bottom">
            <b>${TaskName}</b>
        </td>
        <td class="border-bottom">
            ${StartDate}
        </td>
    </tr>
</script>
```

> Selection is NOT supported when using `rowTemplate`.
> `frozenRows`/`frozenColumns` and editing are incompatible with `rowTemplate`.

---

## Detail Template

Show additional information in an expandable detail row below each record using `detailTemplate`:

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.datasource" childMapping="Children"
              treeColumnIndex="1" detailTemplate="#detailtemplate" height="335">
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId"   headerText="Task ID"   width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="200"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>

<script id="detailtemplate" type="text/x-template">
    <div class="detail-info">
        <p><b>Task:</b> ${TaskName}</p>
        <p><b>Duration:</b> ${Duration} days</p>
        <p><b>Priority:</b> ${Priority}</p>
    </div>
</script>
```

> `detailTemplate` is NOT compatible with virtualization or stacked headers.
> `frozenRows`/`frozenColumns` are incompatible with `detailTemplate`.

---

## Row Drag and Drop

Enable users to reorder rows by dragging the row to a position above, below, or as a child of the target row. Requirements:

- `allowRowDragAndDrop="true"` on the TreeGrid.
- Selection enabled. For multiple row selection, `type` must be `Multiple`.
- A column with `isPrimaryKey="true"`.

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.datasource" childMapping="Children"
              treeColumnIndex="1" allowRowDragAndDrop="true" allowSelection="true" height="275">
    <e-treegrid-selectionsettings type="Multiple"></e-treegrid-selectionsettings>
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId"   headerText="Task ID"   isPrimaryKey="true" width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="200"></e-treegrid-column>
        <e-treegrid-column field="Duration" headerText="Duration"  textAlign="Right" width="110"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>
```

### Drag and Drop to Another TreeGrid

Set `targetID` in `rowDropSettings` to the ID of the destination TreeGrid. It accepts a single ID as a string:

```cshtml
<ejs-treegrid id="TreeGrid" allowRowDragAndDrop="true" allowSelection="true" height="275"
              dataSource="@ViewBag.datasource" childMapping="Children" treeColumnIndex="1">
    <e-treegrid-selectionsettings type="Multiple"></e-treegrid-selectionsettings>
    <e-treegrid-rowdropsettings targetID="DestGrid"></e-treegrid-rowdropsettings>
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId" headerText="Task ID" isPrimaryKey="true" width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="180"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>

<ejs-treegrid id="DestGrid" allowRowDragAndDrop="true" allowSelection="true" height="275"
              childMapping="Children" treeColumnIndex="1">
    <e-treegrid-selectionsettings type="Multiple"></e-treegrid-selectionsettings>
    <e-treegrid-rowdropsettings targetID="DestGrid"></e-treegrid-rowdropsettings>
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId" headerText="Task ID" isPrimaryKey="true" width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="180"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>
```

### Drag and Drop Between Multiple TreeGrids

Set `targetID` to an array of TreeGrid IDs. Each grid lists the grids it can exchange rows with:

```cshtml
<ejs-treegrid id="TreeGrid" allowRowDragAndDrop="true" allowSelection="true" height="275"
              dataSource="@ViewBag.datasource" childMapping="Children" treeColumnIndex="1">
    <e-treegrid-selectionsettings type="Multiple"></e-treegrid-selectionsettings>
    <e-treegrid-rowdropsettings targetID="@(new string[] { "DestTree" })"></e-treegrid-rowdropsettings>
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId" headerText="Task ID" isPrimaryKey="true" width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="180"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>

<ejs-treegrid id="DestTree" allowRowDragAndDrop="true" allowSelection="true" height="275"
              childMapping="Children" treeColumnIndex="1">
    <e-treegrid-selectionsettings type="Multiple"></e-treegrid-selectionsettings>
    <e-treegrid-rowdropsettings targetID="@(new string[] { "TreeGrid" })"></e-treegrid-rowdropsettings>
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId" headerText="Task ID" isPrimaryKey="true" width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="180"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>
```

### Drag and Drop Events

| Event | When it fires |
|-------|---------------|
| `rowDragStartHelper` | When the drag icon or row is clicked. Customize the drag element here. |
| `rowDragStart` | When dragging of a row starts. |
| `rowDrag` | While a row is being dragged. |
| `rowDrop` | When the dragged element is dropped on the target. |

### Prevent Dropping a Row as a Child

Dropping onto the middle of a row makes the dragged row a child of that row. To block this, set `args.cancel = true` in `rowDrop`, then call `reorderRows` to place the row above the target:

```javascript
function rowDrop(args) {
    if (args.dropPosition == 'middleSegment') {
        var treeGridObj = document.getElementById('TreeGrid').ej2_instances[0];
        args.cancel = true;
        treeGridObj.reorderRows([args.fromIndex], args.dropIndex, 'above');
    }
}
```

---

## Row Height

Set a fixed height for all rows using the `rowHeight` property or CSS:

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.datasource" childMapping="Children"
              treeColumnIndex="1" rowHeight="60">
    ...
</ejs-treegrid>
```

Or via CSS (needed when using row virtualization with varying content heights):
```css
.e-treegrid .e-row {
    height: 2em;
}
```

---

## Row Spanning

Span a cell across multiple rows using `rowSpan` in the `queryCellInfo` event:

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.datasource" childMapping="Children"
              treeColumnIndex="1" queryCellInfo="onQueryCellInfo">
    <e-treegrid-columns>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="190"></e-treegrid-column>
        <e-treegrid-column field="Duration" headerText="Duration"  textAlign="Right" width="110"></e-treegrid-column>
        <e-treegrid-column field="Priority" headerText="Priority"  width="120"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>

<script>
    function onQueryCellInfo(args) {
        if (args.column.field === 'Priority' && args.data['TaskId'] === 1) {
            args.rowSpan = 3;
        }
    }
</script>
```

### Row Spanning via API

Set `enableRowSpan="true"` on the TreeGrid. Vertically adjacent cells in the same column that hold the same value merge automatically. To exclude a column, set `EnableRowSpan="false"` on that column:

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.DataSource" enableRowSpan="true"
              childMapping="Children" treeColumnIndex="0">
    <e-treegrid-columns>
        <e-treegrid-column field="ActivityName" headerText="Phase Name" width="250"></e-treegrid-column>
        <e-treegrid-column field="Status" headerText="Status" width="160"></e-treegrid-column>
        <e-treegrid-column field="TotalBudget" headerText="Planned Budget" width="140" enableRowSpan="false"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>
```

Row spanning is not compatible with these features:

- Virtualization
- Infinite scrolling
- Row drag and drop
- Column virtualization
- Detail template
- Editing
- Export

---

## Indent and Outdent

Change the indent level of rows (affects the hierarchy level):

```cshtml
<ejs-treegrid id="TreeGrid" dataSource="@ViewBag.datasource" childMapping="Children"
              treeColumnIndex="1"
              toolbar="@(new List<string>() {"Indent","Outdent"})">
    <e-treegrid-editSettings allowAdding="true" allowEditing="true" allowDeleting="true"
                             mode="Row"></e-treegrid-editSettings>
    <e-treegrid-columns>
        <e-treegrid-column field="TaskId"   headerText="Task ID"   isPrimaryKey="true" width="90"></e-treegrid-column>
        <e-treegrid-column field="TaskName" headerText="Task Name" width="200"></e-treegrid-column>
    </e-treegrid-columns>
</ejs-treegrid>
```
