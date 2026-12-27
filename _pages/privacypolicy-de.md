---
layout: post
title: Datenschutzerklärung
permalink: /de/privacy/
lang: de
---

# {{ site.app_name }}
# Datenschutzerklärung

Letzte Aktualisierung: 27. Dezember 2026

## Überblick

{{ site.app_name }} ist eine iOS-App zum Radfahren, drinnen und draußen. Sie funktioniert mit Bluetooth-Geräten (Herzfrequenz, Kadenz und Smart Trainer) und bietet strukturierte Workouts, GPX-Strecken, den Modus Pixel-Fahrt und einen Trainingsverlauf.

## Hinweis

Diese App ist keine offizielle Anwendung von Zwift, Strava oder einem Trainer-/Sensorhersteller.  
Sie ist ein unabhängiges Trainingstool.

## Verwendete Daten

{{ site.app_name }} kann auf folgende Daten zugreifen, um ihre Funktionen bereitzustellen:

- Bluetooth-Daten gekoppelter Geräte (Herzfrequenz, Kadenz, Leistung, Geschwindigkeit)
- Workout- und Sitzungsdaten (Dauer, Kennzahlen, Verlauf)
- Optionale Profilwerte (Gewicht, FTP)
- Optionaler Standort (nur wenn du es erlaubst)
- Optionale Daten aus Apple Health (nur wenn du es erlaubst)
- Optionale Strava-Kontoverbindung (nur wenn du sie aktivierst)
- Optionale lokale Benachrichtigungen (nur wenn du sie erlaubst)

### Standort

- **Warum:** um GPX-Strecken zu erstellen, deine Fahrten im Freien anzuzeigen und aufzuzeichnen und, wenn du es auswählst, den Modus Pixel-Fahrt an das Wetter draußen anzupassen.
- **Wann:** während du die App verwendest. Während einer Fahrt im Freien kann die Aufzeichnung weiterlaufen, wenn die App im Hintergrund ist.
- **Wohin die Daten gehen:** Die Standorte einer Fahrt werden mit der Sitzung auf deinem Gerät gespeichert. Sie sind in den Dateien enthalten, die an Strava gesendet oder von dir exportiert werden. Die Dienste, die einen Standort oder Streckenpunkte erhalten, stehen unter „Drittanbieter-Dienste“.
- **So vermeidest du es:** Erlaube den Zugriff auf den Standort nicht oder entziehe ihn später in den iPhone-Einstellungen.

### Apple Health

- **Welche Daten:** Die App bittet darum, Trainings, aktive Energie, Radfahrstrecke, Herzfrequenz sowie Leistung, Kadenz und Geschwindigkeit beim Radfahren zu lesen und zu schreiben.
- **Warum:** um deine Radsitzungen anzuzeigen und zu speichern. Die Apple Watch kann während einer Sitzung deine Herzfrequenz liefern.
- **Wann:** nur wenn du es erlaubst.
- **So vermeidest du es:** Erlaube den Zugriff auf Apple Health nicht oder entziehe ihn später in den iPhone-Einstellungen.

## Datenspeicherung

- Workout- und Sitzungsdateien werden lokal auf deinem Gerät gespeichert.
- Importierte oder erstellte Workouts werden lokal gespeichert.
- Die Standorte einer Fahrt im Freien werden lokal mit der Sitzung gespeichert.
- Die Ergebnisse des Modus Pixel-Fahrt (Roboter) werden lokal mit der Sitzung gespeichert. Sie werden nicht an Strava gesendet.
- Wenn du in der Pixel-Fahrt das Wetter von draußen verwendest, werden das zuletzt empfangene Wetter und seine Uhrzeit lokal gespeichert, ohne deinen Standort.
- Wenn du Strava verbindest, können Sitzungsdateien über dein Konto an Strava gesendet werden.
- Wir verkaufen keine personenbezogenen Daten.

## Berechtigungen

Je nach den Funktionen, die du verwendest, kann die App folgende Berechtigungen anfordern:

- Bluetooth-Berechtigung (Gerätesuche und Live-Kennzahlen)
- Standortberechtigung, beim Verwenden der App (Streckenerstellung, Fahrten im Freien und Wetter von draußen in der Pixel-Fahrt)
- Berechtigung für Apple Health (Lesen und Speichern deiner Sitzungen)
- Benachrichtigungsberechtigung (Hinweise beim Wechsel des Workout-Blocks)
- Dateizugriff (Import/Export von `.zwo`-Workouts)

## In-App-Käufe und Abonnements

Zwei vollständige Trainingseinheiten sind kostenlos verfügbar.

Danach kann Premium mit unbegrenzten Einheiten freigeschaltet werden über:

- ein monatliches Abonnement
- ein jährliches Abonnement

Zusätzlich kann die Lifetime-Option per Einmalzahlung gekauft werden, mit unbegrenzten Einheiten auf Lebenszeit.

## Drittanbieter-Dienste

### Strava (optional)

- **Welche Daten:** deine Sitzungsdateien, einschließlich der Standorte deiner Fahrten im Freien.
- **Warum:** um deine Sitzungen zu deinem Strava-Konto hinzuzufügen.
- **Wann:** nur wenn du dein Konto verbindest und dann eine Sitzung synchronisierst oder den automatischen Upload einschaltest.
- **So vermeidest du es:** Verbinde Strava nicht, oder synchronisiere deine Sitzungen nicht und lass den automatischen Upload ausgeschaltet.
- **Links:** [Strava API](https://developers.strava.com), [Datenschutz bei Strava](https://www.strava.com/legal/privacy)

### Apple Weather (optional, standardmäßig aus)

- **Welche Daten:** dein ungefährer Standort, auf etwa 5 km gerundet, bevor er an Apple gesendet wird.
- **Warum:** um in der Pixel-Fahrt das Wetter von draußen zu zeigen.
- **Wann:** nur in der Pixel-Fahrt und nur wenn du das Wetter „Wie draußen“ auswählst. Die App sendet höchstens alle 30 Minuten eine Anfrage. Wenn eine Anfrage fehlschlägt, versucht sie es nach 5 Minuten erneut.
- **So vermeidest du es:** Behalte eine andere Wettereinstellung. Ohne Standortberechtigung funktioniert die Pixel-Fahrt mit einem klassischen Wetter.
- **Gut zu wissen:** Die Option „Echtzeit“ berechnet Sonnenaufgang und Sonnenuntergang auf deinem Gerät. Sie sendet nichts.
- **Links:** [Quellen der Wetterdaten](https://weatherkit.apple.com/legal-attribution.html), [Datenschutz bei Apple](https://www.apple.com/legal/privacy/)

### Apple Karten

- **Welche Daten:** deine Ortssuchen und Punkte deiner Strecke.
- **Warum:** um Orte zu finden, Routen zu berechnen und das Land einer Strecke zu bestimmen.
- **Wann:** wenn du einen Ort suchst, eine Strecke erstellst oder eine Strecke importierst, die ihr Land nicht angibt.
- **So vermeidest du es:** Suche keine Orte und erstelle oder importiere keine Strecken.
- **Link:** [Karten & Datenschutz](https://www.apple.com/legal/privacy/data/de/apple-maps/)

### Open-Meteo (Standarddienst für Höhendaten)

- **Welche Daten:** die Koordinaten von Punkten deiner Strecke.
- **Warum:** um die Höhe der Strecke zu erhalten.
- **Wann:** wenn du eine Strecke erstellst, außer du wählst IGN / Géoplateforme.
- **So vermeidest du es:** Wähle IGN / Géoplateforme oder erstelle keine Strecken in der App.
- **Link:** [Datenschutz bei Open-Meteo](https://open-meteo.com/en/terms)

### IGN / Géoplateforme (optionaler Dienst für Höhendaten)

- **Welche Daten:** die Koordinaten von Punkten deiner Strecke.
- **Warum:** um die Höhe der Strecke zu erhalten.
- **Wann:** wenn du eine Strecke erstellst, nur wenn du diesen Dienst wählst.
- **So vermeidest du es:** Behalte Open-Meteo oder erstelle keine Strecken in der App.
- **Link:** [Datenschutz beim IGN](https://www.ign.fr/institut/donnees-caractere-personnel)

### Apple Look Around oder Google Street View (optional, standardmäßig aus)

- **Welche Daten:** deine simulierte Position auf der Strecke, nicht dein echter Standort.
- **Warum:** um Straßenbilder entlang der Strecke zu zeigen.
- **Wann:** während einer GPX-Strecke drinnen, nur wenn du die Straßenbilder einschaltest. Die Position wird je nach deiner Wahl an Apple oder an Google gesendet.
- **So vermeidest du es:** Lass die Straßenbilder ausgeschaltet.
- **Links:** [Karten & Datenschutz](https://www.apple.com/legal/privacy/data/de/apple-maps/), [Datenschutz bei Google](https://policies.google.com/privacy?hl=de)

### Firebase Crashlytics (Google)

- **Welche Daten:** Absturzberichte sowie Fehler der Dienste für Höhendaten und Straßenbilder. Wenn ein Straßenbild nicht geladen werden kann, enthält der Bericht die Koordinaten des simulierten Punkts auf der Strecke.
- **Warum:** um Probleme in der App zu finden und zu beheben.
- **Wann:** wenn die App abstürzt oder einer dieser Dienste fehlschlägt.
- **So vermeidest du es:** Die App hat keine Einstellung, um diese Berichte auszuschalten. Wenn die Straßenbilder ausgeschaltet bleiben, werden keine Koordinaten von Straßenbildern gesendet.
- **Link:** [Datenschutz bei Firebase](https://firebase.google.com/support/privacy)

## Ressourcen

Diese App nutzt Apple-System-UI-Assets (SF Symbols) und nutzerbereitgestellte `.zwo`-Dateien.  
Drittanbieter-Assets (z. B. Strava-Button) werden gemäß den jeweiligen Markenrichtlinien verwendet.
