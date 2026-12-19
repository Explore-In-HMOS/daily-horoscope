# DailyHoroscopeApp

Smart wearable (HarmonyOS watch) horoscope app that works offline. The user picks a birth month and day to get a zodiac sign; confirming it schedules a daily reminder alarm, records a visit streak, and opens a swiper of all 12 signs starting with the user's own. Each sign card shows a description, element and best match, a favorite star (with a favorites filter), and the page adds the moon phase, a daily tarot card and a live heart rate reading with a mood label. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `Navigation` with `navDestination` builder, `@Provide('NavPathStack')` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); hvigor `modelVersion` 6.0.0 |
| Kits | Background Tasks Kit (`reminderAgentManager`, `REMINDER_TYPE_ALARM`), Notification Kit, Sensor Service Kit (`sensor` heart rate, `vibrator`), `@ohos.vibrator`, ArkData (`preferences`), Ability Kit (`wantAgent`, `abilityAccessCtrl`) |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING`, `ohos.permission.INTERNET` (no code uses either), `ohos.permission.VIBRATE`, `ohos.permission.PUBLISH_AGENT_REMINDER`, `ohos.permission.READ_HEALTH_DATA` (requested at runtime in `EntryAbility`) |
| Bundle | `com.hmosdemos.wearable.daily_horoscope` (also hard-coded in `utils/Notification.ets`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `@Entry`: `Navigation` host, pushes `HomePage`, asks for notification permission |
| `entry/src/main/ets/pages/HomePage.ets` | Welcome screen, goes to `HoroscopePage` |
| `entry/src/main/ets/pages/HoroscopePage.ets` | Month and day `Select`s, sign result, moon phase, confirm: reminder, streak, push `SwiperPage` |
| `entry/src/main/ets/pages/SwiperPage.ets` | 12-sign swiper, favorites, element badges, tarot, heart rate |
| `entry/src/main/ets/components/HoroscopeComponent.ets` | One sign card |
| `entry/src/main/ets/viewmodel/HoroscopeViewModel.ets` | The 13 sign records (Capricorn twice: December 22 and January 1) with descriptions |
| `entry/src/main/ets/viewmodel/HeartRateViewModel.ets` | Heart rate state (255 means no reading) and `getHeartRateLabel` |
| `entry/src/main/ets/services/` | `HeartRateService` (shared `sensor.on(HEART_RATE)` with callback set), `FavoritesService`, `StreakService` (preferences file `horoscope_prefs`) |
| `entry/src/main/ets/utils/Utils.ets` | `calculateHoroscope` (month/day to sign), notification permission |
| `entry/src/main/ets/utils/Notification.ets` | Daily alarm reminder (`hour: 14`, `minute: 42`, every day, `notificationId` 2024) and vibration |
| `entry/src/main/ets/utils/MoonPhaseCalculator.ets`, `model/TarotDeck.ets`, `model/ZodiacMeta.ets` | Moon phase math, tarot deck and daily pick, element and compatibility data |

## Behaviour to know before changing it

- `calculateHoroscope` stops one entry before the end of the list, so the January 1 Capricorn record is never matched and dates from January 1 to 19 return an empty object.
- The reminder time is fixed in code (14:42), not a morning time; change `hour`/`minute` in `utils/Notification.ets`.
- The reminder `wantAgent` passes only bundle and ability; the `url`/`zodiac` parameters in `wantAgentInfo` are not used by `EntryAbility`.
- Unsubscribe heart rate in `aboutToDisappear` (`SwiperPage` does); the sensor only works on a device.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch (heart rate and reminders need a device): [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Declare in `module.json5` only the permissions the code uses.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
