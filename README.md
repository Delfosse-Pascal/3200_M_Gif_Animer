# Galerie de GIF animes — Pascal Delfosse

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3200_M_Gif_Animer »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3200_M_Gif_Animer/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 32 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web **statique, hors-ligne**, genere sans framework (HTML/CSS/JS pur).
Theme visuel : **012 — Marche de nuit asiatique** (lanternes rouges, neons jaunes,
vert coriandre, noir nuit, chrome humide).

## Ouverture locale
Double-cliquez sur **`index.html`** a la racine. Aucune connexion Internet requise :
tout le CSS et le JavaScript necessaires sont inlines dans chaque page. Les ressources
distantes (style.css, script.js de filedn.eu) sont un bonus et echouent **silencieusement**
si le reseau est absent (`onerror="this.remove()"`), sans casser la page.

## Structure
```
/index.html                  Accueil racine (grille de 32 collections)
/image/NN/index.html         Page 1 d'une collection (GIF 1-50)
/image/NN/page-2.html        Page 2 d'une collection (GIF 51-100)
/musique/index.html          Scene musicale (7 pistes MP3)
/README.md                   Ce fichier
```
Collections : `image/01` a `image/32`, 100 GIF animes chacune.

## Fonctionnalites
- **Trois menus centres** (triple-verrou CSS !important + style inline + JS one-shot) :
  menu principal (11 liens vers le site Pascal Delfosse, `target="_blank"`),
  menu social (5 reseaux), barre d'outils.
- **Barre d'outils** : bouton **Musique** (ouvre le lecteur en fenetre separee 480x380,
  le son persiste entre les navigations), **Police** (cycle 5 polices,
  persistance `localStorage["font-idx"]`), **Accueil** (lien relatif),
  **Mode clair/sombre** (`data-theme`, persistance `localStorage["theme"]`).
- **Lightbox** plein ecran sur les GIF : clic pour agrandir, Echap pour fermer,
  fleches gauche/droite pour naviguer.
- **Pagination** : 50 GIF par page, navigation Precedent / numeros / Suivant
  (page courante non-cliquable).
- **Variation visuelle** par page : formes de tuiles (cercle, hexagone, losange,
  trapeze, rectangle, carre via clip-path), gradients d'en-tete, motifs d'arriere-plan.
- **Lecteurs audio** HTML5 natifs (`preload="none"`).

## Ressources externes (echec silencieux)
Injectees dans `<head>` avec `onerror="this.remove()"` : canonical, favicons,
`style.css`, `basedusite.css`, `script.js` (defer). Le script distant `menu.js` est
**volontairement exclu** : il executait `header.innerHTML = ... + header.innerHTML`,
ce qui detruisait les boutons de la barre d'outils. Le menu est reproduit en HTML inline.
`script.js` a ete audite (pre-flight) : il n'enrichit que les liens `.social-menu`
(icones SVG + ripple) et ne touche ni le header ni la structure ; conserve.

## Menu principal — table de mapping verifiee (WebFetch, 2026-06-03)
Source de verite : `index_links.js` distant. Chaque URL a ete testee (HTTP 200, page
HTML valide). `Accueil` et `Menu Rapide` pointent vers la racine (fallback documente
pour Menu Rapide, sans equivalent reel dans le catalogue).

| Label menu | URL retenue | Statut HTTP | Source du mapping |
|------------|-------------|-------------|-------------------|
| Accueil | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | racine |
| Menu Rapide | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | fallback racine (aucun equivalent reel) |
| Aleatoire | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html | 200 | index_links.js |
| Mes Bannieres | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html | 200 | index_links.js |
| Musique Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html | 200 | index_links.js |
| Menu Sociaux | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html | 200 | index_links.js |
| Mon Arts | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html | 200 | index_links.js |
| Video en ligne | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html | 200 | index_links.js |
| Clips Video | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html | 200 | index_links.js |
| Folie De Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html | 200 | index_links.js |
| Illution Optique | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html | 200 | index_links.js |

## Recapitulatif chiffre
- Medias indexes : **3207** (3200 GIF + 7 MP3)
- Pages HTML produites : **66**
- Collections : **33** (32 galeries GIF + 1 scene musicale)

## Curseurs
Aucun fichier `.cur` / `.ani` present dans l'arborescence : section non applicable.
