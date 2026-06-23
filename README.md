# WhatsApp Client for BlackBerry 10
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg)](LICENSE) [![Platform](https://img.shields.io/badge/Platform-BlackBerry%2010-000000?logo=android&logoColor=white)]() [![Release](https://img.shields.io/github/v/release/Maximo1998/whatsapp-bb10-client)](https://github.com/Maximo1998/whatsapp-bb10-client/releases) [![Buy Me A Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-%23FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/maxlakh1m)


An Android app that runs on BlackBerry 10's Android runtime, connecting to a self-hosted WhatsApp server bridge.

## Requirements

- BlackBerry 10 device with Android runtime (BB10.3+)
- A running instance of [whatsapp-bb10-server](https://github.com/Maximo1998/whatsapp-bb10-server)
- An active WhatsApp account

## Installation

1. Download the latest `app-debug.apk` from [Releases](https://github.com/Maximo1998/whatsapp-bb10-client/releases)
2. Transfer the APK to your BlackBerry 10 device
3. In BB10 settings, enable **Allow apps from unknown sources**
4. Open the APK to install it

> **Note:** BlackBerry 10 does not support in-place APK updates. To update to a newer version, uninstall the current version first, then install the new one. The app will notify you when an update is available.

## First-time Login

1. Open the app
2. Enter your **phone number** with country code (e.g. `447935670297` for a UK number)
3. Enter your **server URL** (e.g. `https://your-server.com`) — must use HTTPS
4. Tap **Login**
5. On first login, open `https://your-server.com/login` in a browser and scan the QR code with the WhatsApp app on your main phone
6. Once the QR is scanned, the BB10 app will log in automatically

On subsequent launches the app reconnects automatically using the saved session.

## Features

- Send and receive text messages (individual and group chats)
- View images and stickers
- Play videos
- Reply to messages (quoted replies)
- React to messages with emojis
- Copy message text
- OTA update notifications — the app checks for new versions on startup

## Building from source

```bash
git clone https://github.com/Maximo1998/whatsapp-bb10-client.git
cd whatsapp-bb10-client
./gradlew assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk
```

## Server

You need a running instance of [whatsapp-bb10-server](https://github.com/Maximo1998/whatsapp-bb10-server) with a public HTTPS endpoint.

## Credits

Based on [NovelProfessor's whatsapp-client-android](https://github.com/NovelProfessor/whatsapp-client-android).
