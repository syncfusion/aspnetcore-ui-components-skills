# Getting Started with the ASP.NET Core Emoji Picker

This guide adds the Emoji Picker to an ASP.NET Core Web App that uses Razor Pages.

## Prerequisites

- An ASP.NET Core Web App with Razor Pages. Create one with the Visual Studio template or with the Syncfusion ASP.NET Core project extension.

## Install the packages

Install these two NuGet packages:

- `Syncfusion.AspNetCore.EmojiPicker`
- `Syncfusion.AspNetCore.Themes`

In Visual Studio, open *Tools → NuGet Package Manager → Manage NuGet Packages for Solution* and install both packages. Or run this command in the Package Manager Console:

```text
Install-Package Syncfusion.AspNetCore.EmojiPicker
Install-Package Syncfusion.AspNetCore.Themes
```

## Register the tag helpers

Open `Pages/_ViewImports.cshtml` and add these two lines:

```cshtml
@addTagHelper *, Syncfusion.AspNetCore.Base
@addTagHelper *, Syncfusion.AspNetCore.EmojiPicker
```

## Add the theme and the script

Open `Pages/Shared/_Layout.cshtml`. Add the theme stylesheet and the Emoji Picker script inside the `<head>` element:

```cshtml
<head>
    ...
    <link rel="stylesheet" href="_content/Syncfusion.AspNetCore.Themes/styles/fluent2.css" />
    <script src="_content/Syncfusion.AspNetCore.EmojiPicker/scripts/sf-aspnetcore-emoji-picker.js"></script>
</head>
```

Replace `fluent2.css` with the theme that your application uses. The theme stylesheet can also come from a Syncfusion CDN.

## Register the script manager

In the same `_Layout.cshtml` file, add the script manager at the end of the `<body>` element:

```cshtml
<body>
    ...
    <ejs-scripts></ejs-scripts>
</body>
```

## Add the Emoji Picker

Open `Pages/Index.cshtml` and add the control. The control renders a button. Selecting the button opens the popup with the emoji palette.

```cshtml
@page
@model IndexModel

<ejs-emojipicker id="element"></ejs-emojipicker>
```

## Run the application

Start the application from Visual Studio. The Emoji Picker renders on the home page.

## See also

- [Emoji items and categories](emoji-items.md)
- [Events](events.md)
- [Appearance](appearance.md)
