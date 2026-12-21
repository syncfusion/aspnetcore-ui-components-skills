---
name: syncfusion-aspnetcore-scheduler
description: Implement Syncfusion ASP.NET Core Scheduler component for scheduling appointments, events, and resource management. Use this when creating calendar scheduling solutions with appointment management, resource scheduling, multiple calendar views (day, week, month, timeline), recurring events, and CRUD operations. This skill covers data binding, timezone support, event templates, and timescale configuration. It also covers event spacing, event placement (Exact or Slot), fixed (pinned) resource rows, summary rows, columns and group summary, timeline zoom levels, undo and redo, scroll tracker for synchronized Schedulers, and drag restriction by time or resource.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# Implementing ASP.NET Core Scheduler

The Syncfusion ASP.NET Core Scheduler is a comprehensive component for managing appointments, events, and schedules. It provides rich functionality for creating calendar-based applications with support for multiple views, resources, recurring events, and extensive customization options.

## When to Use This Skill

- **Appointment Management:** Creating, editing, and deleting calendar appointments
- **Multi-User Scheduling:** Implementing resource scheduling for multiple users or resources
- **Calendar Views:** Displaying events in day, week, month, timeline, or agenda formats
- **Recurring Events:** Managing repeating appointments with complex recurrence rules
- **Data Integration:** Binding local or remote data sources to the Scheduler
- **Custom Templates:** Customizing event appearance and templates
- **Working Hours:** Configuring business hours, working days, and timezones
- **Event Operations:** Drag-and-drop rescheduling, resizing, and inline editing
- **Event Buffer:** Reserving setup, preparation, or recovery time before and after each appointment
- **Current Time Indicator:** Highlighting the current time on the time-grid and timeline views
- **Event Spacing:** Gap, leading, and trailing space between events and tracks, per Scheduler or per view
- **Event Placement:** Exact or Slot placement of events in timeline and Month views
- **Fixed Rows:** Pinned resource rows at the top of timeline views, with user pin and unpin
- **Summary Rows and Columns:** Totals in a summary row, a summary column, and group summary cells
- **Timeline Zoom:** Zoom presets for timeline views, selected with `zoomLevel`
- **Undo and Redo:** Reverse event changes with the undo history, using `undo()` and `redo()`
- **Scroll Tracker:** Read and set scroll positions, scroll to a target, and keep two Schedulers in step
- **Drag Restriction:** Move an event in time only, or across resources only

## Documentation and Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Installation and NuGet package setup
- Adding Tag Helper and script resources
- Registering Script Manager
- Basic Scheduler initialization
- Populating appointments and setting default date/view

### Appointment Management
📄 **Read:** [references/appointments.md](references/appointments.md)
- Appointment data structure and field mapping
- Creating normal, all-day, spanned, and recurring events
- Appointment properties (Id, Subject, StartTime, EndTime, Location, Description)
- Recurring appointments and recurrence rules
- Exception handling for recurring events
- Drag-and-drop and inline editing

### CRUD Operations
📄 **Read:** [references/crud-operations.md](references/crud-operations.md)
- Adding appointments (editor window, addEvent method, server-side insertion)
- Editing appointments (saveEvent method, normal and recurring events)
- Deleting appointments (deleteEvent method, handling series vs occurrences)
- Handling conflicts and validation
- Server-side database operations
- Batch operations for multiple changes

### Clipboard Actions
📄 **Read:** [references/clipboard-actions.md](references/clipboard-actions.md)
- Enabling clipboard support with `allowClipboard` property
- Cut, copy, and paste operations using Scheduler methods
- Cross-view and cross-Scheduler clipboard operations

### Event Buffer
📄 **Read:** [references/event-buffer.md](references/event-buffer.md)
- Enabling pre/post event buffer with `enableBuffer` on `eventSettings`
- Mapping `BufferBefore` and `BufferAfter` fields through `e-eventsettings-fields`
- Authoring a `bufferTemplate` and `renderBuffer` helper for the buffer pill
- Pairing buffers with `allowOverlap="false"` for buffer-aware conflict detection

### Custom Current Time Indicator
📄 **Read:** [references/custom-current-time-indicator.md](references/custom-current-time-indicator.md)
- Enabling the indicator with `showTimeIndicator="true"` on `ejs-schedule`
- Customizing `currentTimeIndicatorSettings` (`showTime`, `showPreviousDates`, `onTop`)
- Updating settings at runtime with `dataBind()`
- Supported time-grid and timeline views

### Event Spacing
📄 **Read:** [references/event-spacing.md](references/event-spacing.md)
- Set `gap`, `leadingSpace`, and `trailingSpace` with `e-schedule-eventspacing` on the Scheduler
- Override the values for one view with `e-schedule-view-eventspacing`
- Know which views apply spacing. Agenda, Year, and Month Agenda ignore it.
- Use Event Buffer, not spacing, to reserve time that must take part in conflict detection

### Event Placement
📄 **Read:** [references/event-placement.md](references/event-placement.md)
- Choose `Exact` or `Slot` placement with `placement` on `e-schedule-eventsettings`
- Override the mode for one view with `eventPlacement` on `e-schedule-view`
- Apply placement in all timeline views and the Month view
- Keep it separate from `spannedEventPlacement`, which decides where multi-day events are drawn

### Fixed Rows
📄 **Read:** [references/fixed-rows.md](references/fixed-rows.md)
- Enable pinned resource rows with `e-group-fixedrows` inside `e-schedule-group`
- Map the initial fixed state with `fixedField` on `e-schedule-resource`
- Customize the separator with `showSeparator`, `separatorTemplate`, `separatorPanelTemplate`, and `separatorTimeTemplate`
- Set fixed rows for one view with `e-view-group-fixedrows` inside `e-schedule-view-group`
- Add user pin and unpin controls through `resourceHeaderTemplate`
- Read the fixed rows with `getFixedResources()` and follow the `resourceFix`, `resourceFixed`, `resourceUnfix`, and `resourceUnfixed` action events

### Summary Rows, Columns, and Group Summary
📄 **Read:** [references/summary-rows-columns-and-group-summary.md](references/summary-rows-columns-and-group-summary.md)
- Enable `e-schedule-summaryrow`, `e-schedule-summarycolumn`, or `e-schedule-groupsummary`
- Set the time range of each cell with `cellUnit`. The allowed values differ between the row and the column.
- Fill the values in `renderSummaryCell` with `args.text`, using `args.startTime` and `args.endTime`
- Handle clicks with `summaryCellClick`, and use `refreshSummary()` and `getSummaryCellDetails()`

### Timeline Zoom
📄 **Read:** [references/timeline-zoom.md](references/timeline-zoom.md)
- Define ordered zoom levels in `e-schedule-zoomlevels`, each with a unique `key`
- Select the active level with `zoomLevel`, which takes the `key` of a zoom level
- Limit zoom levels to the timeline views

### Undo and Redo
📄 **Read:** [references/undo-redo.md](references/undo-redo.md)
- Enable `e-schedule-undoredosettings` with `enable` and `historyLimit`
- Call `undo()`, `redo()`, `undoAll()`, `redoAll()`, `clearUndoRedoHistory()`, and `getUndoRedoHistory()`

### Scroll Tracker and Partner Schedulers
📄 **Read:** [references/scroll-tracker.md](references/scroll-tracker.md)
- Read and set scroll positions with `getScrollPosition()` and `setScrollPosition()`
- Scroll to a date, resource, or event with `scrollToTarget()`
- Keep two Schedulers in step with the `scrollChange` event and a guard flag

### Drag Restriction
📄 **Read:** [references/drag-restriction.md](references/drag-restriction.md)
- Set `eventDragRestriction` to `None`, `Resource`, or `Time` on the Scheduler
- Apply the restriction only when the events are grouped with `e-schedule-group`

### Virtual Scrolling
📄 **Read:** [references/virtual-scrolling.md](references/virtual-scrolling.md)
- Enabling `allowVirtualScrolling` on Month and TimelineMonth views
- Generating large event and resource datasets for performance testing

### Print, Excel Export, and iCalendar (ICS)
📄 **Read:** [references/export-print.md](references/export-print.md)
- Printing the Scheduler with default or custom height, width, and selected date
- Exporting appointments to Excel with customized field mappings
- Exporting appointments to an iCalendar (`.ics`) file
- Importing appointments from an iCalendar (`.ics`) file via the Uploader

### Views and Configuration
📄 **Read:** [references/views-and-modes.md](references/views-and-modes.md)
- Available view types (Day, Week, WorkWeek, Month, Year, Agenda, MonthAgenda, Timeline views)
- Setting currentView and switching between views
- View-specific configurations using e-schedule-views
- Customizing start/end hours, working days, timescales
- Date format and weekend display settings
- Max event stack configuration to limit visible events per cell

### Scheduling Features
📄 **Read:** [references/scheduling-features.md](references/scheduling-features.md)
- Timescale configuration (interval and slot count)
- Working days and business hours setup
- Timezone support (IANA timezones)
- Recurrence patterns (RFC 5545 format)
- Resource configuration and grouping
- Row auto height for timeline and month views
- Adaptive UI for responsive layouts
- Complete scheduling configuration example

### Data Binding
📄 **Read:** [references/data-binding.md](references/data-binding.md)
- Local data binding with DataSource
- Remote data binding with ODataV4Adaptor
- Custom adaptor creation
- Query parameters and filters
- AJAX data loading
- CRUD action configuration with UrlAdaptor
- Google Calendar integration

### Resources and Grouping
📄 **Read:** [references/resources-and-grouping.md](references/resources-and-grouping.md)
- Overview of resource scheduling patterns
- Single and multi-resource scheduling
- Resource grouping, color metadata, and working hours
- Timeline views and remote resource binding

### Customization and Templates
📄 **Read:** [references/customization.md](references/customization.md)
- Event templates and cell templates
- Event customization using eventRendered event
- Date Header templates
- Quick Info templates
- CSS class customization
- Tooltip templates and display options
- Custom editor window configuration
- Overlapping event prevention

### Advanced Features
📄 **Read:** [references/advanced-features.md](references/advanced-features.md)
- Resource grouping and multi-resource scheduling
- Timezone support and conversion
- State persistence
- Localization and accessibility
- Inline appointment editing
- Read-only mode and appointment blocking
- Rate Limiting Guidance
- Timezone Validation
- Role-based Authorization Examples

## Quick Start Example

```cshtml
<!-- _Layout.cshtml -->
<head>
    <!-- refer syncfusion theme -->
    <!-- refer syncfusion script -->
</head>
<body>
    <!-- Scheduler will render here -->
    <ejs-scripts></ejs-scripts>
</body>

<!-- Index.cshtml -->
@addTagHelper *, Syncfusion.EJ2

<ejs-schedule id="schedule" width="100%" height="550" selectedDate="new DateTime(2024, 3, 28)" currentView="Week">
    <e-schedule-eventsettings dataSource="ViewBag.datasource"></e-schedule-eventsettings>
</ejs-schedule>

// Controller
public class HomeController : Controller
{
    public IActionResult Index()
    {
        ViewBag.datasource = new List<AppointmentData>
        {
            new AppointmentData { 
                Id = 1, 
                Subject = "Meeting", 
                StartTime = new DateTime(2024, 3, 28, 9, 0, 0),
                EndTime = new DateTime(2024, 3, 28, 10, 0, 0)
            }
        };
        return View();
    }
}

public class AppointmentData
{
    public int Id { get; set; }
    public string Subject { get; set; }
    public DateTime StartTime { get; set; }
    public DateTime EndTime { get; set; }
}
```

## Common Patterns

### Adding Events Programmatically
```csharp
// Use addEvent method to create appointments
<script>
var scheduleObj = document.getElementById('schedule').ej2_instances[0];
scheduleObj.addEvent({
    Id: 2,
    Subject: 'New Meeting',
    StartTime: new Date(2024, 2, 28, 10, 0),
    EndTime: new Date(2024, 2, 28, 11, 0)
});
</script>
```

### Handling CRUD Operations
```csharp
// Server-side in DataManager with CrudUrl
var dataManager = new DataManager() {
    Url = "Home/GetData",
    Adaptor = "UrlAdaptor",
    CrudUrl = "Home/UpdateData",
    // Configure server-side CORS with explicit allowed origins rather than relying on a client-side CrossDomain flag.
};
```

### Creating Recurring Events
```csharp
// RecurrenceRule follows iCalendar (RFC 5545) format
new AppointmentData {
    Id = 1,
    Subject = "Daily Standup",
    StartTime = new DateTime(2024, 3, 28, 9, 0, 0),
    EndTime = new DateTime(2024, 3, 28, 9, 30, 0),
    RecurrenceRule = "FREQ=DAILY;INTERVAL=1;COUNT=10"
}
```

### Configuring Multiple Views
```cshtml
<ejs-schedule id="schedule" currentView="Week">
    <e-schedule-views>
        <e-schedule-view option="Day"></e-schedule-view>
        <e-schedule-view option="Week"></e-schedule-view>
        <e-schedule-view option="Month"></e-schedule-view>
        <e-schedule-view option="TimelineDay"></e-schedule-view>
    </e-schedule-views>
</ejs-schedule>
```

## Key Properties and Events

### Core Scheduler Properties
- `currentView`: Active view type (Day, Week, WorkWeek, Month, Year, Agenda, MonthAgenda, TimelineDay, TimelineWeek, TimelineWorkWeek, TimelineMonth, TimelineYear)
- `selectedDate`: Current date displayed on Scheduler
- `readonly`: Disables all CRUD operations when true
- `allowDragAndDrop`: Enables drag-and-drop (default: true)
- `allowResizing`: Enables event resizing (default: true)
- `allowMultiDrag`: Enables dragging multiple events simultaneously
- `allowInline`: Enables inline editing of event subject
- `allowOverlap`: Prevents overlapping events when false
- `allowClipboard`: Enables clipboard support (cut, copy, paste) on the Scheduler (default: false).
- `rowAutoHeight`: Auto-adjusts work cell height to fit all appointments in the same time range (applies to timeline views and month view)
- `enableAdaptiveUI`: Enables adaptive (responsive) layout for smaller screens
- `height` and `width`: Dimension settings
- `cssClass`: Custom CSS class for styling
- `showTimeIndicator`: Enables the current time indicator line on time-grid and timeline views (default: false)
- `currentTimeIndicatorSettings`: Client-side object that customizes the indicator. Supports `showTime`, `showPreviousDates`, and `onTop`.

### Event Settings Properties
- `dataSource`: Binds appointment data (array or DataManager)
- `template`: Custom template for event display
- `enableTooltip`: Shows tooltip for appointments
- `tooltipTemplate`: Customizes tooltip content
- `enableMaxHeight`: Events occupy full cell height
- `enableIndicator`: Shows more indicator for multiple events
- `spannedEventPlacement`: AllDayRow or TimeSlot for multi-day events
- `sortComparer`: Custom sort function for overlapping events
- `editFollowingEvents`: Allows editing current and following recurring events
- `maxEventStack`: Per-view maximum number of event labels to display per cell. `0` shows all events; positive values show the count plus a `+n more` indicator.
- `enableBuffer`: Enables the pre/post event buffer feature. Renders a buffer pill against each event edge using `bufferTemplate`.
- `bufferTemplate`: Id of the `<script type="text/x-template">` block that renders the buffer pill. Receives `data` (the appointment record) and `bufferType` (`"before"` or `"after"`).

### Event Field Mapping
- `id`: Unique appointment identifier (required)
- `subject`: Appointment title
- `startTime`: Start date/time (required)
- `endTime`: End date/time (required)
- `isAllDay`: All-day event flag
- `location`: Event location
- `description`: Event details
- `recurrenceRule`: Recurrence pattern (iCalendar format)
- `recurrenceID`: Parent recurring event ID for exceptions
- `recurrenceException`: Excluded dates from recurrence
- `followingID`: Parent event ID for "following events" edits
- `startTimezone`: Start time timezone (IANA timezone names)
- `endTimezone`: End time timezone
- `isReadonly`: Individual event read-only flag
- `isBlock`: Time slot blocking flag

### Important Events
- `actionBegin`: Triggered before CRUD actions
- `actionComplete`: Triggered after CRUD actions complete
- `actionFailure`: Triggered on server errors
- `eventRendered`: Triggered before event rendering (customization)
- `dragStart`: Triggered when dragging begins
- `dragStop`: Triggered when dragging ends
- `resizeStart`: Triggered when resizing begins
- `popupOpen`: Triggered before editor window opens
- `tooltipOpen`: Triggered before tooltip displays
- `dataBound`: Triggered after data binding completes

### Public Methods
- `addEvent(eventData)`: Add single or multiple appointments
- `saveEvent(eventData, action)`: Update existing appointments
- `deleteEvent(eventData, action)`: Delete appointments
- `getEvents()`: Retrieve all appointments
- `getCurrentViewEvents()`: Get appointments in current view
- `getEventDetails(element)`: Get event data from UI element
- `refreshEvents()`: Refresh appointments without full reload
- `navigateTo(date)`: Navigate to specific date
- `navigatePrevious()`: Go to previous time period
- `navigateNext()`: Go to next time period
- `isSlotAvailable(date, endDate, resourceId)`: Check slot availability
- `openOverlapAlert()`: Show overlap validation alert
- `cut(elements)`: Cut the specified appointment(s) into the clipboard (requires `allowClipboard="true"`)
- `copy(elements)`: Copy the specified appointment(s) into the clipboard (requires `allowClipboard="true"`)
- `paste(targetElement)`: Paste the clipboard content at the target cell (requires `allowClipboard="true"`)
- `closeQuickInfoPopup()`: Close the quick info popup (useful when opening the context menu)

## Related Skills
- [Data Binding Patterns](../data-binding/) - Connecting data sources
- [Custom Event Templates](../customization/) - Styling and presentation
- [Resource Scheduling](../advanced-features/) - Multi-user and resource management
