# MicFlow

**Your voice. Your headphones. Everywhere.**

MicFlow is an Android utility that helps you record in other apps using your Bluetooth headset microphone. It waits in the background, switches the headset mic on when a recording starts, and releases it when the recording stops so your music can return to normal.

## Features

- **Automatic mic switching:** turns the headset mic path on only while an app is recording.
- **Auto-start:** starts when a Bluetooth headset connects. You can turn this off in Settings (gear icon).
- **Auto-stop:** stops when the headset disconnects.
- **Manual control:** Start and Stop on the main screen, and Stop in the notification.
- **Status at a glance:** shows the connected headset, with a glow that ripples faster while the mic is live.
- **Custom look:** animated sky gradient, MicFlow app icon and status bar icon.

## How it works

MicFlow watches Android's audio-recording state. When a recording begins, it asks the headset to open its voice-recognition audio path through the Bluetooth headset profile. It leaves this alone if the phone is already in a call.

MicFlow does not record, save or upload audio, and does not request internet access. It does not inject audio into other apps, so results depend on your phone, headset and the recording app.

## Requirements

- Android 12 or later.
- A Bluetooth headset or earbuds with a microphone (Hands-Free Profile).
- Microphone, Nearby devices and Notification permissions.

Wired earphones are not supported.

## Getting started

1. Install the APK. Android may ask you to allow installs from your browser or file app.
2. Open MicFlow once and allow the permissions.
3. Connect your headset. MicFlow starts automatically, or tap **Start**.
4. Record as usual in your other app.

## Troubleshooting

- **First words cut off:** the headset mic takes a moment to open. Pause briefly before speaking.
- **Does not auto-start:** check the Settings toggle and permissions, then reconnect the headset. Force-stopping the app blocks auto-start until you open it again.
- **Stops in the background:** set MicFlow's battery usage to **Unrestricted**.
- **Music sounds different while recording:** this is expected with Bluetooth headset mics.
- **"App not installed" when updating:** uninstall the old version first. Debug builds from GitHub Actions can be signed with a different key each time.

## Building

The GitHub Actions workflow (`.github/workflows/build.yml`) unzips `MicFlow.zip` and builds a debug APK. Download it from the **MicFlow** artifact of a successful run.

To build locally, use JDK 17, Gradle 8.7 and Android SDK 34, then run this inside the project folder:

```bash
gradle assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Reporting issues

Include your phone model, Android version, headset model, the app you recorded in, and what happened.

## Disclaimer

MicFlow is an independent project and is not affiliated with or endorsed by Apple, WhatsApp, Snapchat, Anthropic or other third parties.
