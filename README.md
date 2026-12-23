# MicFlow

**Your voice. Your headphones. Everywhere.**

MicFlow is an Android utility that helps Bluetooth headset microphones work more seamlessly when recording in other apps.

When MicFlow is enabled, it monitors Android's audio-recording state. When another app starts recording, MicFlow asks the connected Bluetooth headset to activate its voice-recognition audio path. When recording stops, MicFlow releases that path so normal audio can resume.

## Features

- **Bluetooth microphone routing** — requests the connected Bluetooth headset's voice-recognition audio path while an app is recording.
- **Automatic activation** — runs in the background and reacts to Android's recording-state callbacks.
- **Automatic deactivation** — releases the headset audio path after recording stops.
- **Disconnect handling** — stops MicFlow when the connected Bluetooth headset disconnects.
- **Quick manual control** — start or stop MicFlow from its main screen or its persistent notification.

## How it works

MicFlow uses Android's audio-recording callbacks to detect when an app is actively recording. It does not provide a replacement microphone or inject audio into another app. Instead, it requests the Bluetooth headset's voice-recognition audio route through Android's Bluetooth headset profile.

This approach depends on Android's audio behaviour, the phone manufacturer's implementation, the headset's Bluetooth profile, and the app doing the recording. Compatibility can therefore vary between devices and apps.

## Requirements

- Android 12 (API 31) or later.
- A Bluetooth headset or earbuds that support the Bluetooth Hands-Free Profile (HFP).
- Microphone, Nearby devices / Bluetooth, and notification permissions as requested by Android.

AirPods may work as Bluetooth headsets when connected to Android, but MicFlow is not affiliated with or endorsed by Apple.

## Installation

Install the APK produced by the project's build workflow. Android may ask you to allow installation from the app or browser used to download the APK.

After installation:

1. Connect your Bluetooth headphones.
2. Open MicFlow and grant the requested permissions.
3. Tap **Start**.
4. Open the app where you want to record.
5. Tap **Stop** in MicFlow or its notification when you no longer want MicFlow running.

MicFlow also stops when it detects that the connected headset has disconnected. Reconnect the headset and start MicFlow again when needed.

## Build from source

### Toolchain

- JDK 17
- Gradle 8.7
- Android SDK Platform 34
- Android Gradle Plugin 8.5.2
- Kotlin Android plugin 1.9.24

From the `MicFlow` project directory, run:

```bash
gradle assembleDebug
```

The debug APK is generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

The repository also includes a GitHub Actions workflow for building the debug APK.

## Permissions

MicFlow requests Android permissions for:

- Microphone recording state / microphone access.
- Bluetooth device connection.
- Audio settings.
- Notifications.
- Foreground service operation.

Android permission prompts and background-service restrictions may differ by Android version and device manufacturer.

## Current project status

MicFlow is an actively developed utility. The current implementation focuses on the first audio-routing method and automatic start/stop behaviour. Device and app compatibility should be tested before relying on it for important recordings.

## Roadmap

- Refine the interface and app identity.
- Improve headset connection and disconnection handling.
- Test compatibility across more Android devices and recording apps.
- Document known device-specific behaviour.
- Publish versioned releases with clear change notes.

## Contributing

Bug reports and compatibility notes are welcome. When reporting an issue, include:

- Phone manufacturer and model.
- Android version.
- Bluetooth headset model.
- App in which recording was tested.
- What happened and what you expected to happen.

## Disclaimer

MicFlow is an independent community project. It is not affiliated with, endorsed by, or sponsored by Apple, WhatsApp, Snapchat, Anthropic, or other third-party app developers. Product and company names are used only to identify compatibility targets.
