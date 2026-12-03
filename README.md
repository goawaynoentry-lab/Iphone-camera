# ProCam 27 — Universal Pro Camera for Android

An Android camera application built with **Camera2 API** and **Jetpack Compose**, styled after the **iOS 27 Liquid Glass** camera interface and engineered with a runtime **Hardware Capability Probe** for compatibility across budget (`LIMITED`) and flagship (`FULL` / `LEVEL_3`) Android devices.

## Features

- **Universal Hardware Compatibility Probe**: Automatically inspects sensor capabilities at runtime and maps manual controls or safe fallbacks without crashing.
- **Manual Photo Controls**:
  - **Shutter Speed**: `1/4000s` to `1.0s` + `AUTO`
  - **Exposure**: Hardware `ISO` (`50`–`3200`) on manual sensors, automatic fallback to hardware `EV` compensation on `LIMITED` devices
  - **Aperture (`f/`)**: Multi-aperture optical switching when supported by hardware, or live optical `f/` readout
  - **Focus (`AF` / `MF`)**: Continuous Auto-Focus, Tap-to-Focus region metering, and Manual Focus distance slider (`∞` to Macro)
  - **Capture Formats**: `RAW` (`.dng` via `DngCreator`), `RAW + JPEG`, and `JPEG` saved to `DCIM/ProCam27`
  - **Zoom**: Smooth optical/digital zoom (`0.5×` to max sensor zoom) via `CONTROL_ZOOM_RATIO` (Android 11+) and `SCALER_CROP_REGION` fallback (Android 8–10)
- **Pro Video & Action Mode**:
  - **Action Mode Stabilization**: Engages `PREVIEW_STABILIZATION` (Android 13+) + `OIS`, falling back to `VIDEO_STABILIZATION_MODE_ON` + `OIS` on older devices
  - **Resolution & Quality**: `720p`, `1080p`, `4K` (filtered strictly to device-supported sizes)
  - **Frame Rate**: `24`, `30`, `60`, `120` FPS (filtered to hardware capabilities)
  - **Bitrate Tiers**: `STD (20 Mbps)`, `HIGH (50 Mbps)`, `PRO (100 Mbps)` HEVC encoding

## Project Structure

```text
ProCam27/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/procam27/
│       │   ├── CameraCapabilities.kt    # Runtime sensor & stream capability probe
│       │   ├── ProCameraController.kt   # Camera2 session, DNG RAW, MediaRecorder & Action Mode
│       │   ├── LiquidGlassTheme.kt      # iOS 27 Liquid Glass UI primitives & palette
│       │   ├── Ios27CameraScreen.kt     # Viewfinder, top pills, Pro manual tray & mode wheel
│       │   └── MainActivity.kt          # Runtime permissions & lifecycle host
│       └── res/values/strings.xml
├── build.gradle.kts
├── gradle.properties
└── settings.gradle.kts
```

## How to Build & Run

1. Open the `ProCam27` folder in **Android Studio** (Ladybug / Meerkat or newer).
2. Allow Gradle to sync dependencies (`compileSdk = 35`, `minSdk = 26`).
3. Connect an Android device (or emulator) with USB Debugging enabled and click **Run**.
