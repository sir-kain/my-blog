---
title: "Mes mixins Sass pour les media queries, et ce que le CSS sait faire seul aujourd'hui"
description: En 2021, je démarrais tous mes projets avec des mixins Sass pour gérer les breakpoints. En 2026, le CSS natif fait presque tout le travail.
date: 2026-12-05
tags: Web Standard & Performance, CSS
---

*English version: [read it in English](/en/blog/media-queries-sass-css-natif/)*

Je l'avoue : je suis fan des standards du web. Mais en 2021, pour écrire des media queries proprement, il fallait encore un préprocesseur. J'avais donc ma petite boîte à outils, [sass-helpers](https://github.com/sir-kain/sass-helpers), avec laquelle je démarrais tous mes projets.

En janvier 2022, George Moller avait partagé sur X les breakpoints les plus utilisés en responsive. J'avais répondu en montrant comment je les combinais avec des variables et des mixins Sass : [mon post](https://x.com/_sir_kane/status/1481006434292842503).

## La version Sass

Le principe : des variables pour les breakpoints, un mixin par taille d'écran, et des media queries rangées directement dans le sélecteur concerné. Voici le fichier de démo du dépôt :

```scss
body {
  background: rgb(129, 240, 129);
  @include tablet {
    background: rgb(228, 228, 144);
  }
  @include desktop {
    background: rgb(226, 104, 104);
  }
}
```

On lit tout de suite ce qui change selon l'écran, sans aller chercher un bloc `@media` à l'autre bout du fichier. C'était tout l'intérêt.

## La même chose en CSS natif, en 2026

Depuis 2023, deux standards sont disponibles dans tous les navigateurs principaux :

- **L'imbrication CSS** (nesting) : on peut écrire un `@media` à l'intérieur d'un sélecteur, sans Sass.
- **La syntaxe par plages** des media queries : `(width >= 768px)` au lieu de `(min-width: 768px)`, plus lisible.

Le même exemple, sans aucun outil de build (breakpoints donnés à titre d'exemple) :

```css
body {
  background: rgb(129 240 129);

  @media (width >= 768px) {
    background: rgb(228 228 144);
  }

  @media (width >= 1024px) {
    background: rgb(226 104 104);
  }
}
```

## Ce qui manque encore

Le seul vrai avantage qui reste à Sass ici, c'est de **nommer** les breakpoints. Le standard prévu pour ça s'appelle `@custom-media` :

```css
@custom-media --tablet (width >= 768px);

body {
  @media (--tablet) { /* ... */ }
}
```

Mais en décembre 2026, aucun navigateur ne le prend encore en charge ([statut](https://web-platform-dx.github.io/web-features-explorer/features/custom-media-queries/)). En attendant, je garde les valeurs en clair, ou je laisse un outil comme PostCSS faire la conversion.

Autre piste : pour un composant, la bonne question n'est souvent plus « quelle est la taille de l'écran ? » mais « quelle place ai-je dans mon conteneur ? ». Les **container queries** (`@container`), elles aussi disponibles partout depuis 2023, répondent à ça.

## Ce que j'en retiens

Mes mixins n'étaient pas une erreur : ils comblaient un manque du CSS. Le web a fini par standardiser ce que les outils faisaient à sa place. C'est pour ça que j'aime suivre les standards : un jour, le navigateur fait le travail tout seul, et on supprime une dépendance.

## Pour aller plus loin

- Le dépôt : [github.com/sir-kain/sass-helpers](https://github.com/sir-kain/sass-helpers)
- [L'imbrication CSS sur MDN](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_nesting)
- [La syntaxe par plages des media queries sur MDN](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_media_queries/Using_media_queries#syntax_improvements_in_level_4)
- [Les container queries sur MDN](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_containment/Container_queries)
- [Le statut de `@custom-media`](https://web-platform-dx.github.io/web-features-explorer/features/custom-media-queries/)
