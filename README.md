# Vulpé's VRChat Profile Manager

**VRCPM** is a Windows desktop utility for managing and launching multiple VRChat launch profiles from one place. It starts VRChat's `launch.exe` directly in desktop mode, tracks each profile's instance number, and can optionally use separate local Windows accounts called "Isolation Profiles" to keep in-game settings apart and saved for later use.

[DOWNLOAD](https://github.com/vrc-vulpe/vrcpm-public/releases/download/0.3.1-beta/VRCPM_0.3.1-beta.zip)

CURRENT BUILD : `0.3.1 beta`

> **Beta software.** VRChat, Steam, and Easy Anti-Cheat behavior can vary between systems. Back up important profile data before making account changes.

## Features

- Create, edit, and remove named VRChat launch profiles.
- Assign a unique VRChat instance number to each profile (`--profile=N`). The next available number is suggested automatically and can be changed.
- Select several profiles and launch them sequentially in desktop mode with `--no-vr`. The next launch waits for the previous VRChat process to appear.
- Add optional launch arguments to each profile. Enter them on one line, separated by commas or spaces. For example: `-screen-width 1920, -screen-height 1080`.
- Optionally isolate in-game settings with a separate standard local Windows account for each profile.
- Switch the interface between English and French. English is the default, and the selection is saved between runs.
- Check GitHub Releases at startup and show a download link when a newer release is available.
- Open the activity log from the interface.

## Screenshots
<img width="1264" height="681" alt="VRChatProfileManager_X6iFs5DzNF" src="https://github.com/user-attachments/assets/bfb76b69-be99-45f7-9a28-176c3a30e78f" />
<img width="686" height="573" alt="image" src="https://github.com/user-attachments/assets/0f737b50-8bdf-47ef-8b00-52ce87c3fb5a" />


## Use cases

- Launch multiple VRChat instances without starting each one manually.
- Use separate VRChat instance numbers and launch arguments for different profiles.
- Keep VRChat in-game settings separate and saved between profiles by running each under its own app-managed Windows account called "Isolation profile".

## Installation

1. Download the latest Windows release from [GitHub Releases](https://github.com/vrc-vulpe/vrcpm-public/releases/).
2. Extract the complete release package to a folder. Keep the executable and its accompanying files together.
3. Install the **.NET 10 Desktop Runtime for Windows** if it is not already installed. Get it from Microsoft's [.NET 10 download page](https://dotnet.microsoft.com/download/dotnet/10.0).
4. Start `VRChatProfileManager.exe` and approve the Windows administrator prompt.
5. Make sure Steam is running. VRCPM detects `launch.exe` in common Steam locations; if it cannot find it, select the `launch.exe` in your VRChat installation folder.

VRCPM starts `launch.exe` directly after confirming that Steam is open. It does not launch VRChat through a Steam URL.

<img width="1879" height="879" alt="image" src="https://github.com/user-attachments/assets/21b1df76-0510-48cc-8a7e-c5308d13b9e8" />


## Documentation

### Profiles and instance numbers

Each profile stores its name, optional VRChat account label, instance number, launch options, and optional Windows-account association. Every profile must use a different instance number. VRCPM passes the number to VRChat as `--profile=N` and always adds `--no-vr`.

### Launch options

Enter launch arguments in the profile's **Launch options** field. Arguments can be separated with commas or spaces; use the syntax expected by VRChat and Unity. Example:

```text
-screen-width 1920, -screen-height 1080
```

### Windows isolation

The **Isolate in-game settings** option is enabled by default when adding a profile. When enabled, VRCPM creates and associates a standard local Windows account when the profile is saved. Launching the profile under that account gives it a separate Windows user profile and `HKCU` registry hive without switching the visible desktop session.

In the edit window, the option reflects whether an account is currently associated. Turning it off removes the linked account only if VRCPM can verify that the account was created and managed by the application. Windows retains the account's user-profile folder on disk after account deletion.

### Files used by the app

- Profile data: `%LOCALAPPDATA%\VRChatProfileManager\profiles.json`
- Language preference: `%LOCALAPPDATA%\VRChatProfileManager\language.txt`
- Activity log: `%LOCALAPPDATA%\VRChatProfileManager\activity.log`

## FAQ

### Does Steam need to be open?

Yes. VRCPM checks that Steam is running before launching VRChat, then starts the selected `launch.exe` directly.

### Can I launch several profiles at once?

You can select several profiles. VRCPM starts them one by one and waits up to 90 seconds for each VRChat process to appear before continuing. If a launch is not detected, it stops the queue and reports the issue.

### Do I need to isolate in-game settings for every profile?

No. Clear **Isolate in-game settings** when adding a profile to use the current Windows account settings. Without isolating them, in-game settings may be shared between VRChat instances.

### Does VRCPM store my VRChat password?

No. The optional VRChat account field is a label stored with the local profile; VRCPM does not ask for a VRChat password. Generated credentials for app-managed Windows accounts are stored in Windows Credential Manager, not in `profiles.json`.

### What happens when I delete a profile?

VRCPM deletes an associated isolation profile only when its generated account name and credential reference match the identifiers VRCPM created for that profile. It does not delete unrelated Windows accounts. Windows keeps the removed account's user-profile folder on disk.

### Does the app install updates automatically?

No. It checks GitHub Releases at startup and displays a download button when it finds a newer version. The button opens the release page in your browser.

## Security & Privacy

- VRCPM requests administrator privileges at startup because Windows account management requires them. It is required for isolating and saving in-game settings.
- Profile data, launch options, and logs are stored locally under the current Windows user's `%LOCALAPPDATA%` folder.
- The app does not collect or transmit VRChat credentials. The optional VRChat account field is stored locally as profile information.
- Passwords generated for app-managed Windows accounts are stored in Windows Credential Manager. The profile JSON contains the account association and credential reference, not the password.
- The app contacts the public GitHub Releases API to check for updates. It opens GitHub in the default browser only when the user selects **Download**.
- Removing a whole profile cannot remove a Windows account unless VRCPM verifies that the account belongs to that profile and was created by VRCPM as an isolation profile.

## Changelog

### 0.3.1 beta

- Added the **Support this project!** link to the app footer.
- Fixed profile details refreshing immediately after edits.
- Added a seasonal **Happy New Year!** greeting shown from January 1 through January 8.

### 0.3.0 beta

- Added English and French interface languages, with English as the default and the selected language saved between sessions.
- Refreshed the interface with a dark theme, compact top bar, cyan action buttons, and a redesigned profile table.
- Added flag icons to the language selector and refined button hover states.
- Improved the update banner's download button contrast.

### 0.2.1 beta

- Added per-profile launch options.
- Improved the profile dialog layout and button sizing.

### 0.2.0 beta

- Added GitHub release checks and a download link for newer versions.
- Added profile-linked Windows account isolation controls.
