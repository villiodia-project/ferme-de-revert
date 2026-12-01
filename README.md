# ferme-de-revert
Site web de la Ferme de Revert

## Contenu

- `index.html` : le site complet, sur une seule page (styles et scripts inclus). Il s'ouvre directement dans un navigateur, sans installation.

- `images/chateau-de-revert.jpg` : la photo du château (rubrique « Nous trouver »). À mettre en ligne avec la page.

- `images/` : aussi une photo par fromage (carrousel et liste des prix).

- `images/ardoise.webp` (2560 × 1440, paysage) et `images/ardoise-mobile.webp` (900 × 1950, téléphone tenu droit) : la grande ardoise unique en fond, image de synthèse calculée pour le site.

- `assets/img/` : le bois des cadres. `chene.webp` et `chene-horizontal.webp` (même bois pivoté de 90°), `chene-clair.webp` et `chene-clair-horizontal.webp` (variante claire). Textures extraites de la capture Texturize (801 × 801), remplaçables sous les mêmes noms.

## Rubriques

- Accueil, avec l'indication d'ouverture du magasin en direct
- Nos fromages (carrousel des quatre fromages et de leurs prix)
- La ferme
- Commander (avec un calculateur de raclette)
- Nous trouver (adresse, horaires, contact)

## Mettre à jour

- **Fromages, prix et photos** : modifier uniquement la liste `prix-liste` dans `index.html`. Le carrousel et le calculateur la suivent.
- **Horaires** : à modifier à quatre endroits (carte « Le magasin », tableau « Nous trouver », `creneaux` dans le script, données structurées en tête de fichier), ainsi que dans la balise `description`.
- **Adresse et téléphone** : rechercher et remplacer dans `index.html`.
- **Cadres en chêne** : classe `planche-chene`. Un petit script en fin de page oriente les veines selon la forme (`planche--h` ou `planche--v`). Chêne clair : ajouter `class="chene-clair"` à la balise `<html>`, ou changer `--oak-texture-v` et `--oak-texture-h`.

## À faire

- Remplacer à terme les petites photos (tomme, Beaufort) par des fichiers plus grands
- Ajouter les mentions légales (dont le crédit de la photo du château)
- Ajouter une image de partage (`og:image`) et l'adresse définitive du site (`canonical`)
