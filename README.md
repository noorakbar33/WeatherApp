# Forecast (Expo React Native)

A clean, real‑time weather app built with Expo + React Native. It mirrors the reference design: giant temperature, tidy details grid, and a horizontal hourly forecast. Theme toggle cycles Light → Black → Warm.

## Features
- Real‑time weather from OpenWeatherMap (current + 3‑hourly forecast)
- City search and geolocation quick‑select
- Smooth background gradients and animated updates
- Three themes: Light (white), Black (cool), Warm (orange)

## Screenshots

<p align="center">

  <img src="https://github.com/idrees-raza-mi/Forecast/blob/main/assets/iamges/input1.png" alt="Light theme" width="28%"/>
  <img src="https://github.com/idrees-raza-mi/Forecast/blob/main/assets/iamges/input2.png" alt="Dark theme" width="28%"/>
  <img src="https://github.com/idrees-raza-mi/Forecast/blob/main/assets/iamges/input3.png" alt="Warm theme" width="28%"/>


</p>

<p align="center">
  <sub>Light mode</sub> &nbsp; | &nbsp; <sub>Dark mode</sub> &nbsp; | &nbsp; <sub>Warm (fire) mode</sub>
</p>

## Setup
1) Install dependencies
```bash
npm install
```
2) Add your OpenWeatherMap key
- Open `app.json` → set `expo.extra.openWeatherApiKey`
3) Run
```bash
npm run start
```
- Press `a` for Android or scan the QR with Expo Go

## How it works
- Current: `https://api.openweathermap.org/data/2.5/weather?q={CITY}&units=metric&appid=KEY`
- Forecast: `https://api.openweathermap.org/data/2.5/forecast?lat={LAT}&lon={LON}&units=metric&appid=KEY`
- Timezone-aware: uses OpenWeather `timezone` offset for header date and hourly items
- Theme order: Light → Black → Warm


## Structure
- `App.js` – UI, routing, search, geolocation, themes
- `app.json` – Expo config + API key under `expo.extra`
- `assets/` – icons/splash; add screenshots under `assets/images/`

## Tips
- Clear Metro cache if needed:
```bash
npm run start -- --clear
```
