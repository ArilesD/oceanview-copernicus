# OcéanView - Exploration de données marines

Projet universitaire réalisé en équipe, avec des tâches partagées entre le traitement des données et le développement de l’application.

OcéanView permet de :
- Filtrer des mesures de température de surface, de salinité et de chlorophylle-a sur une carte.
- Suivre l’évolution d’un indicateur, comparer deux indicateurs et visualiser la répartition des mesures dans des graphiques.
- Créer un compte local et enregistrer des sélections en favoris.

**Outils :** Python, Flask, MySQL, Leaflet et Plotly.

[Présentation du projet dans mon portfolio](https://ariles.pages.dev/#fiche-oceanview)

## Aperçus du projet

L’application utilise les mesures historiques [Copernicus Marine](https://marine.copernicus.eu/) de 2024-2025 du projet d’origine.

### Explorer les mesures sur une carte

Choisir un indicateur, une zone et une période pour afficher les mesures. Ici, les couleurs représentent la température de surface de l’eau en Europe, du 26 octobre au 2 novembre 2025.

![Carte de la température de surface de l’eau en Europe, avec sa légende en degrés Celsius.](docs/carte-temperature.jpg)

### Suivre l’évolution d’un indicateur

Afficher une courbe sur la période choisie. Cet exemple montre l’évolution de la température de surface entre décembre 2024 et novembre 2025. Les autres vues permettent de comparer deux indicateurs ou d’observer la répartition des mesures.

![Courbe d’évolution de la température de surface, avec les commandes de choix de l’indicateur et de la période.](docs/graphique-evolution.jpg)

### Retrouver une sélection en favoris

Enregistrer une zone, un indicateur et une période dans son compte, puis cliquer sur **Voir sur la carte** pour retrouver cette sélection.

![Favori enregistré pour la température de surface en Europe du 26 octobre au 2 novembre 2025.](docs/favoris-selection.jpg)

## Télécharger et lancer

1. Installe [Python 3.14](https://www.python.org/downloads/) si besoin, en cochant **Add python.exe to PATH**.
2. [Télécharge le projet en ZIP](https://github.com/ArilesD/oceanview-copernicus/archive/refs/heads/main.zip), fais **Extraire tout**, puis ouvre le dossier extrait.
3. Double-clique sur **LANCER.cmd**.

Le premier lancement nécessite Internet pour installer les bibliothèques. Garde la fenêtre de lancement ouverte pendant l’utilisation et appuie sur **Entrée** dans cette fenêtre pour arrêter le projet.

Le lancement installe MySQL si nécessaire, télécharge et importe les mesures originales, puis ouvre le site. Cette première préparation peut prendre plusieurs minutes. Les ouvertures suivantes réutilisent la base installée.

Crée ton compte via **Inscription** avec un mot de passe d’au moins huit caractères, puis connecte-toi. Les comptes sont propres à ton installation.

La carte et les graphiques nécessitent Internet.

## Comprendre les fichiers

| Fichier ou dossier | Rôle |
| --- | --- |
| `LANCER.cmd` et `lancer.py` | Préparent et démarrent le projet. |
| `mysql_local.py` | Prépare la base MySQL locale. |
| `app/controllers/` | Pages et données demandées par la carte et les graphiques. |
| `app/models/` | Requêtes et accès à MySQL. |
| `app/templates/` et `app/static/` | Interface, carte et graphiques. |
| `donnees.py` et `donnees.json` | Téléchargement et provenance des mesures originales. |
| `app/schema.sql` | Tables des comptes et favoris de ton installation. |
