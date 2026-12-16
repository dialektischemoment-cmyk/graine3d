# graine3d

La Matrice : deux pages web, chacune dans un seul fichier, avec un lecteur de fichier audio et un micro (lu dans les deux fichiers : `getUserMedia` et un champ de fichier audio).

## Les deux pages

| Dossier | Titre de la page | Statut |
|---|---|---|
| `matrice/` | matrice origine | lu : existe, 1 fichier `index.html` |
| `matrice-v2/` | matrice 2.0 · moteur ultime | lu : existe, 1 fichier `index.html`. Seule la v2 a la vue « son seul » (dernier commit : pour le lecteur et le micro) |

## Ouvrir

Ouvre `index.html` (à la racine) dans un navigateur : il renvoie vers les deux pages.
Chaque page s'ouvre aussi seule : `matrice/index.html` ou `matrice-v2/index.html`.

## Ce qu'elles utilisent

- three.js r128, chargé depuis cdnjs (lu). Déduit : il faut du réseau pour l'ouvrir.
- mp4-muxer, cité 3 fois dans chaque page (lu). Chargé ou seulement cité ? non vérifié.

## Ce qui n'est pas vérifié

- Aucune des deux pages n'a été ouverte dans un navigateur lors de ce rangement : elles marchent ? non vérifié.
- La v2 prolonge l'origine : déduit (même bibliothèques, environ 610 lignes de différence), pas vérifié.
- GitHub Pages : activé ? non vérifié.

## Statuts

lu = vu dans les fichiers · déduit = conclu de ce qui est lu · posé = décidé par le propriétaire · vérifié = essayé pour de vrai.
