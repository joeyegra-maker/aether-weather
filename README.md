# Aether Weather v2

A true 3D weather app for Android. A procedural mountain lake reacts to the real time of day and to live weather: clear sun, golden hour, moonlit night, shifting clouds, fog, rain, snow, lightning, stars, birds, fireflies and a lit cabin.

## Download and install

1. Open the [latest release](https://github.com/joeyegra-maker/aether-weather/releases/latest) and tap **AetherWeather.apk** under Assets.
2. Open the downloaded APK from Downloads or Files.
3. Allow "Install unknown apps" for the app you used to open it, if Android asks.
4. Tap Install and open **Aether Weather**.

Direct download: [AetherWeather.apk](https://github.com/joeyegra-maker/aether-weather/releases/latest/download/AetherWeather.apk)

The APK is signed, about 514 KB, and needs Android 8.0 or newer. Android may warn that the app is from an unknown developer. That is normal for an APK installed outside the Play Store. Version 2.0.0 uses the same signing key as 1.0.0, so it installs as an update.

## What's new in v2

- **Landscape fixes:** the time line stays visible above the panel, the forecast panel fits the landscape height, and Next hours, 7-day outlook and details scroll inside the panel. Top, bottom and side safe areas are respected.
- **Liquid Glass UI:** the forecast panel, place pill and round top buttons use clear translucent glass with backdrop blur and saturation, scene colours bleeding through, a specular edge highlight and a soft inner shadow. Text stays readable in daylight and at night. Older WebViews without backdrop blur get a darker glass fallback.
- **Blender low-poly assets:** a log cabin with pitched roof, chimney, door, flower boxes, glowing window panes and a porch awning; a dock with planks, rail, crates, lantern and posts that run down into the lake; three pine shapes; three shoreline rock shapes; and distant low-poly mountain ridges. They are made by `tools/blender/build-assets.py` in headless Blender 4.2 and exported to `assets/aether-assets.glb` with flat vertex colours and flat materials.
- **Lighting stays live:** no day or night lighting is baked into the models. The Three.js sun, moon, hemisphere light, fog and water still change with the selected hour and weather. Cabin windows and the dock lantern are dark by day and only glow from sunset through night.
- **Safe fallback:** if the GLB is missing or cannot load, the original procedural scene stays on screen instead.

## What it does

- **Live 3D scene:** drag the sky to look around. The scene changes with the selected hour and weather.
- **Next 24 hours:** tap any hour to preview that hour's sky, temperature and details. Tap **Back to live** to return.
- **7-day outlook:** tap a day to jump to that day's noon scene.
- **Places:** search cities, use the phone's location, and revisit recent places.
- **Units:** switch between °C/km/h and °F/mph.
- **Offline copy:** the last forecast for a place stays available when the network is down.
- **Layouts:** portrait, small phones (the forecast sheet starts folded), and landscape.

All 3D geometry, shaders, fonts and UI code are bundled in the APK. Live weather, city search and reverse geocoding use HTTPS. The Blender GLB is embedded in the JS bundle so it loads offline inside the Android WebView (`file:///android_asset`), and a copy is also included under `assets/` in the APK.

## Data

- Forecast and city search: [Open-Meteo](https://open-meteo.com/) (no API key; free non-commercial tier; attribution required).
- Coordinates to place name for "Use my location": BigDataCloud free client-side reverse geocoding. If it is unavailable, the place is labelled "My location".

## Build

Aether Weather is built with Three.js and a small Android WebView shell. No Gradle is needed: the build uses `aapt2`, `javac`, `d8`, `zipalign` and `apksigner` directly.

The low-poly models are optional to rebuild. To regenerate them with headless Blender 4.2:

```bash
blender -b --factory-startup --python tools/blender/build-assets.py
```

That writes `assets/aether-assets.glb`. Then build the web bundle and signed APK:

```bash
npm ci
npm run build:web
npm run build:apk
```

`build:web` embeds the GLB into `app.js`, copies it to `app/src/main/assets/web/assets/`, and bundles the scripts and styles. The APK build needs JDK 17 and Android SDK platform 35 + build-tools 35.0.0. Use `AETHER_TOOLS` to point at a toolchain folder with `jdk/` and `sdk/`. If Blender is not available, skip the first step: without the GLB the app falls back to its procedural scene.

The source is kept in the development workspace; the signed APK is in the release assets.
