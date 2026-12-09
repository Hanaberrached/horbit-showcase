<p align="center">
  <img src="assets/logo-horbit.png" width="200" alt="Logo Horbit">
</p>

# Horbit

**Observation de la Terre, prévision des passages et analyse de données satellites.**

Un projet de **Hana Berrached**.

Horbit aide à savoir quand une prochaine image satellite peut couvrir un lieu et quelles sont les chances que le ciel soit dégagé. L’application réunit un globe 3D, les passages de Sentinel-2 et Landsat, les archives d’images et un suivi des réceptions radio du réseau SatNOGS.

[Essayer Horbit](https://horbit.hanaberrached.com/) · [Explorer l’API](https://horbit.hanaberrached.com/api) · [Mon portfolio](https://hanaberrached.com/)

## Aperçu en images

### Globe et prochains passages

<img src="https://github.com/user-attachments/assets/18284e8f-1987-4578-82e8-eb21bcf2b494" width="100%" alt="Horbit — globe 3D, trajectoires et prochains passages au-dessus de Paris">

### Analyse du ciel et suivi radio

<p>
  <img src="https://github.com/user-attachments/assets/da27fff0-1664-47a9-bfd8-a86458d5babb" width="49%" alt="Horbit — estimation de l’attente d’une image claire">
  <img src="https://github.com/user-attachments/assets/415d3c3f-b3b1-427e-bca5-6cec1fbe1126" width="49%" alt="Horbit — catalogue satellite et statuts radio SatNOGS">
</p>

<sub>Captures de la démonstration publique du 9 décembre 2026.</sub>

## Fonctionnalités

- **Globe interactif.** Choisir un point sur Terre, rechercher une ville ou saisir des coordonnées GPS, puis visualiser les trajectoires, les traces au sol et les bandes de couverture des satellites.
- **Prochains passages.** Calculer les survols de Sentinel-2A, 2B, 2C, Landsat 8 et Landsat 9 sur dix jours, en tenant compte de la couverture du lieu et de l’éclairage solaire. Les plans d’acquisition ESA complètent le suivi de Sentinel-2.
- **Archives d’images.** Parcourir les acquisitions des 180 derniers jours et distinguer la couverture nuageuse de la tuile de la classification au point sélectionné lorsqu’elle est disponible.
- **Analyse du ciel.** Consulter l’attente estimée d’une image claire, comparer les prévisions aux observations et explorer la fiabilité du modèle, l’empreinte nuageuse et la carte des chances.
- **Suivi radio SatNOGS.** Explorer les observations du réseau, les stations contributrices et l’historique des réceptions, avec des statuts calculés selon la couverture effective des données.
- **API publique.** Consulter les données via une API de lecture documentée et une spécification OpenAPI.

## Un parcours simple

1. Rechercher un lieu ou le sélectionner sur le globe.
2. Consulter les prochaines possibilités de prise de vue.
3. Examiner l’historique d’images et les conditions nuageuses.
4. Explorer l’analyse du ciel ou le suivi radio des satellites.

## Technologies et architecture

| Partie | Technologies et rôle |
| --- | --- |
| Interface | React, JavaScript et Vite pour les vues et la navigation. |
| Visualisation orbitale | CesiumJS pour le globe 3D et satellite.js pour la propagation SGP4 dans un Web Worker. |
| API et intégrations | Node.js pour les sources de données, les archives, le cache et l’API publique. |
| Analyse de données | Python pour la collecte, la préparation des observations et l’entraînement des modèles de ciel clair. |
| Surveillance radio | LangGraph pour le pipeline de collecte et DuckDB pour le stockage et les agrégations SatNOGS. |

## Mon travail sur le projet

Je développe Horbit de l’interface aux traitements de données. Le projet associe visualisation 3D, calculs orbitaux, intégration de sources ouvertes et analyse prédictive. Je travaille aussi sur la traçabilité des résultats, la comparaison des prévisions aux observations et la restitution des données dans une interface accessible.

## Sources de données

Les données proviennent notamment de CelesTrak, ESA / Copernicus, USGS / Landsat, Microsoft Planetary Computer, Element 84 Earth Search et Open-Meteo.

Les observations radio proviennent de SatNOGS Network et SatNOGS DB, un projet de la Libre Space Foundation, sous licence CC BY-SA 4.0. Les données météo sont attribuées à Open-Meteo, ECMWF et Météo-France, sous licence CC BY 4.0.

Les estimations de ciel clair et les statuts radio s’accompagnent de leur contexte et des observations disponibles dans l’application.
