# playcast-releases

# PlayCast

**Live multi-camera sports streaming for Windows, by Unleagued.**

PlayCast takes live video from your phones (or a USB camera), adds a live score overlay for your match, and sends the result to YouTube, Twitch or Facebook, or records it to a file on your PC.

> **Beta.** This is an early version. It works, but it is still being tested and improved. Please tell us what you find (see [Support](#support)).

## Download

**[Download the latest version](../../releases/latest)** — get the file named `PlayCast-Setup-<version>.exe` from the *Assets* list at the bottom of the release page.

Current version: **0.9.0 beta** · Windows 10 or 11 (64-bit) · about 26 MB

SHA-256 checksum of `PlayCast-Setup-0.9.0-beta.exe` (see [Check the download](#check-the-download-optional)):

```
DD0F294652374B8BA12E4BEB18CCB64E6966470B08B1B3408DA916E7436BA2A9
```

## What you need

- A Windows 10 or Windows 11 PC (64-bit).
- A graphics card with a video encoder and an up-to-date driver (NVIDIA, AMD or Intel). PlayCast uses it to encode video without slowing the PC. A PC without one still works, using Windows' built-in encoder, but it is slower.
- One or more cameras: a phone running the **PlayCast Android app** (or any camera app that can send SRT video, such as Larix Broadcaster), or a USB camera plugged into the PC.
- For phones: the phone and the PC on the same Wi-Fi network (or the PC's Wi-Fi hotspot), or a USB cable.
- For live streaming: an internet connection and a stream key from YouTube, Twitch or Facebook.
- For score overlays: a match set up on the Unleagued platform, and its match ID.

## Install

1. Run the downloaded `PlayCast-Setup-<version>.exe`.
2. **Windows may show "Windows protected your PC / Unknown publisher".** This beta is not digitally signed yet. Click **More info**, then **Run anyway**.
3. Allow the installer to make changes (it needs administrator permission to install for all users and to add a Windows Firewall rule, which lets your phones send video to the PC).
4. Finish the wizard. PlayCast starts from the Start menu or the optional desktop shortcut.

To update, just run a newer installer. It closes PlayCast, replaces it, and keeps your settings.
To remove PlayCast, use **Settings → Apps → Installed apps → PlayCast → Uninstall**.

## Quick start

### 1. Add a camera
1. In PlayCast, click **+ Add Camera**.
2. For a phone choose **Mobile / Hotspot (SRT)**. PlayCast shows a QR code and an address. In the PlayCast Android app, scan the code. In another SRT camera app (for example Larix: *Settings → Connections → New → Protocol SRT*), paste the address.
3. For a webcam or capture card choose **USB Camera**.
4. Your camera's picture appears in PlayCast. Click it to make it the camera that goes on air. With several cameras you can switch by clicking a different one.

### 2. Choose where the video goes
- **Live stream:** under **Stream Destination**, choose YouTube, Twitch or Facebook and paste your stream key.
- **Record to a file:** under **Recording**, tick *Record while live*, click **Browse**, and choose a name. Use `.mp4` or `.mkv`.
- You can do both at once.

### 3. Go live
Click **Go Live**. While running, the status bar shows the encoder in use (for example *NVIDIA NVENC (GPU)*). Click the button again to stop.

### 4. Add the score overlay
1. In your web browser, open **http://localhost:9001** (on the same PC).
2. Choose the **Sport** (cricket, volleyball, pickleball, table tennis, basketball or badminton).
3. Type the **Match ID** and click **Load Match**.
4. Click a layout tile. It appears on your video straight away and updates by itself as the match goes on.

### 5. Ads and banners (optional)
On the same page click **📺 Ads**.
- **Video ad:** plays a video file you choose, full screen, with its own sound, then returns to the match.
- **Banner:** shows an image large on the left and bottom while the match shrinks into the top-right corner.

Ads only work while you are live or recording. Use **Browse…** to pick the file, then **Start** and **Stop**.

## Check the download (optional)

To confirm the file is exactly the one we published, open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash .\PlayCast-Setup-0.9.0-beta.exe -Algorithm SHA256
```

The result must match the checksum shown above for that version.

## Troubleshooting

| Problem | What to try |
|---|---|
| The phone does not connect | Make sure the phone and PC are on the same network. Check that Windows Firewall allows PlayCast (the installer adds this). In PlayCast's *Connect Phones* box, pick the network address that belongs to your Wi-Fi. |
| "Could not open recording file" | Pick a folder you can write to, and a name ending in `.mp4` or `.mkv`. The message now includes the reason. |
| No score data on the overlay | Check the Match ID and that the match exists on Unleagued. Press **Load Match** again after the toss or when squads change if the data looks old. |
| Video is choppy | Use the 5 GHz Wi-Fi band or a USB connection, and update your graphics driver. |
| Anything else | Send us the log files from `%LOCALAPPDATA%\PlayCast\logs` (paste that into the File Explorer address bar). |

## Known limits of this beta

- The installer is not code-signed yet, so Windows shows an "unknown publisher" warning.
- Score data comes from the Unleagued platform; PlayCast needs an internet connection for it.
- Some sports' live data was added recently; tell us if a number looks wrong.
- The overlay page only works on the same PC that runs PlayCast.
- There is no automatic update yet: install the new version when we announce one.

## Privacy

PlayCast does not collect usage statistics. Your video goes only to the destination you choose, and the match data page talks to the Unleagued service to load scores. Log files stay on your PC.
Terms of use: [add link] · Privacy statement: [add link]

## Open-source components

PlayCast uses Qt, FFmpeg, libsrt, OpenSSL and Intel oneVPL under open-source licenses. The full notices are installed with the app (Start menu → PlayCast → *Third-party notices*). Source code for the LGPL and MPL components is available from their upstream projects, and on request from us.

## Support

- Questions and bug reports: [add support email or link]
- Please include the PlayCast version (shown in the window title), your Windows version, the type of graphics card, and the log files if you can.

© 2026 Unleagued
