# How To Make Sound-Wave

Smart wearable (HarmonyOS watch) codelab for Canvas sound wave animations. An `ArcSwiper` holds two full-screen pages: a linear wave of purple bars that scrolls in from the right, and a circular wave of yellow radial bars around a ring. Each page has a "Change Mode" `ArcButton` that switches between Live (one new random sample every 100 ms, oldest dropped) and Random (the whole wave regenerated every 100 ms). Samples come from Crypto Architecture Kit random bytes; there is no microphone input. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with two components |
| SDK | Target HarmonyOS 5.1.0(18), compatible 5.0.2(14) (`build-profile.json5`) |
| Kits | ArkUI (`Canvas`/`CanvasRenderingContext2D`, `ArcSwiper`, `ArcButton` from `@ohos.arkui.advanced.ArcButton`), Crypto Architecture Kit (`cryptoFramework.createRandom`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_make_sound_wave` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `ArcSwiper` with the two wave components |
| `entry/src/main/ets/components/LinearWaveAnimation.ets` | Canvas + mode label + `ArcButton`; owns the 100 ms interval for the linear wave |
| `entry/src/main/ets/components/CircularWaveAnimation.ets` | Same structure for the circular wave |
| `entry/src/main/ets/viewmodel/WaveVM.ets` | Linear wave drawing: bar width 5, gap 1, bar count from canvas width, height normalized to canvas height |
| `entry/src/main/ets/viewmodel/CircularWaveVM.ets` | Circular wave drawing: 60 points, base radius = canvas width / 4, bar length normalized to the radius |
| `entry/src/main/ets/utils/getRandomValue.ets` | Secure random float in [0, 1) from 4 random bytes (returns 1 on error) |

## How the drawing works

- Each view model owns its `CanvasRenderingContext2D`. `start()` must run in the canvas `onReady`, because it reads `context.width`/`height` to size the wave; drawing before that uses a 0 x 0 canvas.
- `addData(value)` appends one sample (0..100) and redraws; `random()` replaces all samples; `clear()` empties the buffer when switching back to Live.
- Values are 0..`maxValue` (100); `minValue` (1) is drawn for zero samples. Colors are set once in `start()` (`fillStyle` `#7F00FF`, `strokeStyle` `#FFFF33`).
- To feed real audio, call `addData()` with a 0..100 amplitude instead of `getRandomValue() * 100` in the components.
- Both swiper pages are built at once, so both intervals run from launch; the components do not clear them in `aboutToDisappear`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep drawing logic in the view models and timers in the components.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
