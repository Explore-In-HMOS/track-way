# TrackWay

Smart watch travel helper. A login page accepts a mock username/password or Huawei ID (Account Kit), then a 2x2 grid opens: a static weather tile, a Map Kit page with the user's location and two mock stops nearby, a trip logger that saves trips as calendar events (Calendar Kit) and lists them, and a "PNR to QR" page that turns a typed ticket code into a QR code with Scan Kit. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `PageMap` builder in `LoginPage` |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Map Kit (`MapComponent`), Location Kit, Account Kit (`authentication`), Calendar Kit (`calendarManager`), Scan Kit (`generateBarcode`), Image Kit, Ability Kit |
| Permissions | `ohos.permission.READ_CALENDAR`, `APPROXIMATELY_LOCATION`, `LOCATION` (`module.json5`). `EntryAbility` also requests `WRITE_CALENDAR`, which is not declared |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/entryability/EntryAbility.ets | Loads `pages/LoginPage`, requests calendar permissions, creates the `CalendarManager` |
| entry/src/main/ets/pages/LoginPage.ets | Login form, Huawei ID `ArcButton`, `Navigation` host and route map |
| entry/src/main/ets/pages/HomePage.ets | Grid: weather, map, trip, PNR tiles |
| entry/src/main/ets/pages/MapPage.ets | Map, current location marker, mock metro and bus stops |
| entry/src/main/ets/pages/TripLoggerPage.ets, viewmodel/TripViewModel.ets | Trip form; events titled `Trip: <from> -> <to>` |
| entry/src/main/ets/pages/PnrPage.ets, viewmodel/PNRViewModel.ets | PNR input and QR generation |
| entry/src/main/ets/viewmodel/LoginViewModel.ets | Mock login and Huawei ID sign-in |
| entry/src/main/ets/model/, service/, view/ | Data classes, `BarcodeService` and leftover views (`PNRView.ets`, `QRPreview.ets` are empty files) |

## Before it runs

- `module.json5` metadata `client_id` holds the AppGallery Connect client ID of the original project. Replace it with your own app's client ID, and keep `bundleName` in `AppScope/app.json5` equal to the app in AppGallery Connect.
- Map Kit and Huawei ID sign-in need the signing certificate fingerprint registered in AppGallery Connect and the Map Kit and Account Kit services enabled there.
- Mock login: username `user`, password `1234` (`LoginViewModel.ets`).
- Calendar writes need `ohos.permission.WRITE_CALENDAR` declared in `module.json5`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
