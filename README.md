# shift-login-booth

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![license](https://img.shields.io/badge/license-MIT-green)

A full-screen kiosk for the shared terminal that resets itself after every picker and has an operator fallback. Workers start a shift on a shared handheld by showing their face rather than typing a badge number.

> Still being filled in. The roadmap below is what I intend to do next.

## Features

- Full-screen, keeps the screen on
- Timer-driven reset between people
- Operator PIN fallback
- Counts failures and hands over to a person

## Quick start

- [ ] Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.78 | similarity needed to count as the same picker |
| `Policy.LIVENESS` | 0.50 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 5 | seconds before the same picker can trigger again |
| `Policy.MAX_FAILS` | 4 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `KioskController.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

## Roadmap

- [x] Full-screen, keeps the screen on
- [ ] Device-owner lock task mode
- [ ] Attract screen with rotating instructions
- [ ] Remote reset over MQTT
- [ ] Accessibility pass (large text, voice prompts)

## Related

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

If a face check is only one step in your onboarding (ID scan, liveness, then match), the [idv-agent](https://github.com/faceonlive/idv-agent) repo chains those together on the server side.

## License

MIT. See `LICENSE`.
