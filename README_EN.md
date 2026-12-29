<div align="center">

# Samsung Firmware Downloader

**Enter a model and region code, get the latest official firmware — download, decrypt and extract in one go.**

Android and Windows · no account needed · download firmware without a PC

[简体中文](README.md) · **English**

Android 8.0+ · Windows 10 / 11 · APK 3.0 MB

<br />

<a href="https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/tag/v0.1.6"><img src="docs/buttons/btn-android-en.png" width="180" alt="Download APK" /></a>&nbsp;&nbsp;<a href="https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/tag/windows-v1.5.11"><img src="docs/buttons/btn-windows-en.png" width="180" alt="Download EXE" /></a>

<p>
<img src="docs/screenshots/android-home.png" width="18%" />&nbsp;<img src="docs/screenshots/android-download.png" width="18%" />&nbsp;<img src="docs/screenshots/android-info.png" width="18%" />&nbsp;<img src="docs/screenshots/android-history.png" width="18%" />&nbsp;<img src="docs/screenshots/android-about.png" width="18%" />
</p>

</div>

---

## What it is

A small tool for finding and downloading firmware. You type your phone's model and region code; it looks up the matching package on Samsung's servers — version, file size, Android version, security patch level, official changelog — then downloads it, decrypts it and extracts it, leaving you with a ZIP you can flash straight away.

The Android build runs on the phone itself, so you don't need to keep a PC switched on. The Windows build gives you a bigger window and a one-click button to boot into download mode.

Neither build requires an account, and neither collects any data.

## What it does

**Finding firmware**

- Look up the current release by model + region code, e.g. `SM-S9380` + `CHC`
- Full history list — every published build for that model
- Each build is tagged with its **BIT** and whether it can be **downgraded**, so you know if a rollback is possible without digging through forums
- Firmware details: version, file name, size, Android version, security patch date, official Samsung changelog

**Downloading firmware**

- Resumable — survives a dropped connection, backgrounding the app, or the screen turning off
- Pause / resume / cancel, from the app and from the notification
- Live progress, speed and time remaining
- Optional multi-threaded download (2 / 4 / 6 / 8 connections, off by default, falls back to a single connection automatically)
- Decrypts automatically when the download finishes, producing a usable ZIP
- Extract afterwards if you want the flashable files right away

**Everything else**

- **Firmware alerts**: watch a model in the background and get a notification when Samsung publishes a new build
- 9 theme colours, follows the system light/dark setting
- In-app update check that takes you to the download page

## How to use

**Android**

1. Enter the model (e.g. `SM-S9380`) and region code (e.g. `CHC`)
2. Tap **Check for update** — the version fills in and the firmware details appear below
3. Tap **Download** and pick a folder
4. It decrypts automatically when finished, then asks whether to extract

**Windows**

<img src="docs/screenshots/windows.png" width="88%" />

Same flow. Log on the left, download progress in the bottom-right corner; multi-threading, auto-decrypt and auto-extract each have a switch. Since v1.5 there is also a **Reboot to download mode** button, so you don't have to hold the volume keys.

## Download

| Platform | File | Size |
| --- | --- | --- |
| Android 8.0+ | [SamsungFirmwareDownloaderAndroid-v0.1.6.apk](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/download/v0.1.6/SamsungFirmwareDownloaderAndroid-v0.1.6.apk) | 3.0 MB |
| Windows 10 / 11 | [SamsungFirmwareDownloaderWindows-v1.5.11.exe](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/download/windows-v1.5.11/SamsungFirmwareDownloaderWindows-v1.5.11.exe) | 2.4 MB |

Click a file name to download it directly. Every past build lives in [Releases](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases); the Latest tag there tracks the Windows build only, and the newest Android package is under [v0.1.6](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/tag/v0.1.6).

On Android you'll need to allow installing from unknown sources. The Windows build targets .NET Framework 4.8, which ships with Windows 10/11 by default.

## Notes

- **You choose where files go.** The Android build uses the system file picker, so it never asks for full storage access.
- **Extraction needs folder access.** Downloading alone works with any folder you pick; extracting requires granting access to that folder.
- **Allow notifications** if you want to see download progress and firmware alerts.
- **In-app updates** read `update-android.json` and `update-windows.json` from this repository and send you to Releases. Neither platform allows silent installation, so you confirm the install yourself.

## Changelog

### Android v0.1.6

- **Firmware image extraction**: The new Extract tab exports images such as `boot.img`, `init_boot.img`, and `super.img` from online or local firmware, depending on what the firmware contains. It can export `super.img` as a file but does not unpack its internal dynamic partitions.
- **Firmware packages and individual files**: Supports `AP`, `BL`, `CP`, `HOME_CSC`, and `CSC`. Export the whole `tar.md5`, or search, select individual files, or select all. Local sources include firmware ZIPs, individual `tar.md5` packages, and images. Add multiple local files at once and remove them individually.
- **Extraction progress and output**: Choose an output directory, check available space before extraction, and view or cancel package listing. Results show the exported files, total size, and elapsed time, with a shortcut to the output folder. Online extraction reads only the necessary ranges when the format allows it; some compressed packages still require sequential reading.
- **Bottom navigation**: A floating glass bar with Home, Extract, Settings, and About tabs adapts to light and dark themes.
- **Home and favorites**: Check for updates before downloading; the download button highlights when a downloadable version is found. Version history and firmware details sit side by side. Tap inline model and region suggestions to fill them in, use the yellow star to save a favorite, and open the favorites list from the header. Firmware update reminders remain available.
- **Download panel**: A draggable in-app panel replaces the duplicate home progress bar. It opens expanded, collapses or expands with a tap on its title, and plots live download speed. Preview and switch between Frosted Widget, Neon HUD, and Aurora styles in Settings.
- **Reliability**: Fixed the download panel lingering after cancellation from a notification and the bottom button being clipped when the firmware changelog was expanded. Interrupted decryption can resume where supported, without downloading a fully downloaded package again.

### Android v0.1.5

- Added estimated time remaining, shown in the app and the notification
- Fixed duplicate download tasks and state restore after Activity recreation
- Downloads now use SAF exclusively; all storage permissions removed
- Hardened pause, resume and temp-file cleanup during decryption
- Fixed the Android build picking up Windows updates

### Android v0.1.4

- New versions found by the monitor now fetch firmware details up front
- Added BIT detection, shown in the history list
- Added a downgrade-possible indicator for each build

### Windows v1.5.11

- Fixed overlapping controls, a covered progress bar and clipped buttons on 200% displays: the high-DPI switches are now enabled in-process, so the single exe needs no `.exe.config` and scales correctly from the first launch
- Resizing, maximising and restoring now scales the whole UI proportionally — fonts, row heights, spacing, buttons and custom-drawn corners / progress bar all follow instead of only the Dock.Fill areas stretching
- Eliminated flicker while resizing, maximising and restoring: whole-window double buffering, repainting frozen during relayout and flushed once afterwards, and instant relayout on maximise/restore instead of waiting for the debounce
- All dialogs scale with DPI and are clamped to the working area; high DPI / small screens no longer push the window off-screen through MinimumSize; rounded input padding and border scale with DPI and window zoom

### Windows v1.5.6

- Added Copy Log / Clear Log / Clear Cache buttons above the log panel (they were defined before but never added to the UI)
- Clear Log empties the log box and today's log file
- Clear Cache removes the legacy latest.log, old Backend folder, old settings backups and temp files; downloaded firmware, current settings, today's log and .parts resume chunks are kept

### Windows v1.5.5

- HTTP 403 after a network switch now refreshes credentials and retries automatically; 401 and 403 are both treated as expired auth, so clearing cache or restarting is no longer needed
- Multi-thread part retries 3 -> 8, and finished bytes are kept for Range resume instead of deleting the part
- Concurrent 401/403 triggers a single nonce refresh; other threads reuse the new credentials
- Failure across several parts is reported as a readable reason instead of "one or more errors occurred"
- Download timeouts relaxed to 60 s / 120 s
- Logs are split into daily files under Logs\yyyy-MM-dd.log, kept 30 days with automatic cleanup, 5 MB per day

### Windows v1.5.4

- Every retry after an interruption is now written to the log: "Download interrupted, retry 3/12: reason" for single-thread, "Part 5 interrupted, retry 2/3: reason" for multi-thread
- The status line shows "Retrying 3/12" while a retry is in progress
- After a download finishes or fails, a summary line reports how many retries happened in total
- When retries are exhausted the error message carries the count, and the log is mirrored to %LOCALAPPDATA%\LaobaiSamloader\Logs\latest.log

### Windows v1.5.3

- The version in the window title is now generated from the app version constant instead of being hard-coded, so it can no longer drift from the real version
- The about dialog builds its app name and version the same way, and shows the English name in the English UI

### Windows v1.5.2

- Layout reverted to the v1.3 skeleton: both cards use Dock.Fill, the per-card scroll container is gone, so controls no longer overlap and the progress bar is no longer covered
- The language / theme / about buttons in the header are laid out in a table row and stay centred at every scaling level
- DPI scaling is now applied incrementally, so moving the window between monitors no longer compounds the scale

### Windows v1.5.1

- Fixed the 1px dark line around the window edge (it followed the system theme and looked heavy with several windows open)
- Border colour now follows the window background; the title bar follows the dark theme
- Native high-DPI rendering (PerMonitorV2) — text and controls are no longer bitmap-stretched
- The progress bar no longer collapses into a dot at low percentages and is no longer clipped by its card

### Windows v1.5

- Added BIT detection and downgrade-possible indicators
- Added a one-click reboot-to-download-mode button
- Fixed decrypt/extract/completion dialogs appearing in the top-left corner after minimising

## Scope

This tool is only meant for looking up and downloading publicly available Samsung firmware.

Do not use it for anything unlawful, infringing, licence-bypassing or that weakens a device's security model. Flashing carries risk; any device damage or data loss is your own responsibility.

Full terms: [DISCLAIMER.md](DISCLAIMER.md).

## Credits

The approach to firmware lookup and download comes from the open-source **Samloader** project (GPL-3.0). The Android build is a native reimplementation.
