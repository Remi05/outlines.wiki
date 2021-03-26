# How it works

Redlines displays a borderless and titlebar-less transparent window above all other apps on which it renders useful UI properties. It obtains those UI properties using [Windows UI Automation](https://docs.microsoft.com/en-us/dotnet/framework/ui-automation/ui-automation-overview) APIs. Whenever the user clicks or hovers at a location for a period of time, Redlines queries the UI element at that location on the screen and presents its properties.

# Tech Stack

## C#
- Great Visual Studio integration
- Fast development speed
- Great testability (test framework + VS integration)
- Good CI pipelines options (can be built from GitHub Actions)

## Windows Forms
- Allows for transparent windows
- Easy to hide window titlebar and border
- Easy to hide app from taskbar
- Easy to add system tray icon
- (Low-level) Win32 APIs access

## UIA (Windows UI Automation)
- Allows for fetching elements from cursor position
- Allows for obtaining element position and dimensions
- Allows for obtaining text element properties (font family, font size, font weight, foreground color)

## .NET Framework