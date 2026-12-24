# Install on Windows

## Requirements and download

Use Windows 10 or later on x64. Download `Ondara-Desktop-Windows.zip` from [the releases page](README.md#get-the-package). Login requires
Microsoft Edge WebView2 Runtime, which Windows 11 already includes.

## Install and verify

1. Extract the complete ZIP to a folder you can write to.
2. Open `Ondara.exe` and check playback and login.
3. Restart it and confirm that you are still logged in.

Keep the extracted files together. The portable ZIP does not add a Start Menu entry.

## Update and uninstall

[Back up first](README.md#before-updating-or-uninstalling). Ondara checks for new versions by itself; see
[desktop updates](../desktop.md#updates-and-restore).

To uninstall, sign out if you want to remove saved credentials, then delete the extracted folder and any shortcuts. Profile data and music
outside it can remain.

## Common problems

Do not disable Windows security globally. For failed login, check WebView2 Runtime and the bundled helper. Include the
[desktop log](../desktop.md#logs-and-profiling) in a failure report.
