# How To Build Coordinate Toolkit

HarmonyOS smart watch codelab for offline coordinate conversion with Map Kit: one card per city (Beijing, Shanghai, Guangzhou, Chengdu) shows the WGS84 input, the GCJ02 result of `map.convertCoordinateSync`, the offset in meters from `map.calculateDistance`, and what `map.rectifyCoordinate` returns. Tap the card to move to the next city. No map view and no AppGallery Connect setup. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`map`, `mapCommon`), Ability Kit, Basic Services Kit, Performance Analysis Kit (`hilog` in the ability) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.GET_NETWORK_INFO` (declared; the conversion calls do not need them) |
| Bundle name | `com.hmosdemos.wearable.how_to_build_coordinate_toolkit` |
| Tested on | Huawei Watch 5 |
| Tests | Template Hypium tests only (`entry/src/test/`, `entry/src/ohosTest/`) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Checks `canIUse('SystemCapability.Map.Core')`, loads cities, renders the card, tap for next city |
| `entry/src/main/ets/conversion/CoordinateConverter.ets` | `convertCity` (sync + distance), `convertCityAsync` (promise variant, not called by the UI), `rectifyCity`; result holder classes |
| `entry/src/main/resources/base/element/string.json` | `cities_data`: the city list as a JSON string, read with `getStringByNameSync`; labels and hints |

## How the conversion works

- Direction is always `CoordinateType.WGS84` to `GCJ02`. The offset is only meaningful inside mainland China; add cities there to `cities_data`.
- `rectifyCoordinate` needs a context and returns the input unchanged unless the device has an active routing location; errors are shown as `error <code>`.
- Without `SystemCapability.Map.Core` (often the case on the wearable emulator image) the page shows an "unsupported" message instead of the card.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep the `canIUse` guard before any Map Kit call.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
