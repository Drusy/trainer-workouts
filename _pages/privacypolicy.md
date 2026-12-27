---
layout: post
title: Privacy Policy
permalink: /privacy/
include_in_footer: true
lang: en
---

# {{ site.app_name }}
# Privacy Policy

Last updated: December 27, 2026

## About

{{ site.app_name }} is an iOS app for cycling, indoors and outdoors. It works with Bluetooth devices (heart rate, cadence, and smart trainer) and offers structured workouts, GPX routes, the Pixel Ride mode, and a training history.

## Disclaimer

This app is not an official application of Zwift, Strava, or any trainer/sensor manufacturer.  
It is an independent training tool.

## Data We Use

{{ site.app_name }} may access the following data to provide its features:

- Bluetooth data from paired devices (heart rate, cadence, power, speed)
- Workout and session data (duration, metrics, history)
- Optional profile settings (weight, FTP)
- Optional location (only if you allow it)
- Optional Apple Health data (only if you allow it)
- Optional Strava account connection (only if you enable it)
- Optional local notifications (only if you allow them)

### Location

- **Why:** to create GPX routes, to show and record your outdoor rides and, if you choose it, to adapt the Pixel Ride mode to the weather outside.
- **When:** while you use the app. During an outdoor ride, tracking can continue when the app is in the background.
- **Where it goes:** the locations of a ride are saved with the session, on your device. They are included in the files sent to Strava or that you export. The services that receive a location or route points are listed under "Third-Party Services".
- **How to avoid it:** do not allow location access, or remove it later in the iPhone settings.

### Apple Health

- **What:** the app asks to read and write workouts, active energy, cycling distance, heart rate, cycling power, cycling cadence, and cycling speed.
- **Why:** to display and save your cycling sessions. Apple Watch can provide your heart rate during a session.
- **When:** only if you allow it.
- **How to avoid it:** do not allow access to Apple Health, or remove it later in the iPhone settings.

## How Data Is Stored

- Workout and session files are stored locally on your device.
- Imported or created workouts are stored locally.
- The locations of an outdoor ride are stored locally, with the session.
- The results of the Pixel Ride mode (robot) are stored locally, with the session. They are not sent to Strava.
- If you use the weather outside in Pixel Ride, the last weather received and its time are stored locally, without your location.
- If you connect Strava, session files may be sent to Strava through your account.
- We do not sell personal data.

## Permissions

Depending on the features you use, the app may request:

- Bluetooth permission (device discovery and live metrics)
- Location permission, while using the app (route creation, outdoor rides, and weather outside in Pixel Ride)
- Apple Health permission (reading and saving your sessions)
- Notification permission (workout block change alerts)
- Files access (import/export of `.zwo` workouts)

## In app purchase and subscription

Two full training sessions are available for free.

After that, users can unlock a Premium version for unlimited sessions through:

- a monthly subscription
- a yearly subscription

Users can also purchase a Lifetime option to get unlimited sessions forever with a one-time payment.

## Third-Party Services

### Strava (optional)

- **What:** your session files, including the locations of your outdoor rides.
- **Why:** to add your sessions to your Strava account.
- **When:** only if you connect your account, and then sync a session or turn on automatic upload.
- **How to avoid it:** do not connect Strava, or do not sync your sessions and leave automatic upload off.
- **Links:** [Strava API](https://developers.strava.com), [Strava privacy policy](https://www.strava.com/legal/privacy)

### Apple Weather (optional, off by default)

- **What:** your approximate location, rounded to about 5 km before it is sent to Apple.
- **Why:** to show the weather outside in Pixel Ride.
- **When:** only in Pixel Ride, and only if you choose the "Same as outside" weather. The app sends one request every 30 minutes at most. If a request fails, it tries again after 5 minutes.
- **How to avoid it:** keep another weather setting. Without location permission, Pixel Ride works with a classic weather.
- **Good to know:** the "Real time" option calculates sunrise and sunset on your device. It sends nothing.
- **Links:** [Weather data sources](https://weatherkit.apple.com/legal-attribution.html), [Apple privacy policy](https://www.apple.com/legal/privacy/)

### Apple Maps

- **What:** your place searches and points of your route.
- **Why:** to find places, calculate routes, and find the country of a route.
- **When:** when you search for a place, create a route, or import a route that does not state its country.
- **How to avoid it:** do not search for places, and do not create or import routes.
- **Link:** [Apple Maps & Privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/)

### Open-Meteo (default elevation service)

- **What:** the coordinates of points of your route.
- **Why:** to get the elevation of the route.
- **When:** when you create a route, unless you choose IGN / Géoplateforme.
- **How to avoid it:** choose IGN / Géoplateforme, or do not create routes in the app.
- **Link:** [Open-Meteo privacy policy](https://open-meteo.com/en/terms)

### IGN / Géoplateforme (optional elevation service)

- **What:** the coordinates of points of your route.
- **Why:** to get the elevation of the route.
- **When:** when you create a route, only if you choose this service.
- **How to avoid it:** keep Open-Meteo, or do not create routes in the app.
- **Link:** [IGN privacy policy](https://www.ign.fr/institut/donnees-caractere-personnel)

### Apple Look Around or Google Street View (optional, off by default)

- **What:** your simulated position on the route, not your real location.
- **Why:** to show street images along the route.
- **When:** during an indoor GPX route, only if you turn street images on. The position is sent to Apple or to Google, depending on your choice.
- **How to avoid it:** leave street images off.
- **Links:** [Apple Maps & Privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/), [Google privacy policy](https://policies.google.com/privacy?hl=en)

### Firebase Crashlytics (Google)

- **What:** crash reports, and errors from the elevation and street image services. If a street image fails to load, the report contains the coordinates of the simulated point on the route.
- **Why:** to find and fix problems in the app.
- **When:** when the app crashes or when one of these services fails.
- **How to avoid it:** the app has no setting to turn these reports off. If street images stay off, no street image coordinates are sent.
- **Link:** [Firebase privacy](https://firebase.google.com/support/privacy)

## Resources

This app uses Apple system UI assets (SF Symbols) and user-provided workout files (`.zwo`).  
Third-party brand assets (e.g., Strava button) are used according to their brand guidelines.
