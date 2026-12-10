# FrameForge

A video toolkit for editors and gamers. One app, five tools:

| Tool | What it does |
|---|---|
| **Scene Splitter** | Cuts a long video into separate scenes automatically |
| **Video Resizer** | Shrinks 4K / 2K videos to 1080p, 720p and more without losing the look |
| **Frame Interpolator** | Makes footage smoother with more frames per second |
| **Clip Maker** | Finds the best moments (loud and fast parts) of a long video |
| **Video Downloader** | Saves videos from YouTube, Instagram, TikTok, Facebook, X and more |

Made by **DREAMM** ([YouTube](https://www.youtube.com/@dreammxdishere) · [TikTok](https://www.tiktok.com/@iamnotdream18xd) · [Discord](https://discord.gg/mjYbZJgHP8)).

## Two versions

| Folder | Platform | Notes |
|---|---|---|
| [`desktop/`](desktop) | Windows 10/11 (64-bit) | Full version. Python + Tkinter, uses FFmpeg and RIFE (GPU interpolation) |
| [`android/`](android) | Android 10+ (phones and tablets) | Android Studio project. Same ffmpeg engine, CPU only. Tablet and phone layouts |

## Windows

Build the installer once (needs internet, about 15-20 minutes):

1. Open the `desktop` folder and double-click `build_installer.bat`.
2. Take `desktop/Output/FrameForge_Setup.exe`. It installs per user, no admin rights needed.

The installer is unsigned, so Windows SmartScreen may show "Unknown publisher". Click *More info* then *Run anyway*.

**Automatic builds on GitHub:** push a version tag and GitHub builds the installer and attaches it to a Release.

```
git tag v1.0.1
git push --tags
```

## Android

1. Install [Android Studio](https://developer.android.com/studio) and Python 3.12 (used at build time).
2. `File > Open` and choose the **`android`** folder (the one that contains `settings.gradle.kts`).
3. Android Studio > Settings > Build Tools > Gradle: set *Gradle JDK* to **21**.
4. Wait for the Gradle sync, connect a device with USB debugging, press **Run**, or use `Build > Build APK(s)`.

The APK appears in `android/app/build/outputs/apk/debug/`. More in [`android/README.md`](android/README.md).

## Privacy

FrameForge has no accounts, no analytics and no tracking. Your videos stay on your device. The only network traffic is what a tool needs: the links you give the downloader, and update checks for yt-dlp and gallery-dl on Windows.

Note: on Windows the TikTok downloader uses the third-party service tikwm.com, so the TikTok links you paste are sent to that service.

## Responsible use

Only download content you own or have permission to save. You are responsible for following each site's terms and your local law.

## Third-party software

FFmpeg, RIFE (rife-ncnn-vulkan), yt-dlp, gallery-dl, OpenCV, PySceneDetect, NumPy, Chaquopy and youtubedl-android. Each has its own license. If you publish builds of this project, check these licenses first (FFmpeg builds and youtubedl-android are GPL-licensed).
