# The Hive — Générateur de présentations de projets

The Hive est une application web légère, en français et sans dépendance, qui transforme les informations d’un projet architectural ou technique en une présentation soignée. Elle fonctionne directement dans le navigateur : aucun compte, serveur ou installation n’est nécessaire.

## Démarrer

- **En ligne :** ouvrez [`index.html`](./index.html) dans GitHub Pages, si Pages est activé pour le dépôt.
- **En local :** téléchargez ou clonez le dépôt et ouvrez `index.html` dans un navigateur moderne. Aucun outil de compilation n’est requis.

## Fonctionnalités

- Aperçu de la présentation mis à jour automatiquement pendant la saisie.
- Modèles de départ résidentiel, commercial, équipement public et réhabilitation.
- Informations générales, indicateurs, description, surfaces par niveau, plans, matériaux, équipements techniques, phases, équipe et galerie d’images.
- Import d’images locales, intégrées à la présentation exportée.
- Plusieurs ambiances graphiques.
- Sauvegarde automatique locale dans le navigateur.
- Export/import du projet en JSON pour le sauvegarder ou le transférer.
- Export d’une présentation HTML autonome et impression ou enregistrement en PDF via le navigateur.
- Mise en page adaptée aux écrans mobiles et à l’impression.

## Utilisation

1. Ouvrez `index.html`.
2. Choisissez un modèle ou saisissez les données du projet dans le panneau de gauche.
3. Ajoutez vos plans, images et informations techniques. L’aperçu se met à jour à mesure que vous travaillez.
4. Utilisez **Sauvegarder JSON** pour conserver une copie modifiable du projet.
5. Utilisez **Exporter HTML** pour créer un fichier de présentation autonome ou **PDF / Imprimer** pour imprimer et enregistrer en PDF.
6. Pour reprendre un projet JSON, choisissez **Charger**.

## Données et confidentialité

Les projets sont enregistrés dans le stockage local du navigateur sur l’appareil utilisé. Les images importées sont incorporées sous forme de données dans le projet et dans la présentation exportée. Le navigateur peut limiter la quantité de données stockée localement : téléchargez régulièrement une sauvegarde JSON, surtout si le projet contient plusieurs grandes images. Le bouton Charger n’envoie pas le fichier à un serveur.

## Déploiement GitHub Pages

Dans les paramètres du dépôt, activez **Pages** et sélectionnez la branche `main` ainsi que le dossier `/ (root)`. GitHub Pages publiera alors `index.html` comme page d’accueil.

## Navigateurs

Utilisez une version récente de Chrome, Edge, Firefox ou Safari. L’export PDF utilise la boîte de dialogue d’impression du navigateur ; choisissez **Enregistrer au format PDF** comme destination.

## Structure

- `index.html` — application complète, styles et logique de génération intégrés.
- `hive_gen_v3.html` et les fichiers HTML historiques — versions antérieures conservées dans le dépôt.

## Licence

Aucune licence n’est actuellement déclarée dans ce dépôt. Contactez les mainteneurs avant toute réutilisation ou redistribution du code.
