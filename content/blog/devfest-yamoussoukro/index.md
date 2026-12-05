---
title: "Talk: L'outillage JavaScript au DevFest Yamoussoukro"
description: Retour sur ma présentation au DevFest Yamoussoukro 2025 — même sujet que Dakar, mais une autre expérience, un autre public, et un déplacement qui valait vraiment le coup.
date: 2025-12-13
tags: Web Standard & Performance, Talk
---

<iframe loading="lazy" src="https://docs.google.com/presentation/d/1pxSYyPwBO1oXnx7nU0klt_atwqYBsA3SgAU1M7DkJ2g/embed?start=false&loop=false" width="100%" height="420" style="border:none;border-radius:8px;" allowfullscreen></iframe>

| | |
|:---|:---|
| **Date** | 13 décembre 2025 |
| **Lieu** | Stade Charles Konan Banny, Yamoussoukro — <img src="/img/devfest.png" alt="DevFest" width="32" eleventy:ignore> [DevFest Yamoussoukro 2025](https://gdg.community.dev/) |

---

<img src="affiche-speaker.jpg" alt="Affiche du GDG Yamoussoukro pour mon talk « Le moteur caché derrière ton framework front-end : les bundlers », DevFest Yamoussoukro, 13 décembre 2025" style="max-width:420px;width:100%;display:block;margin:0 auto;">

![Pendant le talk sur l'outillage JavaScript au DevFest Yamoussoukro](talk-1.jpg)

J'avais déjà présenté ce talk sur l'outillage JavaScript au [DevFest Dakar](/blog/devfest-dakar/) en janvier. Quand l'opportunité s'est présentée de le faire à Yamoussoukro, j'ai pas hésité.

Faire le déplacement jusqu'en Côte d'Ivoire, c'était l'occasion de rencontrer des communautés de développeurs qu'on ne croise pas habituellement. On parle souvent de la scène tech en Afrique de l'Ouest comme d'un tout, mais chaque ville a sa dynamique propre, ses centres d'intérêt, ses questions. Les échanges qu'on a eus surtout autour du développement Front m'ont autant apporté que le talk lui-même.

J'ai beaucoup aimé cette journée.

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:12px;margin:1.5em 0;">
  <video class="lazy-video" preload="none" data-src="/blog/devfest-yamoussoukro/salle.mp4" width="100%" style="border-radius:8px;aspect-ratio:540 / 960;" loop muted playsinline aria-label="La salle pendant le talk"></video>
  <video class="lazy-video" preload="none" data-src="/blog/devfest-yamoussoukro/stade.mp4" width="100%" style="border-radius:8px;aspect-ratio:480 / 848;" loop muted playsinline aria-label="L'ambiance au Stade Charles Konan Banny"></video>
</div>

![Slide sur le code splitting pendant le talk](talk-3.jpg)

![Au pupitre, devant l'écran du DevFest](talk-2.jpg)

## Yamoussoukro, au-delà du DevFest

Le déplacement, c'était aussi l'occasion de découvrir la ville.

<img src="stade-charles-konan-banny.jpg" alt="Le Stade Charles Konan Banny, où se tenait le DevFest" style="max-width:420px;width:100%;display:block;margin:0 auto;">

![La Basilique Notre-Dame de la Paix](basilique-notre-dame-de-la-paix.jpg)

![Les crocodiles de Yamoussoukro](crocodiles-yamoussoukro.jpg)

---

Le contenu du talk couvre 4 mécanismes fondamentaux derrière les bundlers modernes (Webpack, Vite, Rollup...) :

**Minification** — réduire le poids des fichiers en supprimant les commentaires, espaces et en renommant les variables. Un fichier passe de 228 à 98 caractères, le comportement reste identique.

**Bundling** — concaténer plusieurs modules en un seul fichier pour limiter les requêtes HTTP.

**Tree Shaking** — supprimer le code non utilisé. Ça ne fonctionne qu'avec des ES modules (exports nommés). L'exemple qui illustre bien : moment.js (~250 Ko) vs day.js (~7 Ko) pour le même usage de dates.

**Code Splitting** — charger les fichiers à la demande plutôt que tout d'un coup. La primitive native, c'est l'import dynamique :

```js
document.querySelector('button').addEventListener("click", async () => {
  const { hello } = await import("./utils/hello.js");
  console.log(hello("Sir Kane"));
});
```

Le détail complet de chaque concept est dans le [compte rendu du DevFest Dakar](/blog/devfest-dakar/).

## Pour aller plus loin

- Le retour en images du GDG Yamoussoukro : [le post LinkedIn « ThrowBack… DevFest 2025 Yamoussoukro »](https://www.linkedin.com/feed/update/urn:li:activity:7516079073039851521/)
- Les slides : [ouvrir en plein écran](https://docs.google.com/presentation/d/1pxSYyPwBO1oXnx7nU0klt_atwqYBsA3SgAU1M7DkJ2g/present)
- Le code source des démos : [github.com/sir-kain/js-tools](https://github.com/sir-kain/js-tools)
- [Code splitting avec les directives Astro](https://docs.astro.build/fr/reference/directives-reference/#directives-client)
- [Bundlephobia — voir la taille d'un package npm](https://bundlephobia.com/)
