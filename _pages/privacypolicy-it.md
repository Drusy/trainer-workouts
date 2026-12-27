---
layout: post
title: Informativa sulla privacy
permalink: /it/privacy/
lang: it
---

# {{ site.app_name }}
# Informativa sulla privacy

Ultimo aggiornamento: 27 dicembre 2026

## Informazioni generali

{{ site.app_name }} è un'app iOS per il ciclismo, al chiuso e all'aperto. Funziona con dispositivi Bluetooth (frequenza cardiaca, cadenza e smart trainer) e offre allenamenti strutturati, percorsi GPX, la modalità Giro pixel e una cronologia delle sessioni.

## Disclaimer

Questa app non è un'app ufficiale di Zwift, Strava o di alcun produttore di trainer/sensori.  
È uno strumento di allenamento indipendente.

## Dati utilizzati

{{ site.app_name }} può accedere ai seguenti dati per fornire le sue funzionalità:

- Dati Bluetooth dei dispositivi associati (frequenza cardiaca, cadenza, potenza, velocità)
- Dati di allenamento e sessione (durata, metriche, cronologia)
- Impostazioni profilo opzionali (peso, FTP)
- Posizione, opzionale (solo se la autorizzi)
- Dati di Apple Salute, opzionali (solo se lo autorizzi)
- Connessione all'account Strava, opzionale (solo se la attivi)
- Notifiche locali, opzionali (solo se le autorizzi)

### Posizione

- **Perché:** per creare percorsi GPX, mostrare e registrare le tue uscite all'aperto e, se lo scegli, adattare la modalità Giro pixel al meteo esterno.
- **Quando:** mentre usi l'app. Durante un'uscita all'aperto, il tracciamento può continuare quando l'app è in background.
- **Dove vanno questi dati:** le posizioni di un'uscita sono salvate con la sessione, sul tuo dispositivo. Sono incluse nei file inviati a Strava o che esporti. I servizi che ricevono una posizione o punti di un percorso sono elencati in "Servizi di terze parti".
- **Come evitarlo:** non autorizzare l'accesso alla posizione, oppure revocalo in seguito nelle impostazioni dell'iPhone.

### Apple Salute

- **Quali dati:** l'app chiede di leggere e scrivere gli allenamenti, l'energia attiva, la distanza in bici, la frequenza cardiaca e la potenza, la cadenza e la velocità in bici.
- **Perché:** per mostrare e salvare le tue sessioni di ciclismo. Apple Watch può fornire la tua frequenza cardiaca durante una sessione.
- **Quando:** solo se lo autorizzi.
- **Come evitarlo:** non autorizzare l'accesso ad Apple Salute, oppure revocalo in seguito nelle impostazioni dell'iPhone.

## Come vengono archiviati i dati

- I file di allenamento e sessione sono salvati localmente sul tuo dispositivo.
- Gli allenamenti importati o creati sono salvati localmente.
- Le posizioni di un'uscita all'aperto sono salvate localmente, con la sessione.
- I risultati della modalità Giro pixel (robot) sono salvati localmente, con la sessione. Non vengono inviati a Strava.
- Se usi il meteo esterno nel Giro pixel, l'ultimo meteo ricevuto e la sua ora sono salvati localmente, senza la tua posizione.
- Se colleghi Strava, i file di sessione possono essere inviati a Strava con il tuo account.
- Non vendiamo dati personali.

## Permessi

In base alle funzionalità che usi, l'app può richiedere:

- Permesso Bluetooth (ricerca dispositivi e metriche live)
- Permesso di posizione, mentre usi l'app (creazione di percorsi, uscite all'aperto e meteo esterno nel Giro pixel)
- Permesso Apple Salute (lettura e salvataggio delle tue sessioni)
- Permesso notifiche (avvisi sui cambi di blocco dell'allenamento)
- Accesso ai file (import/export di allenamenti `.zwo`)

## Acquisti in-app e abbonamenti

Due sessioni complete di allenamento sono disponibili gratuitamente.

Successivamente è possibile sbloccare la versione Premium con sessioni illimitate tramite:

- un abbonamento mensile
- un abbonamento annuale

È inoltre possibile acquistare l'opzione Lifetime con pagamento una tantum per sessioni illimitate a vita.

## Servizi di terze parti

### Strava (opzionale)

- **Quali dati:** i tuoi file di sessione, con le posizioni delle tue uscite all'aperto.
- **Perché:** per aggiungere le tue sessioni al tuo account Strava.
- **Quando:** solo se colleghi il tuo account e poi sincronizzi una sessione o attivi l'invio automatico.
- **Come evitarlo:** non collegare Strava, oppure non sincronizzare le tue sessioni e lascia disattivato l'invio automatico.
- **Link:** [API Strava](https://developers.strava.com), [Privacy di Strava](https://www.strava.com/legal/privacy)

### Apple Weather (opzionale, disattivato per impostazione predefinita)

- **Quali dati:** la tua posizione approssimativa, arrotondata a circa 5 km prima di essere inviata ad Apple.
- **Perché:** per mostrare il meteo esterno nel Giro pixel.
- **Quando:** solo nel Giro pixel, e solo se scegli il meteo "Come fuori". L'app invia al massimo una richiesta ogni 30 minuti. Se una richiesta non riesce, riprova dopo 5 minuti.
- **Come evitarlo:** mantieni un'altra impostazione del meteo. Senza il permesso di posizione, il Giro pixel funziona con un meteo classico.
- **Buono a sapersi:** l'opzione "Reale" dell'ora del giorno calcola l'alba e il tramonto sul tuo dispositivo. Non invia nulla.
- **Link:** [Fonti dei dati meteo](https://weatherkit.apple.com/legal-attribution.html), [Privacy di Apple](https://www.apple.com/legal/privacy/)

### Apple Mappe

- **Quali dati:** le tue ricerche di luoghi e punti del tuo percorso.
- **Perché:** per trovare luoghi, calcolare itinerari e trovare il paese di un percorso.
- **Quando:** quando cerchi un luogo, crei un percorso o importi un percorso che non indica il suo paese.
- **Come evitarlo:** non cercare luoghi e non creare né importare percorsi.
- **Link:** [Mappe e privacy](https://www.apple.com/legal/privacy/data/it/apple-maps/)

### Open-Meteo (servizio di altitudine predefinito)

- **Quali dati:** le coordinate di punti del tuo percorso.
- **Perché:** per ottenere l'altitudine del percorso.
- **Quando:** quando crei un percorso, a meno che tu non scelga IGN / Géoplateforme.
- **Come evitarlo:** scegli IGN / Géoplateforme, oppure non creare percorsi nell'app.
- **Link:** [Privacy di Open-Meteo](https://open-meteo.com/en/terms)

### IGN / Géoplateforme (servizio di altitudine opzionale)

- **Quali dati:** le coordinate di punti del tuo percorso.
- **Perché:** per ottenere l'altitudine del percorso.
- **Quando:** quando crei un percorso, solo se scegli questo servizio.
- **Come evitarlo:** mantieni Open-Meteo, oppure non creare percorsi nell'app.
- **Link:** [Privacy dell'IGN](https://www.ign.fr/institut/donnees-caractere-personnel)

### Apple Look Around o Google Street View (opzionale, disattivato per impostazione predefinita)

- **Quali dati:** la tua posizione simulata sul percorso, non la tua posizione reale.
- **Perché:** per mostrare immagini stradali lungo il percorso.
- **Quando:** durante un percorso GPX al chiuso, solo se attivi le immagini stradali. La posizione viene inviata ad Apple o a Google, in base alla tua scelta.
- **Come evitarlo:** lascia disattivate le immagini stradali.
- **Link:** [Mappe e privacy](https://www.apple.com/legal/privacy/data/it/apple-maps/), [Privacy di Google](https://policies.google.com/privacy?hl=it)

### Firebase Crashlytics (Google)

- **Quali dati:** le segnalazioni di arresto anomalo e gli errori dei servizi di altitudine e di immagini stradali. Se un'immagine stradale non viene caricata, la segnalazione contiene le coordinate del punto simulato sul percorso.
- **Perché:** per trovare e correggere i problemi dell'app.
- **Quando:** quando l'app si arresta in modo anomalo o quando uno di questi servizi non riesce.
- **Come evitarlo:** l'app non ha un'impostazione per disattivare queste segnalazioni. Se le immagini stradali restano disattivate, non viene inviata alcuna coordinata di immagini stradali.
- **Link:** [Privacy di Firebase](https://firebase.google.com/support/privacy)

## Risorse

Questa app utilizza risorse UI di sistema Apple (SF Symbols) e file `.zwo` forniti dall'utente.  
Le risorse di terze parti (es. pulsante Strava) sono utilizzate in conformità alle linee guida dei rispettivi brand.
