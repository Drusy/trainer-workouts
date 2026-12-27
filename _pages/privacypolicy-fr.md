---
layout: post
title: Politique de confidentialité
permalink: /fr/privacy/
lang: fr
---

# {{ site.app_name }}
# Politique de confidentialité

Dernière mise à jour : 27 décembre 2026

## À propos

{{ site.app_name }} est une application iOS pour le vélo, en intérieur et en extérieur. Elle fonctionne avec des appareils Bluetooth (fréquence cardiaque, cadence et home trainer) et propose des entraînements structurés, des parcours GPX, le mode Pixel Ride et un historique des séances.

## Avertissement

Cette application n'est pas une application officielle de Zwift, de Strava, ni d'aucun fabricant de home trainer ou de capteur.  
C'est un outil d'entraînement indépendant.

## Données utilisées

{{ site.app_name }} peut accéder aux données suivantes pour fournir ses fonctionnalités :

- Données Bluetooth des appareils appairés (fréquence cardiaque, cadence, puissance, vitesse)
- Données d'entraînement et de séance (durée, mesures, historique)
- Paramètres de profil optionnels (poids, FTP)
- Position, optionnelle (uniquement si vous l'autorisez)
- Données Apple Santé, optionnelles (uniquement si vous l'autorisez)
- Connexion à Strava, optionnelle (uniquement si vous l'activez)
- Notifications locales, optionnelles (uniquement si vous les autorisez)

### Position

- **Pourquoi :** pour créer des parcours GPX, afficher et enregistrer vos sorties en extérieur et, si vous le choisissez, adapter le mode Pixel Ride à la météo du dehors.
- **Quand :** pendant que vous utilisez l'app. Pendant une sortie en extérieur, le suivi peut continuer quand l'app est en arrière-plan.
- **Où vont ces données :** les positions d'une sortie sont enregistrées avec la séance, sur votre appareil. Elles sont incluses dans les fichiers envoyés à Strava ou que vous exportez. Les services qui reçoivent une position ou des points de parcours sont listés dans « Services tiers ».
- **Comment l'éviter :** n'autorisez pas l'accès à la position, ou retirez-le plus tard dans les réglages de l'iPhone.

### Apple Santé

- **Quelles données :** l'app demande à lire et à écrire les entraînements, l'énergie active, la distance à vélo, la fréquence cardiaque, la puissance, la cadence et la vitesse à vélo.
- **Pourquoi :** pour afficher et enregistrer vos séances de vélo. L'Apple Watch peut fournir votre fréquence cardiaque pendant une séance.
- **Quand :** uniquement si vous l'autorisez.
- **Comment l'éviter :** n'autorisez pas l'accès à Apple Santé, ou retirez-le plus tard dans les réglages de l'iPhone.

## Stockage des données

- Les fichiers d'entraînement et de séance sont stockés localement sur votre appareil.
- Les entraînements importés ou créés sont stockés localement.
- Les positions d'une sortie en extérieur sont stockées localement, avec la séance.
- Les résultats du mode Pixel Ride (robot) sont stockés localement, avec la séance. Ils ne sont pas envoyés à Strava.
- Si vous utilisez la météo du dehors dans Pixel Ride, la dernière météo reçue et son heure sont stockées localement, sans votre position.
- Si vous connectez Strava, les fichiers de séance peuvent être envoyés à Strava avec votre compte.
- Nous ne vendons pas de données personnelles.

## Autorisations

Selon les fonctionnalités que vous utilisez, l'application peut demander :

- Autorisation Bluetooth (découverte des appareils et mesures en direct)
- Autorisation de position, pendant l'utilisation (création de parcours, sorties en extérieur et météo du dehors dans Pixel Ride)
- Autorisation Apple Santé (lecture et enregistrement de vos séances)
- Autorisation de notifications (alertes de changement de bloc d'entraînement)
- Accès aux fichiers (import/export des entraînements `.zwo`)

## Achats intégrés et abonnement

Deux séances complètes d'entraînement sont disponibles gratuitement.

Ensuite, il est possible d'obtenir la version Premium pour des séances illimitées avec :

- un abonnement mensuel
- un abonnement annuel

Il est aussi possible d'acheter l'option Lifetime pour des séances illimitées à vie (paiement unique).

## Services tiers

### Strava (optionnel)

- **Quelles données :** vos fichiers de séance, avec les positions de vos sorties en extérieur.
- **Pourquoi :** pour ajouter vos séances à votre compte Strava.
- **Quand :** uniquement si vous connectez votre compte, puis synchronisez une séance ou activez l'envoi automatique.
- **Comment l'éviter :** ne connectez pas Strava, ou ne synchronisez pas vos séances et laissez l'envoi automatique désactivé.
- **Liens :** [API Strava](https://developers.strava.com), [Confidentialité de Strava](https://www.strava.com/legal/privacy)

### Apple Weather (optionnel, désactivé par défaut)

- **Quelles données :** votre position approximative, arrondie à environ 5 km avant d'être envoyée à Apple.
- **Pourquoi :** pour afficher la météo du dehors dans Pixel Ride.
- **Quand :** uniquement dans Pixel Ride, et uniquement si vous choisissez la météo « Comme dehors ». L'app envoie une demande au maximum toutes les 30 minutes. En cas d'échec, elle réessaie après 5 minutes.
- **Comment l'éviter :** gardez un autre réglage de météo. Sans autorisation de position, Pixel Ride fonctionne avec une météo classique.
- **Bon à savoir :** l'option « Réelle » de l'heure du jour calcule le lever et le coucher du soleil sur votre appareil. Elle n'envoie rien.
- **Liens :** [Sources des données météo](https://weatherkit.apple.com/legal-attribution.html), [Confidentialité d'Apple](https://www.apple.com/legal/privacy/)

### Apple Plans

- **Quelles données :** vos recherches de lieux et des points de votre parcours.
- **Pourquoi :** pour trouver des lieux, calculer des itinéraires et trouver le pays d'un parcours.
- **Quand :** quand vous cherchez un lieu, créez un parcours ou importez un parcours qui n'indique pas son pays.
- **Comment l'éviter :** ne cherchez pas de lieu, et ne créez ni n'importez de parcours.
- **Lien :** [Plans et confidentialité](https://www.apple.com/legal/privacy/data/fr/apple-maps/)

### Open-Meteo (service d'altitude par défaut)

- **Quelles données :** les coordonnées de points de votre parcours.
- **Pourquoi :** pour obtenir l'altitude du parcours.
- **Quand :** quand vous créez un parcours, sauf si vous choisissez l'IGN / Géoplateforme.
- **Comment l'éviter :** choisissez l'IGN / Géoplateforme, ou ne créez pas de parcours dans l'app.
- **Lien :** [Confidentialité d'Open-Meteo](https://open-meteo.com/en/terms)

### IGN / Géoplateforme (service d'altitude optionnel)

- **Quelles données :** les coordonnées de points de votre parcours.
- **Pourquoi :** pour obtenir l'altitude du parcours.
- **Quand :** quand vous créez un parcours, uniquement si vous choisissez ce service.
- **Comment l'éviter :** gardez Open-Meteo, ou ne créez pas de parcours dans l'app.
- **Lien :** [Confidentialité de l'IGN](https://www.ign.fr/institut/donnees-caractere-personnel)

### Apple Look Around ou Google Street View (optionnel, désactivé par défaut)

- **Quelles données :** votre position simulée sur le parcours, et non votre position réelle.
- **Pourquoi :** pour afficher des images de rue le long du parcours.
- **Quand :** pendant un parcours GPX en intérieur, uniquement si vous activez les images de rue. La position est envoyée à Apple ou à Google, selon votre choix.
- **Comment l'éviter :** laissez les images de rue désactivées.
- **Liens :** [Plans et confidentialité](https://www.apple.com/legal/privacy/data/fr/apple-maps/), [Confidentialité de Google](https://policies.google.com/privacy?hl=fr)

### Firebase Crashlytics (Google)

- **Quelles données :** les rapports de plantage, et les erreurs des services d'altitude et d'images de rue. Si une image de rue ne se charge pas, le rapport contient les coordonnées du point simulé sur le parcours.
- **Pourquoi :** pour trouver et corriger les problèmes de l'app.
- **Quand :** quand l'app plante ou quand l'un de ces services échoue.
- **Comment l'éviter :** l'app n'a pas de réglage pour désactiver ces rapports. Si les images de rue restent désactivées, aucune coordonnée d'image de rue n'est envoyée.
- **Lien :** [Confidentialité de Firebase](https://firebase.google.com/support/privacy)

## Ressources

Cette application utilise des ressources d'interface du système Apple (SF Symbols) et des fichiers `.zwo` fournis par l'utilisateur.  
Les éléments de marques tierces (ex. : bouton Strava) sont utilisés selon leurs règles de marque.
