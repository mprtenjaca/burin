<p align="center">
  <img src="assets/icon.png" width="112" alt="Burin app icon">
</p>

<h1 align="center">Burin</h1>

<p align="center">
  <b>A minimalist weather app for Croatia that checks its forecast against real measurements.</b><br>
  Animated skies, live radar, wind, pollen and official warnings, on iOS and Android.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white" alt="Expo SDK 57">
  <img src="https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black" alt="React Native 0.86">
  <img src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white" alt="TypeScript strict">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license">
</p>

<p align="center"><a href="README.hr.md">🇭🇷 Detaljne bilješke na hrvatskom</a></p>

---

## What is Burin?

*Burin* is the light night breeze on the Adriatic coast. The app answers one question well: what is the
weather like here, now and in the next few days? Type and contrast are kept large enough for older
users too: nothing important is tiny or pale.

Most weather apps show what a model predicts. Burin also looks at what weather stations and the radar
report, and corrects the model where they disagree.

## Features

- **Home screen:** a large hero whose gradient and animation follow the weather and time of day (sun,
  rain, snow, clouds, fog, thunder), the next 24 hours, 14 days, and cards for wind, humidity, pressure,
  UV, visibility, air quality and pollen.
- **Map:** animated radar with a short forecast, its own wind layer, temperature and clouds, all on one
  shared timeline.
- **Warnings:** official Meteoalarm warnings for Croatia and the rest of Europe.
- **Pollen:** a daily level for each plant.
- **Cameras:** recent pictures from webcams near the selected place.
- **Widgets:** home screen widgets for iOS and Android.
- **Works without a connection:** the last data stays visible, marked with its time.
- Croatian and English, light and dark theme, °C/°F, km/h or m/s. Location permission is optional.

## How the forecast is corrected

```mermaid
flowchart LR
  M[Open-Meteo<br>ECMWF forecast] --> B[Remove the model's<br>learned local bias]
  B --> C[Adjust to the nearest<br>DHMZ stations]
  S[DHMZ measurements] --> C
  R[Radar picture] --> J[Judge: is it<br>raining now?]
  C --> J
  J --> UI[Home, hours, widget]
```

1. **Bias first.** The app compares past forecasts with the archive and removes the error the model
   repeats at that place.
2. **Measurements second.** What is left is adjusted to nearby DHMZ stations. The order matters: the
   other way round, the same error would be corrected twice.
3. **Radar decides about rain.** The app reads the pixels of the radar image around the place, so it
   doesn't claim rain under a clear sky or miss rain that is falling.

## Data sources

| Source | Used for | Key |
|---|---|---|
| [DHMZ](https://meteo.hr) | current measurements from Croatian stations | no |
| [Open-Meteo](https://open-meteo.com) | forecast, place search, sea, air quality, pollen, archive, wind grid | no |
| [Meteoalarm](https://meteoalarm.org) | weather warnings | no |
| [LibreWXR](https://librewxr.net) | radar layer with a short forecast | no |
| [RainViewer](https://www.rainviewer.com) | radar picture behind the "is it raining" check | no |
| [OpenWeatherMap](https://openweathermap.org) | temperature and cloud map layers | optional |
| [Windy Webcams](https://api.windy.com) | pictures from nearby cameras | optional |
| [CARTO](https://carto.com/attributions) / OpenStreetMap | base map | no |

Without the optional keys, those layers and the cameras are switched off and everything else works.

## Tech stack

| Area | Tools |
|---|---|
| App | Expo SDK 57, React Native 0.86, Expo Router, TypeScript (strict) |
| Data | TanStack Query, zustand with AsyncStorage |
| Map | MapLibre GL |
| Design | NativeWind, react-native-svg, animations on the native driver |
| Widgets | `expo-widgets` (iOS), `react-native-android-widget` (Android) |
| Tests | Jest, 681 tests for parsers, corrections and formatting |

## Getting started

```bash
git clone https://github.com/mprtenjaca/burin.git
cd burin
npm install
cp .env.example .env      # the keys are optional
```

The map is a native module, so the app needs its own development build and does not run in Expo Go:

```bash
npx expo run:android                                     # Android: build and install
npx eas-cli build --profile development --platform ios   # iOS: cloud build, no Mac needed
npx expo start --dev-client                              # then: the development server
```

Checks:

```bash
npm run typecheck
npm test
```

## Project structure

```
app/               screens (Expo Router): home, map, search, warnings, pollen, cameras, settings
src/api/           typed clients for every data source, and the merge into one weather bundle
src/components/    home screen cards, charts and the animated backdrops
src/widgets/       iOS and Android widgets
src/store/         settings, saved cities, last weather
src/utils/         how the weather looks, the radar judge, formatting
src/i18n/          Croatian (the reference) and English
```

## License

[MIT](LICENSE). Weather data belongs to its sources and follows their terms.
