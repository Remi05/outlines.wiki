### Installing Outlines

1. Download `outlines.zip` in the Assets section of the latest release from the [Releases page](https://github.com/Remi05/outlines/releases), or [click here](https://github.com/Remi05/outlines/releases/download/v0.2-alpha/outlines.zip).
2. Extract the downloaded `outlines.zip` folder.
3. In the extracted folder, right-click `installer.cmd` and select `Run as administrator`.
4. Wait for Outlines to finish installing, it should launch automatically. 
5. It is recommended to create a Desktop shortcut* for Outlines or pin it to the Taskbar/Start menu for easier access.

Note: You will be prompted to allow Outlines for permission to make changes to your device each time it is launched. This is normal and is due to Outlines needing permission to access the entire UIA tree. Declining will prevent Outlines from working properly. Outlines does not make any changes to your system other than creating new files in the Pictures directory when taking Snapshots. 

*Once installed, Outlines will be located at `C:\Program Files (x86)\outlines\OutlinesApp.exe`, DO NOT CHANGE ITS LOCATION, it is required to function properly due to permissions granted by being in the `C:\Program Files(x86)\` directory (see [UIA documentation](https://docs.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/user-account-control-only-elevate-uiaccess-applications-that-are-installed-in-secure-locations)).


### Selecting a UI element
You can select a UI element by **clicking** on it. 

To **avoid accidently invoking** the element in question, you can **hold the Left Control key down**, this will show a dimming layer capturing any involuntary input to UI below it.

### Targeting a UI element
You can target a UI element by **hovering** over it for a certain amount of time (75ms by default).

### Launching the app with a keyboard shortcut
1. Create a Desktop shortcut for the app.
    - Navigate to the install location (eg. C:\Program Files (x86)\outlines\).
    - Right-click OutlinesApp.exe -> Send to -> Desktop (create shortcut) 
2. Navigato to the Desktop.
3. Right-click the created shortcut -> Properties.
4. Select the "Shortcut" tab.
5. Click the "Shortcut key" field.
6. Press the key combination you'd like to use as shortcut (eg. Ctrl + Shift + I).
7. Click the "Apply" button. You can now close the window, the shortcut should be enabled.

*Note that if you delete the Desktop shortcut, the keyboard shortcut will be removed as well.