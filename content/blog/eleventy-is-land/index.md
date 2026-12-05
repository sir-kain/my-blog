---
title: "Quand ma démo is-land est passée dans l'Eleventy Changelog"
description: En 2022, j'ai converti une vieille app interactive en site Eleventy avec le web component is-land et mes composants Lit. Zach Leatherman l'a montrée dans l'Eleventy Changelog №17.
date: 2026-12-05
tags: Web Standard & Performance, Eleventy, Web Components
---

*English version: [read it in English](/en/blog/eleventy-is-land/)*

En août 2022, Eleventy venait de sortir [`is-land`](https://github.com/11ty/is-land), un petit web component pour gérer les composants côté client. J'ai voulu l'essayer sur un vrai cas plutôt que sur un « Hello world ». J'ai donc repris une vieille app dynamique et interactive, et je l'ai convertie en site Eleventy.

Deux jours plus tard, Zach Leatherman, le créateur d'Eleventy, montrait ma démo en direct dans l'[Eleventy Changelog №17](https://www.youtube.com/watch?v=hJAtWQ9nmKU). Je l'ai filmé avec mon téléphone :

<video preload="metadata" src="/blog/eleventy-is-land/eleventy-changelog-17.mp4" width="100%" style="border-radius:8px;max-width:360px;display:block;margin:0 auto;" controls muted playsinline></video>

## L'app de départ

C'était un petit configurateur : à gauche, une liste d'offres d'hébergement récupérées depuis l'API publique de Clever Cloud ; au milieu, les tailles disponibles pour l'offre choisie ; à droite, un panier ; et en haut, un total qui se met à jour. Les briques interactives étaient déjà des web components écrits avec [Lit](https://lit.dev/) : `cc-variant`, `cc-flavor`, `cc-cart` et `cc-counter`.

Avant, tout se faisait dans le navigateur : la page arrivait vide, un `fetch` allait chercher les offres, puis le JavaScript construisait la liste.

## Ce que j'ai changé avec Eleventy et is-land

**Les données au moment du build.** Avec [`@11ty/eleventy-fetch`](https://www.11ty.dev/docs/plugins/fetch/), un fichier `_data/variants.js` appelle l'API une seule fois et met la réponse en cache pour un jour. La liste des offres est donc générée en HTML, et elle est là dès le premier affichage.

**Chaque composant devient une « île ».** Dans le template, chaque composant Lit est entouré d'un `<is-land>` qui charge son propre script :

```html
{% raw %}{% for item in variants %}
  <is-land import="./js/components/variant.js">
    <cc-variant variant="{{ item.variant | dump }}" flavors="{{ item.flavors | dump }}"></cc-variant>
  </is-land>
{% endfor %}{% endraw %}
```

Le reste de la page reste du HTML statique. Seules les îles chargent du JavaScript, et seulement quand on en a besoin.

**Les îles se parlent par des événements.** Quand on choisit une offre, `cc-variant` émet un `CustomEvent`. Un petit script crée alors à la volée de nouvelles îles pour les tailles, puis pour le panier, et le compteur se met à jour à chaque ajout ou suppression. Pas de store, pas de framework : des événements du navigateur.

## Ce que j'en ai retenu

- **L'intégration avec des web components existants était simple.** Je n'ai pas réécrit mes composants Lit : je les ai juste posés dans des îles.
- **L'expérience de développement était agréable.** Eleventy pour le HTML et les données, `is-land` pour l'hydratation, et c'est tout.
- **Les îles, c'est une question de « quand ».** C'est la même idée que dans mon talk sur le [lazy-loading](/blog/lazy-loading/) : ne charger le JavaScript qu'au moment où il sert.

Aujourd'hui, la démo en ligne ne charge plus les offres, mais le code est toujours sur GitHub.

## Pour aller plus loin

- Le code source : [github.com/sir-kain/11ty-client-components](https://github.com/sir-kain/11ty-client-components)
- La démo (2022) : [11ty-cc-tp.netlify.app](https://11ty-cc-tp.netlify.app/)
- `is-land` : [github.com/11ty/is-land](https://github.com/11ty/is-land)
- L'épisode : [Eleventy Changelog №17 sur YouTube](https://www.youtube.com/watch?v=hJAtWQ9nmKU)
- Mon post de l'époque sur [X](https://x.com/_sir_kane/status/1562115808171622400)
