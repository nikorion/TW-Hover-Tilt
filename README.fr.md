# TW-Hover-Tilt

[English](README.md) · **Français**

![Status](https://img.shields.io/badge/status-experimental-orange)

Un widget TiddlyWiki qui enveloppe le Web Component de [hover-tilt](https://hover-tilt.simey.me) pour appliquer un effet 3D d'inclinaison/reflet au pointeur sur n'importe quel contenu.

## Ce que c'est

TiddlyWiki ne comprend ni npm ni les modules ES : il évalue les tiddlers JS dans une sandbox `function(module, exports, require)`, qui échoue sur `import`/`export`. hover-tilt (lui-même écrit en Svelte 5) fournit son propre Web Component prébuilt — un `<hover-tilt>` autonome, sans dépendance, qui s'enregistre lui-même. Ce plugin vendore ce fichier tel quel (`src/hover-tilt/modules/hover-tilt.min.js` : en-tête TW ajouté, son unique instruction ESM `export` retirée, minifié avec terser), et un widget TiddlyWiki classique le charge via `require()` comme n'importe quel autre module, puis pilote directement l'élément `<hover-tilt>` obtenu.

Il fournit un widget :

- `<$HoverTilt>` — habille tout contenu écrit dans son propre corps avec l'effet 3D d'inclinaison/reflet de hover-tilt, en exposant (presque) toute la surface de props de hover-tilt comme attributs
- une internationalisation à la fois côté JS (`modules/lang.js`) et côté wikitext (`language/lingo.tid`), avec `en-GB` et `fr-FR` fournis
- une page interactive, Demo, pour régler tous les attributs à la fois, dans le wiki de dev (`wiki/tiddlers/Demo.tid`) et la [démo en ligne](https://nikorion.github.io/TW-Hover-Tilt/) — non livré avec le plugin

Jusqu'à la v0.1.0 ce plugin compilait son propre wrapper Svelte via Vite ; depuis la v0.2.0 il pilote le Web Component prébuilt de hover-tilt et ne compile plus rien lui-même (voir l'onglet history du plugin pour le journal des versions).

## Prérequis

- [Node.js](https://nodejs.org/) et [pnpm](https://pnpm.io/) (`pnpm@11.9.0` figé dans `package.json`)
- Cloner [tw-dev](https://github.com/nikorion/tw-dev) à côté de ce dépôt : `pnpm dev` l'exécute, et il relie lui-même les plugins nikorion que charge le wiki de dev — depuis les clones placés à côté de celui-ci (`../TW-Math`…), pour que vos modifications y soient prises en direct, sinon depuis une copie en lecture seule qu'il récupère sur GitHub. Ni lien symbolique, ni `TIDDLYWIKI_PLUGIN_PATH`, ni droits administrateur. Seul `pnpm build` a encore besoin de `TIDDLYWIKI_PLUGIN_PATH` : le faire pointer sur `../tw-dev/.state/TW-Hover-Tilt/plugins`, créé par `pnpm dev`.

## Développer

```
pnpm install
```

Tester dans TiddlyWiki, avec reconstruction automatique et rechargement du navigateur à chaque changement sous `src/hover-tilt/` :

```
pnpm dev
```

`pnpm dev` affiche l'URL à ouvrir (port libre aléatoire, réutilisé au lancement suivant). Il exécute le serveur de dev partagé `../tw-dev` (cloné à côté de ce dépôt) : un changement de module JS ou de `plugin.info` redémarre TiddlyWiki, tout autre fichier (`.tid`, `.multids`, `.css`…) est poussé à chaud via SSE, et le navigateur se recharge après un redémarrage.

## Mettre à jour hover-tilt

`src/hover-tilt/modules/hover-tilt.min.js` est un fichier vendoré, committé — il n'est **pas** régénéré automatiquement par `pnpm dev` ni `pnpm build`. Pour récupérer une nouvelle version de hover-tilt :

```
pnpm update:hover-tilt
```

Cette commande enchaîne trois étapes : `pnpm update hover-tilt` (met à jour la dépendance npm), `pnpm vendor:hover-tilt` (lit `node_modules/hover-tilt/dist/hover-tilt.js`, retire son unique instruction ESM `export`, le minifie avec terser, et écrit le résultat dans `modules/hover-tilt.min.js` avec un en-tête TW/licence tout neuf — `@date` y désigne la date de vendoring, pas une date de release hover-tilt), puis `pnpm build` pour confirmer que le plugin se charge toujours correctement.

## Tester

Il n'y a pas de suite de tests automatisés. « Tester » signifie ici :

```
pnpm lint         # ESLint sur les modules côté TiddlyWiki (hover-tilt.min.js exclu, car vendoré)
pnpm build        # dist/TW-Hover-Tilt-Plugin.json + docs/ (wiki de démo, publié par la CI)
```

Le wiki de dev prend le thème Folio dans les sources locales de [TW-Themes](https://github.com/nikorion/TW-Themes). La démo ne le contient pas : elle charge le thème publié à son ouverture (`demo/online-theme.tid`), et s'ouvre avec Vanilla si elle n'y parvient pas.

Un `pnpm build` qui passe est un signal fort : ça prouve que chaque fichier `.tid`/`.info` se parse et que le graphe de `require()` de chaque module se résout. Ça ne prouve **pas** que le widget s'affiche correctement dans un navigateur — à vérifier manuellement dans un navigateur (URL affichée par `pnpm dev`) après `pnpm dev`.

## Installation

**Démo en ligne** : [https://nikorion.github.io/TW-Hover-Tilt/](https://nikorion.github.io/TW-Hover-Tilt/) — pour essayer le plugin avant de l'installer.

**Depuis la bibliothèque de plugins nikorion** (TiddlyWiki propose ensuite chaque nouvelle version en mise à jour) :

1. Sur [nikorion.github.io/TW-Plugin-Library](https://nikorion.github.io/TW-Plugin-Library/), glisser le bouton **Bibliothèque de plugins nikorion** sur votre wiki (une fois par wiki).
2. Ouvrir *Panneau de configuration → Plugins → Obtenir d'autres plugins → Ouvrir la bibliothèque de plugins*, choisir l'onglet nikorion et installer **Hover Tilt**.

**À la main** : télécharger [`TW-Hover-Tilt-Plugin.json`](https://nikorion.github.io/TW-Hover-Tilt/TW-Hover-Tilt-Plugin.json) et le glisser-déposer sur votre wiki.

Nécessite TiddlyWiki ≥ 5.3.8.

## Licence

MIT — voir `src/hover-tilt/licence.tid`. Inclut hover-tilt (MPL-2.0) et le runtime Svelte qu'il embarque (MIT).
