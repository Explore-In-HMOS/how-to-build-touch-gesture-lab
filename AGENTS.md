# How To Build Touch Gesture Lab

HarmonyOS smart watch codelab that collects ArkUI gesture examples behind an `ArcList` menu: a multi-touch page that lists every finger from `onTouch`, single gestures (double tap, repeating long press, pan, two-finger pinch, rotation, vertical swipe with speed and angle), a sequential group (long press then pan), a parallel group (rotation and pinch together) and a custom exclusive group (tap, long press, pan) that inspects `fingerInfos` in `onGestureJudgeBegin` and rejects more than two fingers. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `@Provide`d `NavPathStack` and a router map |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (gestures, `GestureGroup`, `onTouch`, `ArcList` from `@ohos.arkui.ArcList`, `ArcButton` from `@ohos.arkui.advanced.ArcButton`, `ComponentContent`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Dependencies | None (no OHPM packages) |
| Tested on | Huawei Watch 5, DevEco Studio emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; `ArcList` of the 10 demos, `pushPathByName(pageName)` |
| `entry/src/main/ets/pages/MultiTouchPage.ets` | `onTouch` on touchscreen source, shows all touch points |
| `entry/src/main/ets/pages/TapGesturePage.ets`, `LongPressGesturePage.ets`, `PanGesturePage.ets`, `PinchGesturePage.ets`, `RotationGesturePage.ets`, `SwipeGesturePage.ets` | One gesture each |
| `entry/src/main/ets/pages/SequentialCombinedGesturePage.ets` | `GestureGroup(GestureMode.Sequence, LongPress, Pan)` |
| `entry/src/main/ets/pages/ParallelCombinedGesturePage.ets` | `GestureGroup(GestureMode.Parallel, Rotation, Pinch)` |
| `entry/src/main/ets/pages/CustomGesturePage.ets` | `GestureGroup(GestureMode.Exclusive, ...)` plus `onGestureJudgeBegin` |
| `entry/src/main/resources/base/profile/router_map.json` | `NavDestination` routes: name, source file, `<Name>Builder` function |

## How it works

- Each demo page is a `NavDestination` exported through a `@Builder` named `<PageName>Builder`, registered in `router_map.json`. A new demo needs a page, a router map entry and a `buttonInfos` entry in `Index.ets`.
- Every demo page returns `true` from `onBackPressed` so the system back swipe does not fight the gestures; the top-edge `ArcButton` labelled "back" calls `pathStack.clear()` instead.
- The back button sits in an overlay column; keep `hitTestBehavior(HitTestMode.Transparent)` on such overlays so gestures still reach the content below.
- Pinch, rotation and the parallel group need two fingers; test them on a device or with the emulator's multi-touch input.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (API 21 SDK); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
