# ExitAnimationApp

SportWatch sample of an exit animation like the one on Huawei Watch 5: a right swipe on the index page runs a 200 ms `@keyframes` shrink and then closes the app. A survey page (slider and text input), a result page and a second animation test page show how it behaves with navigation. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.1.1(19) target, 4.0.0(10) compatible (`build-profile.json5`) |
| System modules | `@system.app` (`terminate`), `@ohos.router` |
| Permissions | None |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js, index.css` | Swipe handler and the `shrinkCenter` keyframes |
| `entry/src/main/js/MainAbility/pages/AnimationTestPage/testAnimation.js` | The same animation on a page other than the index; triggers on a left swipe |
| `entry/src/main/js/MainAbility/pages/Survey/survey.js` | Slider and text input, passed on as router params |
| `entry/src/main/js/MainAbility/pages/Result/result.hml` | Shows `submittedSlider` and `submittedInput` |
| `entry/src/main/js/MainAbility/i18n/` | Page strings; `zh-CN.json` has only the two template keys |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the exit animation works

- `animation-name` is bound to `exitAnim`, which starts as `none`. The swipe sets it to `shrinkCenter`, and `setTimeout` calls `app.terminate()` after 200 ms.
- The timeout must equal `animation-duration` in the HML. Change both together.
- `animation-fill-mode: forwards` keeps the card shrunk until the app closes.
- `shrinkCenter` is defined in each page's own CSS and uses fixed 466 px sizes; a page without it closes without animation.
- The test page tells users the effect can be limited outside the index page on some devices.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. Imports are `@system.app` and `@ohos.router`.
- Every page must be listed in `module.js[].pages` of `config.json`; the route is that exact string, including case.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
