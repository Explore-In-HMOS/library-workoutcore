# WorkoutCore

ArkTS HAR library for smart wearables (HarmonyOS watch) that tracks a workout: given a sport type it starts GPS, pedometer, motion and heart rate sensors and reports distance, speed, timers, steps, heading, heart rate, swim strokes, swim style and lap count on a fixed interval. It also offers barometer climb tracking, GPS auto pause, Kalman speed filtering and route recording with polyline encoding. No UI, no permission prompts, no native code. Published on OHPM as `@explore-in-hmos/workoutcore`; `example/` is a one-screen watch app that uses it. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Type | HAR module `WorkoutCore` at the repo root (`src/main/module.json5`), plus the sample app in `example/` |
| Language | ArkTS (library); example uses ArkUI state management V2 |
| Package | `@explore-in-hmos/workoutcore` 1.0.0, entry `Index.ets`, no dependencies |
| Kits (library) | Sensor Service Kit, Location Kit, Basic Services Kit, Core File Kit, Ability Kit, Performance Analysis Kit (hilog) |
| Permissions (library) | None declared; the host app must hold them (see below) |
| Example SDK | HarmonyOS 6.1.1(24) target, 6.0.0(20) compatible (`example/build-profile.json5`) |
| Example bundle | `com.hmosdemos.wearable.workoutcore` |
| Tested on | Watch 5, Watch Ultimate 2 (README) |

## Install

```bash
ohpm install @explore-in-hmos/workoutcore
```

Import from `'@explore-in-hmos/workoutcore'`.

## Public API (`Index.ets`)

| Export | Role |
|---|---|
| `TrackingClient` | `init(config)`, `start`, `stop`, `pause`, `resume`, `isRunning`, `isPaused`, `snapshot`, `onUpdate`, `onError`, `routeSegments`, `routePolylines(toleranceM)` |
| `TrackingConfigBuilder`, `TrackingConfig` | Validated settings; setters throw on out-of-range values, `build()` returns a copy |
| `TrackingUpdate`, `TrackingListener`, `TrackError`, `TrackErrorCode`, `TrackPoint` | Update payload (nested `timer`, `movement`, `gps`, `steps`, `heartRate`, `swim`) and errors |
| `SportType`, `DistanceSource`, `DistanceUnit`, `SourceState` | Enums; `source()` and `unit()` are stored but not applied yet |
| `ClimbTracker`, `ClimbCalculator`, `defaultClimbOptions`, `ClimbData`, `ClimbOptions`, `ClimbListener` | Barometer elevation gain and loss; `saveRecording(context)` writes CSV to `filesDir` |
| `SwimStyle` | Swim style enum (0 freestyle to 4 transition, -1 none) |
| `GpsAutoPause`, `PauseState`, `defaultAutoPauseOptions`, `AutoPauseOptions` | Speed-based auto pause |
| `defaultSpeedFilterOptions`, `SpeedFilterOptions`, `FilteredSpeedResult` | Kalman speed filter tuning |
| `RoutePoint`, `RouteRecorder` | Route segments, Douglas-Peucker simplification, polyline encoding |
| `Logger`, `LogLevel` | hilog wrapper |

Settings resolve as user value > sport profile (`domain/sport/*Profile.ets`) > library default (`api/DefaultSettings.ets`), merged in `api/ConfigMerger.ets`. The README documents every field; keep it in step with the code.

## Permissions the host app needs

| Permission | For |
|---|---|
| `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` | GPS sports, route |
| `ohos.permission.ACTIVITY_MOTION` | Pedometer (walking, treadmill) |
| `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE` | Swimming strokes, style and laps |
| `ohos.permission.READ_HEALTH_DATA` | Heart rate |

The example also declares `LOCATION_IN_BACKGROUND` and `KEEP_BACKGROUND_RUNNING` but starts no background task.

## Layout

| Path | Role |
|---|---|
| `Index.ets` | Public exports |
| `src/main/ets/api/` | `TrackingClient` facade, config, builder, merger, defaults, `ClimbTracker` |
| `src/main/ets/source/` | Sensor and location providers (GPS, steps, accelerometer, gyroscope, heart rate) |
| `src/main/ets/domain/track/`, `filter/`, `autopause/`, `route/`, `climb/` | Distance strategies, speed filters, auto pause, route, elevation |
| `src/main/ets/domain/swim/` | Stroke detector, int8 1D CNN style classifier (`weight/SwimCnnWeights.ets`), transition detector, lap counter |
| `src/main/ets/domain/*/test/*GoldenTest.ets` | Golden tests exposed as `run...GoldenTest()` functions, not hypium suites |
| `src/test/`, `src/ohosTest/` | DevEco template test stubs |
| `example/` | Sample app; `entry` depends on `@explore-in-hmos/workoutcore ^1.0.0` from OHPM |
| `example/entry/src/main/ets/pages/Index.ets` | Running screen: permissions, config, start/pause/resume/stop |

## Gotchas

- `onUpdate` passes the same `TrackingUpdate` object every time: copy fields into `@Local` state, do not assign the object.
- Stroke counting assumes 50 Hz sensors; the swim model resamples to 30 Hz.
- Only `INVALID_STATE` is emitted as an error today; `cadenceSpm` and `strokeRateSpm` stay 0.
- Duration comes from the update timer; tracking with the screen off needs a background task started by the app.
- `example/build-profile.json5` lists a module `WorkoutCore` at `./Workout`, which does not exist in `example/`.

## Build and run

1. Library: add the repo root as a module of a HarmonyOS app project, then `hvigorw assembleHar --mode module -p module=WorkoutCore@default`. Publish with `ohpm publish` under `@explore-in-hmos` after bumping `version` and `CHANGELOG.md`.
2. Example: open `example/` in DevEco Studio 6.1 or later; the sync runs `ohpm install`. Remove or fix the `WorkoutCore` module entry first if sync fails.
3. Signing: `signingConfigs` in `example/build-profile.json5` is empty on purpose; use automatic signing or a manual profile with the watch UDID.
4. `hvigorw assembleHap --mode module -p product=default`, then run on a watch: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable). GPS and swim features need a real device.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep `Index.ets` exports and the README API tables in step.
- Stop every sensor subscription in `stop()`; the library must not leave sensors running.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
