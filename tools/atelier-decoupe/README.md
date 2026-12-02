# Atelier Découpe

Un atelier de création dans le navigateur pour préparer des découpes Cricut Joy
(et Joy Xtra) sans passer par l'éditeur de Design Space. On compose ici, puis on
exporte un SVG que Design Space n'a plus qu'à charger et envoyer à la machine.

## Ce que l'outil fait

- **Texte** : 52 polices libres (script, titres, sans serif, serif) et import de
  vos propres fichiers `.ttf`, `.otf` ou `.woff`. Taille en millimètres,
  interlettrage, interligne, alignement, courbure (texte en arc) et soudure des
  lettres pour les polices script.
- **Formes** : rectangle, arrondi, carré, cercle, ovale, triangle, étoile, cœur,
  polygone, étiquette avec trou, flèche, anneau. Les paramètres restent
  modifiables après coup.
- **Images** : un SVG s'importe tel quel (textes exclus) ; un PNG ou JPG est
  vectorisé en noir et blanc avec réglage du seuil.
- **Opérations** : souder, découper (trois morceaux comme dans Design Space),
  contour décalé (fond d'autocollant), décomposer.
- **Tapis** : zones de coupe réelles de la Cricut Joy (10,8 × 15,9 cm sur
  tapis, 11,4 cm de large en Smart Materials jusqu'à 1,22 m), grille en
  centimètres, aimantation au millimètre, alignements.
- **Export** : SVG à l'échelle attendue par Design Space (72 points par pouce)
  ou en millimètres pour Inkscape et Silhouette Studio, option miroir pour le
  flex thermocollant, aperçu PNG, projet `.json` rechargeable. Le travail en
  cours est mémorisé automatiquement dans le navigateur.

## Utilisation

Ouvrez `index.html` dans un navigateur récent (Chrome, Edge, Firefox, Safari).
Les bibliothèques et, si le dossier n'est pas servi par un serveur web, les
polices se chargent depuis des CDN : une connexion internet est nécessaire au
premier chargement. Servi par un serveur local (par exemple
`python3 -m http.server` dans ce dossier), les polices viennent du dossier
`fonts/`.

Ensuite, dans Design Space : Nouveau projet → Charger → Charger l'image →
choisir le SVG → Insérer les images → Tout sélectionner → Attacher (pour garder
la disposition) → Créer. La Cricut Joy n'accepte aucun autre logiciel pour la
découpe elle-même ; cet outil remplace uniquement la partie conception.

## Technique

Une seule page HTML, sans build. Bibliothèques chargées depuis les CDN :
fabric.js 5.3.1 (édition sur canvas), opentype.js 1.3.4 (texte vers chemins),
paper.js 0.12.17 (opérations booléennes), imagetracerjs 1.2.6 (vectorisation).
Les polices du dossier `fonts/` proviennent des paquets Fontsource (licences
SIL Open Font License ou Apache 2.0 selon la police).
