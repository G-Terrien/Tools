# Tools — Portail des applications

Page d'accueil unique donnant accès aux applications en ligne pour l'enseignement.

**Site :** https://g-terrien.github.io/Tools/

## Structure

- `index.html` — la page-portail (HTML + CSS + SVG inline, sans framework ni dépendance)
- `404.html` — page d'erreur 404 (même charte)
- `correcteur-orthographe.html`, `street-of-porterie.html` — applications hébergées directement dans ce dépôt

## Applications référencées

| Application | Lien |
|---|---|
| Correcteur d'orthographe | `correcteur-orthographe.html` |
| Automatismes | https://g-terrien.github.io/Automatisme/ |
| Aide à la correction de devoirs | https://g-terrien.github.io/Aide-la-correction-de-devoir/ |
| Plan de classe | https://g-terrien.github.io/Plan-de-classe/ |
| Générateur de figures | https://g-terrien.github.io/Generateur_figure/generateur%20reperes.html |
| Horloge d'épreuve | https://g-terrien.github.io/horloge/ |
| Street of Porterie | `street-of-porterie.html` |
| Veille actualité | https://g-terrien.github.io/Veille-actualite/ |

> Remarque : « Générateur de figures » pointe directement vers `generateur reperes.html` car la racine de ce dépôt affiche le README.

## Charte graphique

La charte reprend le préambule LaTeX de l'auteur (tcolorbox, xcolor, fancyhdr).

### Couleurs

| Variable | Valeur | Origine LaTeX |
|---|---|---|
| `mycyan` | `#00d4e6` | `\definecolor{mycyan}{rgb}{0,0.83,0.9}` |
| `myyellow` | `#ffffcc` | `\definecolor{myyellow}{rgb}{1,1,0.8}` |
| Bleu titres | `#1a3f8f` | `\sectionfont{\color{blue}}` |
| Rouge en-têtes | `#cc0000` | `\lhead{\color{red}…}` |
| Gris | `#808080` | ombres / texte secondaire |

### Éléments

- **Boîte de titre** (type `\MyTitle`) : fond `myyellow`, bordure `mycyan` 2 pt, coins arrondis 6 mm, ombre portée grise, **spirale de Fibonacci en SVG** (quarts de cercle de rayons 1, 1, 2, 3, 5, 8, 13, 21 — tracés d'un seul trait, carrés de Fibonacci en filigrane, `viewBox` calé sur la vraie boîte englobante des arcs).
- **En-tête** (type `fancyhdr`) : `\lhead` « Outils » et `\rhead` « HDO Terrien » en rouge gras.
- **Cartes** (type `tcolorbox`) : fond blanc, bordure `mycyan` 2 pt, coins arrondis 4 mm, ombre `black!20`, titres en noir gras, icône SVG cyan par application, lien « Ouvrir l'application » en bleu gras.
- Police **Segoe UI**, fond de page blanc, pas de signature ni de date.

### Mise en page

Les cartes des applications forment un agencement flexible **centré** (`flex`, `wrap`, `justify-content: center`) : elles se répartissent en lignes et colonnes équilibrées selon la largeur de l'écran, jamais empilées en une seule colonne sur grand écran.

## Ajouter une application

1. Ajouter une carte `<a class="carte" href="…">` dans `<div class="grille">` de `index.html`, avec son icône SVG cyan, un titre, une description et le lien « Ouvrir l'application ».
2. Mettre à jour le tableau des applications dans ce README.
3. Commiter sur `main` — GitHub Pages déploie automatiquement (1 à 2 minutes).

## Règles de travail

- Modifications uniquement sur `main` (déploiement GitHub Pages depuis la racine de `main`).
- Tout doit tenir dans les fichiers HTML : pas de framework, pas de build, pas de dépendance.
- Messages de commit en français.
- Après publication, vérifier le rendu sur https://g-terrien.github.io/Tools/ (le navigateur peut mettre en cache : Ctrl+F5).
