# ferme-de-revert
Site web de la Ferme de Revert

## Contenu

- `index.html` : la page d'accueil (styles et scripts inclus). Elle s'ouvre directement dans un navigateur, sans installation.

- `beaufort.html` : la page « Fabrication du Beaufort » (onglet du menu), avec les 11 étapes. Elle reprend les styles communs de `index.html` : si l'on change les couleurs ou le menu, les changer dans les deux fichiers.

- `images/logo/` : le logo de la ferme (médaillon rond : vache Tarine, château de Revert, falaise, Beaufort, ruban « Ferme de Revert »). `logo-ferme-de-revert-chene.png` (1024 × 1024, fond transparent) : le logo avec l'anneau et le ruban dans le chêne miel clair des planches ; les `.webp` en sont tirés (96, 160, 256 et 512 px de côté pour le bandeau : le navigateur prend la taille adaptée à l'écran ; `logo-1024.webp` pour l'affichage en grand, chargé seulement quand on clique sur le logo). `logo-ferme-de-revert.png` est l'original, aux couleurs d'origine.

- `images/chateau-de-revert.jpg` : la photo du château (rubrique « Nous trouver »). À mettre en ligne avec la page.

- `images/` : aussi une photo par fromage (carrousel et liste des prix).

- `images/ardoise.webp` (2560 × 1440, paysage) et `images/ardoise-mobile.webp` (900 × 1950, téléphone tenu droit) : la grande ardoise unique en fond, image de synthèse calculée pour le site.

- `assets/img/` : le bois des cadres. Utilisé : `chene-miel-clair.webp` et `chene-miel-clair-horizontal.webp` (même bois pivoté de 90°). Autres teintes : `chene-miel` (plus orangé, d'après le ruban du logo), `chene` (miel d'origine), `chene-clair` (variante claire). Textures tirées de la capture Texturize (801 × 801), remplaçables sous les mêmes noms.

## Rubriques

- Accueil, avec l'indication d'ouverture du magasin en direct
- Nos fromages (carrousel des quatre fromages et de leurs prix)
- La ferme
- Fabrication du Beaufort (page séparée : `beaufort.html`)
- Commander (avec un calculateur de raclette)
- Nous trouver (adresse, horaires, contact)

## Mettre à jour

- **Fromages, prix et photos** : modifier uniquement la liste `prix-liste` dans `index.html`. Le carrousel et le calculateur la suivent.
- **Horaires** : à modifier à quatre endroits (carte « Le magasin », tableau « Nous trouver », `creneaux` dans le script, données structurées en tête de fichier), ainsi que dans la balise `description`.
- **Étapes du Beaufort et photos** : modifier la liste `etapes` dans le script de `beaufort.html`. Pour une photo, indiquer son fichier dans `photo` (par exemple `images/beaufort/01-caillage.jpg`).
- **Menu** : il est présent dans `index.html` et dans `beaufort.html`.
- **Taille du logo** : il garde la même taille en haut de page comme en faisant défiler : 112 px sur ordinateur, 84 px sur tablette, 56 px sur téléphone. Pour la changer, modifier `--logo` dans les deux fichiers ; sur ordinateur, `--nav-h` (hauteur du bandeau) doit valoir la taille du logo + 12 px.
- **Logo en grand** : un clic sur le logo du bandeau l'affiche en grand au centre de l'écran (fenêtre `logo-grand`, dans les deux fichiers) ; un clic, la touche Échap ou le bouton × le referme. Le nom « Ferme de Revert » reste le lien vers l'accueil.
- **Adresse et téléphone** : rechercher et remplacer dans `index.html`.
- **Cadres en chêne** : classe `planche-chene`. Un petit script en fin de page oriente les veines selon la forme (`planche--h` ou `planche--v`). Chêne clair : ajouter `class="chene-clair"` à la balise `<html>`, ou changer `--oak-texture-v` et `--oak-texture-h`.

## À faire

- Ajouter les photos retravaillées des étapes du Beaufort (dossier `images/beaufort/`)
- Confirmer avec la ferme le texte de la « mise en cercle » et la durée d'affinage (6 mois sur la page Beaufort, « plus d'un an » sur la fiche du Beaufort Chalet d'Alpage)

- Remplacer à terme les petites photos (tomme, Beaufort) par des fichiers plus grands
- Ajouter les mentions légales (dont le crédit de la photo du château)
- Ajouter une image de partage (`og:image`) et l'adresse définitive du site (`canonical`)
