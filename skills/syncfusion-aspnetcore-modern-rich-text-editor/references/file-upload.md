# File Upload in ASP.NET Core Modern Rich Text Editor

File upload lets users add images, videos and audio to the editor. Configure the upload endpoints, validate files, and handle the upload events.

## Table of Contents

- [Overview](#overview)
- [Basic Setup](#basic-setup)
- [File Events](#file-events)
- [API Reference](#api-reference)

## Overview

The Modern Rich Text Editor supports file upload through:
- Image, video and audio upload with validation (`allowedTypes`, `maxFileSize`)
- Event handlers for the upload lifecycle
- File removal and cleanup
- Error handling and failure scenarios

Each event's `source` argument names the feature: `Image`, `Video` or `Audio`.

## Basic Setup

Load the extension for the media type, set `uploadUrl` in its settings and bind the events by JavaScript function name.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] { "Image", "Video", "Audio" };
}

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Standard })"
    fileUploading="onFileUploading"
    fileUploadSuccess="onFileUploadSuccess"
    fileUploadFailed="onFileUploadFailed">
    <e-richtexteditorui-imagesettings uploadUrl="/api/images/upload" imageUrl="/uploads/"></e-richtexteditorui-imagesettings>
    <e-richtexteditorui-toolbarsettings items="@ViewBag.toolbarSettingsItems"></e-richtexteditorui-toolbarsettings>
</ejs-richtexteditorui>

<script>
    function onFileUploading(args) {
        args.customFormData = [{ folder: 'articles' }];
    }

    function onFileUploadSuccess(args) {
        console.log(args.source + ' uploaded');
    }

    function onFileUploadFailed(args) {
        console.error(args.source + ' upload failed: ' + args.statusText);
    }
</script>
```

### Server Upload Endpoint

The upload endpoint receives the file as an `IFormFile` and saves it under the web root.

```csharp
[ApiController]
[Route("api/images")]
public class ImagesController : ControllerBase
{
    private readonly IWebHostEnvironment _env;

    public ImagesController(IWebHostEnvironment env)
    {
        _env = env;
    }

    [HttpPost("upload")]
    public async Task<IActionResult> Upload(IFormFile file)
    {
        if (file == null || file.Length == 0)
        {
            return BadRequest();
        }

        var folder = Path.Combine(_env.WebRootPath, "uploads");
        Directory.CreateDirectory(folder);
        var fileName = Path.GetFileName(file.FileName);
        using (var stream = new FileStream(Path.Combine(folder, fileName), FileMode.Create))
        {
            await file.CopyToAsync(stream);
        }
        return Ok();
    }
}
```

### Request Size Limits

Set the maximum request size in `Program.cs`.

```csharp
using Microsoft.AspNetCore.Http.Features;

var builder = WebApplication.CreateBuilder(args);

builder.WebHost.ConfigureKestrel(options =>
{
    options.Limits.MaxRequestBodySize = 30 * 1024 * 1024; // 30 MB
});

builder.Services.Configure<FormOptions>(options =>
{
    options.MultipartBodyLengthLimit = 30 * 1024 * 1024; // 30 MB
});
```

## File Events

| Event | Raised | Cancelable |
| --- | --- | --- |
| `fileSelected` | When the user selects files in the dialog | Yes (`cancel`) |
| `beforeFileUpload` | Before a file is sent to `uploadUrl` | Yes |
| `fileUploading` | Just before the file is sent. Use it to add request headers or form data | Yes |
| `fileUploadSuccess` | After the server accepts the file | No |
| `fileUploadFailed` | When the upload fails | No |
| `fileRemoving` | Before an uploaded file is removed, by revoking a Blob URL or by calling `removeUrl` | Yes |

Bind them with the matching attribute, for example `fileRemoving="onFileRemoving"`. Setting `args.cancel = true` in `fileRemoving` keeps the file: the Blob URL is not revoked and `removeUrl` is not called.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<ejs-richtexteditorui id="editor"
    extensions="@(new EditorExtension[] { EditorExtension.Standard })"
    fileRemoving="onFileRemoving">
</ejs-richtexteditorui>

<script>
    function onFileRemoving(args) {
        args.cancel = true;
    }
</script>
```

## API Reference

## FileUploadingEventArgs

**Event Arguments**: arguments of `fileUploading`. They extend the Uploader `UploadingEventArgs` with the `source` field that identifies the editor feature the upload is for.

### Properties

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `chunkSize` (number)
Returns the chunk size in bytes if the chunk upload is enabled.

#### `currentChunkIndex` (number)
Returns the index of the current chunk if the chunk upload is enabled.

#### `currentRequest` (XMLHttpRequest)
Returns the XMLHttpRequest instance that is associated with the upload action.

#### `customFormData` ({ [key: string]: Object }[])
Defines the additional data in key and value pair format that is submitted to the upload action.

#### `fileData` (FileInfo)
Returns the file that will be uploaded.

#### `source` (string)
The editor feature the upload belongs to: `Image`, `Video` or `Audio`.

---
## FileUploadSuccessEventArgs

**Event Arguments**: arguments of `fileUploadSuccess`. They extend the Uploader `SuccessEventArgs` with the `source` field.

### Properties

#### `chunkIndex` (number)
Returns the upload chunk index.

#### `chunkSize` (number)
Returns the upload chunk size.

#### `e` (object)
Returns the original event arguments. `e.target` is the `XMLHttpRequest`.

#### `event` (object)
Returns the original event arguments.

#### `file` (FileInfo)
Returns the details about the uploaded file (`name`, `fileSource`).

#### `operation` (string)
Returns the upload event operation (`upload` or `remove`).

#### `response` (ResponseEventArgs)
Returns the server response.

#### `source` (string)
The editor feature the upload belongs to.

#### `statusText` (string)
Returns the upload status.

#### `totalChunk` (number)
Returns the total chunk count.

---
## FileUploadFailedEventArgs

**Event Arguments**: arguments of `fileUploadFailed`. They extend the Uploader `FailureEventArgs` with the `source` field.

### Properties

#### `chunkIndex` (number)
Returns the upload chunk index.

#### `chunkSize` (number)
Returns the upload chunk size.

#### `e` (object)
Returns the original event arguments.

#### `event` (object)
Returns the original event arguments.

#### `file` (FileInfo)
Returns the details about the upload file.

#### `operation` (string)
Returns the upload event operation.

#### `response` (ResponseEventArgs)
Returns the server response.

#### `source` (string)
The editor feature the upload belongs to.

#### `statusText` (string)
Returns the failure status or the validation message.

#### `totalChunk` (number)
Returns the total chunk count.

---
## FileSelectedEventArgs

**Event Arguments**: arguments of `fileSelected`. They extend the Uploader `SelectedEventArgs` with the `source` field.

### Properties

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `currentRequest` ({ [key: string]: string }[])
Sets the current request header on the XMLHttpRequest instance.

#### `customFormData` ({ [key: string]: Object }[])
Defines the additional data in key and value pair format that is submitted to the upload action.

#### `event` (MouseEvent|TouchEvent|DragEvent|ClipboardEvent)
Returns the original event arguments.

#### `filesData` (FileInfo[])
Returns the list of selected files (`name`, `size`, `type`, `rawFile`, `statusCode`).

#### `isCanceled` (boolean)
Specifies whether the file selection has been canceled.

#### `isModified` (boolean)
Determines whether the file list is generated from the modified data.

#### `modifiedFilesData` (FileInfo[])
Specifies the modified files data used to generate the file items. It depends on `isModified`.

#### `progressInterval` (string)
Specifies the step value of the progress bar.

#### `source` (string)
The editor feature the selection belongs to.

---
## FileRemovingEventArgs

**Event Arguments**: arguments of `fileRemoving`. The event is raised before a previously uploaded file is removed: client-side `URL.revokeObjectURL` for `saveFormat` `Blob`, or before the `removeUrl` POST for server-side removal. During **Replace**, `args.cancel = true` keeps the old source and does not apply the new one.

### Properties

#### `cancel` (boolean)
Cancels the removal. Both the local `URL.revokeObjectURL` and the `removeUrl` POST are skipped.

#### `source` (string)
The editor feature the removal belongs to.

#### `src` (string)
Source URL of the file being removed.

---
## BeforeFileUploadEventArgs

**Event Arguments**: arguments of `beforeFileUpload`. They extend the Uploader `BeforeUploadEventArgs` with the `source` field.

### Properties

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `currentRequest` ({ [key: string]: string }[])
Returns the XMLHttpRequest instance headers.

#### `customFormData` ({ [key: string]: Object }[])
Additional data in key and value pairs to submit to the upload action.

#### `source` (string)
The editor feature the upload is for, for example `Image`.

---
## BeforeFileDropEventArgs

**Event Arguments**: arguments of `beforeFileDrop`, which carries the files dropped or pasted onto the editable area.

### Properties

#### `cancel` (boolean)
Cancels the drop pipeline.

#### `files` (FileList)
Files dropped onto or pasted into the editor.

#### `source` (string)
The editor feature the files belong to.

---
