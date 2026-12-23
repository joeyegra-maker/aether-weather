# Aether Weather

A true 3D weather app for Android. A procedural mountain lake reacts to the real time of day and to live weather: clear sun, golden hour, moonlit night, shifting clouds, fog, rain, snow, lightning, stars, birds, fireflies and a lit cabin.

## Download and install

1. Open the [latest release](https://github.com/joeyegra-maker/aether-weather/releases/latest) and tap **AetherWeather.apk** under Assets.
2. Open the downloaded APK from Downloads or Files.
3. Allow "Install unknown apps" for the app you used to open it, if Android asks.
4. Tap Install and open **Aether Weather**.

Direct download: [AetherWeather.apk](https://github.com/joeyegra-maker/aether-weather/releases/latest/download/AetherWeather.apk)

The APK is signed, about 361 KB, and needs Android 8.0 or newer. Android may warn that the app is from an unknown developer. That is normal for an APK installed outside the Play Store.

## What it does

- **Live 3D scene:** drag the sky to look around. The scene changes with the selected hour and weather.
- **Next 24 hours:** tap any hour to preview that hour's sky, temperature and details. Tap **Back to live** to return.
- **7-day outlook:** tap a day to jump to that day's noon scene.
- **Places:** search cities, use the phone's location, and revisit recent places.
- **Units:** switch between °C/km/h and °F/mph.
- **Offline copy:** the last forecast for a place stays available when the network is down.
- **Layouts:** portrait, small phones (the forecast sheet starts folded), and landscape.

All 3D geometry, shaders, fonts and UI code are bundled in the APK. Live weather, city search and reverse geocoding use HTTPS.

## Data

- Forecast and city search: [Open-Meteo](https://open-meteo.com/) (no API key; free non-commercial tier; attribution required).
- Coordinates to place name for "Use my location": BigDataCloud free client-side reverse geocoding. If it is unavailable, the place is labelled "My location".

## Build

Aether Weather is built with Three.js and a small Android WebView shell. No Gradle is needed: the build uses `aapt2`, `javac`, `d8`, `zipalign` and `apksigner` directly. The source is kept in the development workspace; the signed APK is in the release assets.
