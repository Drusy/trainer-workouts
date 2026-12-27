---
layout: post
title: Privacybeleid
permalink: /nl/privacy/
lang: nl
---

# {{ site.app_name }}
# Privacybeleid

Laatst bijgewerkt: 27 december 2026

## Over

{{ site.app_name }} is een iOS-app om te fietsen, binnen en buiten. De app werkt met Bluetooth-apparaten (hartslag, cadans en smart trainer) en biedt gestructureerde workouts, GPX-routes, de modus Pixelrit en een trainingshistorie.

## Disclaimer

Deze app is geen officiële app van Zwift, Strava of een trainer-/sensorfabrikant.  
Het is een onafhankelijke trainingstool.

## Welke gegevens we gebruiken

{{ site.app_name }} kan de volgende gegevens gebruiken om de functies te leveren:

- Bluetooth-gegevens van gekoppelde apparaten (hartslag, cadans, vermogen, snelheid)
- Workout- en sessiegegevens (duur, statistieken, historie)
- Optionele profielinstellingen (gewicht, FTP)
- Optionele locatie (alleen als je dit toestaat)
- Optionele gegevens uit Apple Gezondheid (alleen als je dit toestaat)
- Optionele Strava-accountkoppeling (alleen als je deze inschakelt)
- Optionele lokale meldingen (alleen als je deze toestaat)

### Locatie

- **Waarom:** om GPX-routes te maken, je buitenritten te tonen en vast te leggen en, als je daarvoor kiest, de modus Pixelrit aan te passen aan het weer buiten.
- **Wanneer:** terwijl je de app gebruikt. Tijdens een buitenrit kan het volgen doorgaan als de app op de achtergrond staat.
- **Waar de gegevens heen gaan:** de locaties van een rit worden bij de sessie bewaard, op je apparaat. Ze staan in de bestanden die naar Strava worden gestuurd of die je exporteert. De diensten die een locatie of routepunten ontvangen, staan onder "Diensten van derden".
- **Zo vermijd je het:** geef geen toegang tot je locatie, of trek die later in via de iPhone-instellingen.

### Apple Gezondheid

- **Welke gegevens:** de app vraagt om work-outs, actieve energie, fietsafstand, hartslag en vermogen, cadans en snelheid bij het fietsen te lezen en te schrijven.
- **Waarom:** om je fietssessies te tonen en op te slaan. De Apple Watch kan tijdens een sessie je hartslag leveren.
- **Wanneer:** alleen als je dit toestaat.
- **Zo vermijd je het:** geef geen toegang tot Apple Gezondheid, of trek die later in via de iPhone-instellingen.

## Hoe gegevens worden opgeslagen

- Workout- en sessiebestanden worden lokaal op je apparaat opgeslagen.
- Geïmporteerde of gemaakte workouts worden lokaal opgeslagen.
- De locaties van een buitenrit worden lokaal opgeslagen, bij de sessie.
- De resultaten van de modus Pixelrit (robot) worden lokaal opgeslagen, bij de sessie. Ze worden niet naar Strava gestuurd.
- Als je het weer van buiten gebruikt in Pixelrit, worden het laatst ontvangen weer en het tijdstip daarvan lokaal opgeslagen, zonder je locatie.
- Als je Strava koppelt, kunnen sessiebestanden via je account naar Strava worden gestuurd.
- We verkopen geen persoonsgegevens.

## Machtigingen

Afhankelijk van de functies die je gebruikt, kan de app vragen om:

- Bluetooth-toestemming (apparaatdetectie en live statistieken)
- Locatietoestemming, tijdens gebruik van de app (routes maken, buitenritten en het weer van buiten in Pixelrit)
- Toestemming voor Apple Gezondheid (je sessies lezen en opslaan)
- Meldingentoestemming (waarschuwingen bij wisseling van workoutblok)
- Bestandstoegang (import/export van `.zwo`-workouts)

## In-app-aankopen en abonnementen

Twee volledige trainingssessies zijn gratis beschikbaar.

Daarna kun je Premium met onbeperkte sessies ontgrendelen via:

- een maandelijks abonnement
- een jaarlijks abonnement

Daarnaast kun je de Lifetime-optie kopen, met onbeperkte sessies voor altijd (eenmalige betaling).

## Diensten van derden

### Strava (optioneel)

- **Welke gegevens:** je sessiebestanden, inclusief de locaties van je buitenritten.
- **Waarom:** om je sessies aan je Strava-account toe te voegen.
- **Wanneer:** alleen als je je account koppelt en daarna een sessie synchroniseert of automatisch uploaden inschakelt.
- **Zo vermijd je het:** koppel Strava niet, of synchroniseer je sessies niet en laat automatisch uploaden uitgeschakeld.
- **Links:** [Strava API](https://developers.strava.com), [Privacy bij Strava](https://www.strava.com/legal/privacy)

### Apple Weather (optioneel, standaard uit)

- **Welke gegevens:** je geschatte locatie, afgerond op ongeveer 5 km voordat die naar Apple wordt gestuurd.
- **Waarom:** om in Pixelrit het weer van buiten te tonen.
- **Wanneer:** alleen in Pixelrit, en alleen als je het weer "Zoals buiten" kiest. De app stuurt hoogstens één verzoek per 30 minuten. Als een verzoek mislukt, probeert de app het na 5 minuten opnieuw.
- **Zo vermijd je het:** houd een andere weerinstelling aan. Zonder locatietoestemming werkt Pixelrit met klassiek weer.
- **Goed om te weten:** de optie "Werkelijk" voor het tijdstip berekent zonsopkomst en zonsondergang op je apparaat. Er wordt niets verstuurd.
- **Links:** [Bronnen van de weergegevens](https://weatherkit.apple.com/legal-attribution.html), [Privacy bij Apple](https://www.apple.com/legal/privacy/)

### Apple Kaarten

- **Welke gegevens:** je zoekopdrachten naar plaatsen en punten van je route.
- **Waarom:** om plaatsen te vinden, routes te berekenen en het land van een route te bepalen.
- **Wanneer:** als je een plaats zoekt, een route maakt of een route importeert die geen land vermeldt.
- **Zo vermijd je het:** zoek geen plaatsen, en maak of importeer geen routes.
- **Link:** [Kaarten en privacy](https://www.apple.com/legal/privacy/data/nl/apple-maps/)

### Open-Meteo (standaard hoogtedienst)

- **Welke gegevens:** de coördinaten van punten van je route.
- **Waarom:** om de hoogte van de route te krijgen.
- **Wanneer:** als je een route maakt, tenzij je IGN / Géoplateforme kiest.
- **Zo vermijd je het:** kies IGN / Géoplateforme, of maak geen routes in de app.
- **Link:** [Privacy bij Open-Meteo](https://open-meteo.com/en/terms)

### IGN / Géoplateforme (optionele hoogtedienst)

- **Welke gegevens:** de coördinaten van punten van je route.
- **Waarom:** om de hoogte van de route te krijgen.
- **Wanneer:** als je een route maakt, alleen als je deze dienst kiest.
- **Zo vermijd je het:** houd Open-Meteo aan, of maak geen routes in de app.
- **Link:** [Privacy bij IGN](https://www.ign.fr/institut/donnees-caractere-personnel)

### Apple Look Around of Google Street View (optioneel, standaard uit)

- **Welke gegevens:** je gesimuleerde positie op de route, niet je echte locatie.
- **Waarom:** om straatbeelden langs de route te tonen.
- **Wanneer:** tijdens een GPX-route binnen, alleen als je straatbeelden inschakelt. De positie wordt naar Apple of naar Google gestuurd, afhankelijk van je keuze.
- **Zo vermijd je het:** laat straatbeelden uitgeschakeld.
- **Links:** [Kaarten en privacy](https://www.apple.com/legal/privacy/data/nl/apple-maps/), [Privacy bij Google](https://policies.google.com/privacy?hl=nl)

### Firebase Crashlytics (Google)

- **Welke gegevens:** crashrapporten, en fouten van de hoogtediensten en de diensten voor straatbeelden. Als een straatbeeld niet kan worden geladen, bevat het rapport de coördinaten van het gesimuleerde punt op de route.
- **Waarom:** om problemen in de app te vinden en op te lossen.
- **Wanneer:** als de app crasht of als een van deze diensten een fout geeft.
- **Zo vermijd je het:** de app heeft geen instelling om deze rapporten uit te zetten. Als straatbeelden uitgeschakeld blijven, worden er geen coördinaten van straatbeelden verstuurd.
- **Link:** [Privacy bij Firebase](https://firebase.google.com/support/privacy)

## Bronnen

Deze app gebruikt Apple-systeem-UI-assets (SF Symbols) en door gebruikers aangeleverde `.zwo`-bestanden.  
Merkassets van derden (bijv. Strava-knop) worden gebruikt volgens hun merkrichtlijnen.
