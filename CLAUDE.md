# SPLIT LAYOUT (read first)

This project was split into three independent repositories, siblings in one folder. The body of this file
below still uses the OLD paths of the monolith `audio_recorder`; translate them with this table.

| Old path (monolith)                          | New location |
|----------------------------------------------|--------------|
| `CMakeLists.txt`, `core/`, `gui/`, `platform/`, `app/`, `cmake/`, `gradle*`, `settings.gradle`, `build.gradle`, `packaging/`, `scripts/`, `tools/` (session_align, multi_capture), `keystore.properties.example` | `src-audio-recorder/` (same relative paths) |
| `audioengine/` (submodule `audio_engine`)    | `src-audio-recorder/audioengine/` (same path), now a submodule of `https://github.com/minervarr/src-audio-engine` |
| `framework/`, shared libraries `../Vk_Canvas_Lb_LAW`, `../vulkan_font_engine`, `../vk_compute` | siblings `../src-vulkan-canvas-engine`, `../src-vulkan-font-engine`, `../src-vulkan-compute-engine` (CMake variables `VK_CANVAS_DIR`, `FONT_ENGINE_DIR`, `VKC_DIR` still override) |
| `tests/` (flac_roundtrip_test, align_test, multi_test, multi_session_test) | `test-audio-recorder/tests/` |
| `CMakeLists.txt` test block (Debug only)     | `test-audio-recorder/CMakeLists.txt` (builds everything and registers the 4 tests) |
| `docs/*.tex`, `docs/manual/`                 | `doc-audio-recorder/` (`audit.tex`, `roadmap.tex`, `manual/`) |
| `README.md`, `CLAUDE.md`                     | `doc-audio-recorder/` |
| `.github/workflows/ci.yml`                   | `doc-audio-recorder/ci_original/ci.yml` (historical; needs rewriting for three repos) |
| `scripts/linux/build.sh --test`              | removed; use `ctest` from `test-audio-recorder` |
| engine tests (dsp_null_test, ..., audio_lean_proofs) that the monolith ran through the engine | `test-audio-engine` |

Build and test: `cmake -S test-audio-recorder -B build -G Ninja && cmake --build build && ctest --test-dir build`
(after `git -C src-audio-recorder submodule update --init --recursive`).

---

# CLAUDE.md

Entry brief for any Claude Code session at this project root. Read it first, then `docs/audit.tex` (findings and the phased roadmap) and `docs/roadmap.tex`.

## Project goal

**Audio Recorder** records from **USB Audio Class input devices** (USB audio interfaces, microphones, ADCs) on **Android and Linux**, straight over USB through libusb. It bypasses `MediaRecorder`, `AudioRecord`, ALSA mixing and PipeWire. Target: an audiophile who wants the highest format each interface offers, written without conversion, from one or several interfaces at once.

Sibling project: **Matrix Player** at `/home/nerio/code/minervarr/Matrix_Player`. It is the reference for the Linux build script, Arch packaging, udev rule, Gradle/NDK layout and engine integration. Do not copy its committed keystore or plaintext passwords.

## Current state

- C++ audio engine submodule `audioengine/` (repo `minervarr/audio_engine`). Zero Java in it. Not a Gradle module.
- Recording is **FLAC** (16/24/32-bit, bit depth taken from the device). There is no WAV writer. Playback opens WAV and FLAC.
- `core/session.{cc,hh}` is the process-wide audio session: capture, monitor, FLAC writing, playback. It is currently **single-device** (one USB driver, one recorder thread).
- `gui/` is the screen (`recorder_view.cc`) drawn with `framework/vk_canvas` (its `app_shell/` directory is the shell; the archived App_shell repo is gone) and `framework/vulkan_font_engine`; text is Sharp (`RasterFont`) and frames are drawn on demand (`FrameScheduler`). `gui/plat.hh` is the platform seam: USB devices, permissions, where recordings go, non-USB inputs.
- `platform/android/bridge.cc` implements the seam over JNI. The manifest activity is `android.app.NativeActivity`. The only project Java is `app/src/main/java/.../service/RecorderService.java` (USB connection and permission, microphone foreground notification, MediaStore insert).
- **Linux** (`platform/linux/`, root `CMakeLists.txt`): builds, starts and draws on Wayland. Direct USB opens by bus/address, so identical interfaces are told apart. `scripts/linux/build.sh`, a udev rule (`scripts/linux/70-audio-recorder-usb.rules`) and Arch packaging (`packaging/arch/`) exist. **Not yet verified on hardware**: the udev rule is not installed on the dev machine, so no real capture has run on Linux,. `makepkg` was run and produced a package (contents checked, not installed).
- **Multi-device**: `core/multi.{hh,cc}` records every attached interface at once, one FLAC per device (split at 8 channels), each tagged with device, channel labels, start/end time on a shared monotonic clock, measured drift, and loss counters. The UI has a "Record all interfaces" row when two or more are present. Only the hardware-free parts are tested.
- **Playing a multi-interface session in sync**: run `build/linux/session_align OUT_DIR <the session's .flac files>`. It writes copies with leading silence so every file starts at the same instant; samples are untouched. Remaining clock drift is reported in ms per hour.
- **Capture loss** is counted in the engine (`UsbAudioDriver::captureStats()`) and shown on screen. A file is bit-exact only when `LOST_BYTES` and `BAD_PACKETS` are both 0.
- Not in the native path: DfNet and parametric EQ. Those preferences are saved but do not change the signal.

Remaining gaps are in `docs/audit.tex`: no capture gain/mute or input selection, UAC2 rate ranges expanded only to standard rates, clock validity only logged, USB bandwidth is not pre-checked, `session_align` applies the start offset only (no drift correction, which would need resampling), no Android CI.

## Build

```bash
git submodule update --init --recursive
ANDROID_HOME=$HOME/Android/Sdk sh gradlew assembleDebug --no-daemon   # APKs: app/build/outputs/apk/debug/
```

The Gradle wrapper has no exec bit, so run it with `sh`. NDK 29.0.14206865, CMake 3.22.1 (from the SDK), `slangc` for shaders (found via `PATH`, `/opt/shader-slang*`, or `-DVCE_SLANGC`). ABI splits: arm64-v8a, x86_64.

Release signing reads `keystore.properties` (copy `keystore.properties.example`; never commit it). Without it the release APK is unsigned.

## Layout

```
audio_recorder/
├── core/                 session.{cc,hh}: capture, monitor, FLAC, playback (no OS headers beyond libs)
├── gui/                  recorder_view.cc, plat.hh (platform seam), recorder_ctl.hh
├── platform/android/     bridge.cc, android_main.cc, ui_min_text_size.gen.h
├── app/                  Gradle app, src/main/cpp/CMakeLists.txt, RecorderService.java, manifest
├── audioengine/          submodule: audio_engine (libusb UAC1/2 capture, FLAC, AAudio, ALSA, JACK)
├── framework/            submodules: vk_canvas (contains app_shell/), vulkan_font_engine
└── docs/                 audit.tex, roadmap.tex
```

## Conventions

- C++ for audio and UI, Java only where Android demands it (USB permission, foreground service, MediaStore). No Kotlin, no Compose, no view binding.
- `core/` and `gui/` include no JNI, NDK, ALSA or JACK headers. Platform differences go through `gui/plat.hh`.
- No third-party audio, networking or image libraries beyond the submodules.
- Dark/green palette, CMU Serif.
- Documentation is written as `.tex` files (rendering not required).
- Git: always use `git_wrapper` (`commit`, `push`, `save`), never plain `git commit` or `git push`. Commit engine changes in the `audioengine` submodule first; `git_wrapper push` pushes submodules before the parent. No Co-Authored-By trailer.
- Do not state a recording is bit-perfect unless the capture path reports zero loss.

## Permissions (manifest)

`RECORD_AUDIO`, `POST_NOTIFICATIONS`, `READ_MEDIA_AUDIO`, `READ_EXTERNAL_STORAGE` (max SDK 32), `WRITE_EXTERNAL_STORAGE` (max SDK 28), `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE`, `uses-feature usb.host` and `microphone` (both optional).
