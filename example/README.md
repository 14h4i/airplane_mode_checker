# airplane_mode_checker_example

Example app for the `airplane_mode_checker` plugin.

## What it shows

- One-time airplane mode checks with `checkAirplaneMode()`
- Continuous updates with `listenAirplaneMode()`

## Run it

```sh
flutter run
```

The Android example enables built-in Kotlin, so building it **for Android**
requires Flutter 3.47 or newer. Dart analysis, tests, and iOS builds work on
Flutter 3.44 and later, which is also the plugin's minimum.

The UI includes:

- A button to query the current airplane mode state
- A `StreamBuilder` that reflects the latest stream event from the plugin
