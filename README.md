# OBSERVA

OBSERVA is an offline AI vision assistant for blind and low-vision users, built as a native Android app. Most AI vision apps assume the user can aim a camera at the thing that matters, and for a blind person that is the hard part. OBSERVA reverses the assumption: a small object-detection model runs continuously on the phone, warns the user about hazards around them, and then helps them orient toward what is there.

Everything safety-critical runs on the device. In practice the app lets a user:

- hear and feel warnings about people, vehicles, and large obstacles, with the direction they are in
- have signs and printed text read aloud
- hold a two-way spoken conversation across languages
- get heading and distance guidance to a saved destination
- control every feature by voice, TalkBack actions, or screen gestures, without looking at the phone

The demo build ships with no `INTERNET` permission, so camera images cannot leave the device. The whole app works in airplane mode.

![OBSERVA: an always-on camera loop feeds a YOLOv8n model on the phone's NPU, a hazard engine, and an output router that speaks, plays spatial audio, vibrates, and updates TalkBack and braille. OCR, live translation, orientation and voice control also run offline](docs/assets/overview.png)

## How it works

| Stage | What it does |
|---|---|
| **Camera loop** | CameraX delivers frames continuously at about 25 to 32 frames per second. |
| **Detector** | YOLOv8n (COCO, 80 classes, 320×320 input), exported to ExecuTorch, runs on the Qualcomm Hexagon NPU. If the NPU is unavailable, the app falls back to a CPU build of the same model automatically. |
| **Hazard engine** | Turns detections of people, vehicles, and large obstacles into hazards, with cooldowns and scene memory so the user is not flooded with repeats. |
| **Output router** | One router for every output, with a fixed priority: `HAZARD > NAVIGATION > OCR > MODE > INFO`. A hazard interrupts anything else. |
| **Outputs** | Speech, stereo-panned audio cues, directional vibration patterns, and a concise status line for TalkBack and braille users. |

Architecture notes: [`wiki/architecture/system-overview.md`](wiki/architecture/system-overview.md) · [`wiki/architecture/two-tier-inference.md`](wiki/architecture/two-tier-inference.md) · [`docs/implementation/MODEL_RUNTIME.md`](docs/implementation/MODEL_RUNTIME.md)

## What works today

Version 3.1.0, verified on a Galaxy S25 Ultra (Snapdragon 8 Elite) in airplane mode.

| Capability | Detail |
|---|---|
| **Hazard detection on the NPU** | About 2 to 3 ms per inference on the Hexagon NPU (HTP v79), roughly 10 to 15 times faster than the CPU path. |
| **Read signs** | On-demand OCR with ML Kit's bundled model. |
| **Live translation** | Listen, translate on the device, and speak in the target language. Over 40 languages, each downloaded once and then available offline. |
| **Orientation** | Real GPS and compass guidance to a destination, such as "Destination ahead-left, 40 meters. Turn slightly left", with honest confidence when GPS or compass is weak. |
| **Voice control** | Offline voice commands for every feature. |
| **Accessible by design** | Buttons are TalkBack-labeled, and the main actions are exposed as TalkBack custom actions. Screen gestures are enabled only when TalkBack is off, because a screen reader owns one-finger gestures. |
| **Runs in the background** | A foreground service with a persistent notification and a duty cycle that adapts to battery and temperature. |

Details: [`docs/implementation/OFFLINE_TRANSLATION.md`](docs/implementation/OFFLINE_TRANSLATION.md) · [`docs/implementation/GPS_ORIENTATION.md`](docs/implementation/GPS_ORIENTATION.md) · [`docs/implementation/OFFLINE_MAPS.md`](docs/implementation/OFFLINE_MAPS.md) · [`docs/ACCESSIBILITY_VALIDATION.md`](docs/ACCESSIBILITY_VALIDATION.md)

## Privacy by construction

The app is built in two flavors that share one application ID:

| Flavor | `INTERNET` permission | Purpose |
|---|---|---|
| `demoOffline` | **None** | The everyday build. It has no network capability at all. |
| `provisioning` | Yes | A one-time setup build used only to download language packs and area maps, which the offline build then uses. |

You can check it yourself:

```sh
adb install -r app-demoOffline-debug.apk
adb shell dumpsys package com.observa.app | grep -i INTERNET   # prints nothing
```

More in [`docs/PRIVACY_MODEL.md`](docs/PRIVACY_MODEL.md).

## Getting the NPU to work

Running a model on the Hexagon NPU of a retail phone was the hardest part of the project. Earlier attempts could not reach the NPU until one manifest line granted the app access to the vendor's DSP client library:

```xml
<uses-native-library android:name="libcdsprpc.so" android:required="false"/>
```

The app reports the NPU as active only after a real warm-up inference succeeds on the QNN backend. Otherwise it says it is running on the CPU. The full investigation is written up in [`docs/implementation/NPU_DEBUG_REPORT.md`](docs/implementation/NPU_DEBUG_REPORT.md).

## What it does not do yet

- **Doors, stairs, curbs, and crosswalks.** These are not COCO classes and would need a purpose-trained model.
- **Turn-by-turn street routing.** Navigation gives bearing and distance to a destination, not street-by-street routes or map tiles.
- **Physical braille display.** The app exposes braille-ready status through TalkBack, but no hardware display has been tested.
- **Full human sensory pass.** Audio panning, haptic patterns, and voice recognition in noise still need structured testing with users.
- **Battery, thermal, and memory profiling.** The adaptive duty cycle is unit-tested but not yet measured on a device under sustained load.

See [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md).

## Get the APK

Pre-built debug APKs for both flavors are attached to the [latest GitHub release](https://github.com/jose2505207-eng/observa/releases/latest). Use `app-demoOffline-debug.apk` for the airplane-mode walkthrough in [`docs/FINAL_DEMO.md`](docs/FINAL_DEMO.md).

## Build from source

```sh
./gradlew assembleDemoOfflineDebug    # the no-INTERNET APK
./gradlew assembleProvisioningDebug   # the one-time setup APK
./gradlew test                        # 190 JVM unit tests
./gradlew connectedAndroidTest        # instrumented tests, needs a device
```

Requires the Android SDK (set `sdk.dir` in `local.properties`) and a device or emulator with a camera. NPU acceleration needs a Snapdragon 8 Elite device; other arm64 devices use the CPU model. More in [`wiki/engineering/build-and-run.md`](wiki/engineering/build-and-run.md).

## Tech stack

| Layer | Technology |
|---|---|
| App | Kotlin, Jetpack Compose, CameraX |
| On-device inference | ExecuTorch, Qualcomm QNN (Hexagon NPU), XNNPACK (CPU fallback) |
| Model | YOLOv8n, exported with `scripts/export_detector.py` |
| OCR and translation | ML Kit on-device models |
| Speech and input | Android text-to-speech, on-device speech recognition, TalkBack |
| Location | Device GPS and compass through `LocationManager`, with no Play Services |

## Project memory

All project knowledge (vision, architecture, decisions, roadmap, and a running log) lives in [`wiki/`](wiki/README.md), which is the single source of truth. Start at [`wiki/index.md`](wiki/index.md). Team onboarding pages are in [`docs/wiki-ready/`](docs/wiki-ready/Home.md), and release history is in [`docs/RELEASE_NOTES.md`](docs/RELEASE_NOTES.md).
