---
title: "Avant l'IA, je me lançais des petits défis : un générateur d'avatars"
description: En 2023, j'ai codé en JavaScript pur un générateur d'avatars à partir des noms. Trois ans plus tard, je le relis et j'y trouve trois bugs instructifs.
date: 2026-12-05
tags: JavaScript, Accessibilité
---

*English version: [read it in English](/en/blog/avatar-from-text/)*

Un soir de janvier 2023, je n'avais pas de sujet particulier et le JavaScript « vanilla » me manquait. Je me suis lancé un petit défi : générer des avatars à partir des noms des utilisateurs, comme les ronds avec initiales qu'on voit partout quand il n'y a pas de photo. Pas de framework, pas de librairie, et pas encore d'IA pour écrire le code à ma place.

Je l'avais [partagé sur X](https://x.com/_sir_kane/status/1614013048569712649) avec une phrase que je pense toujours : peu importe la taille du projet, il y a toujours quelque chose à apprendre en JavaScript.

## Le défi

Une liste de noms en entrée, volontairement piégée :

```js
const names = [
  "Ahmadou Waly Ndiaye",
  "Adji Fatma Mbacke Thioune",
  "23 a33",
  "Moustapha Gueye",
  "Ndeye Binta",
  " ko",
  "Inno",
];
```

En sortie, un rond coloré par personne avec au plus trois initiales. Le cœur du code tenait en quelques lignes :

```js
const initials = names.map((fullname) =>
  fullname.split(" ").map((name) => name.charAt(0)).slice(0, 3)
);

$item.style.background = "#" + Math.floor(Math.random() * 16777215).toString(16);
```

Et voilà le résultat de l'époque :

![Le résultat en 2023 : sept avatars ronds avec des initiales blanches sur des couleurs aléatoires](resultat-2023.png)

## Ce que je vois en le relisant en 2026

Ça marche. Mais avec un peu de recul, trois choses me sautent aux yeux.

**1. La couleur aléatoire n'est pas toujours une couleur.** `Math.random() * 16777215` peut donner un petit nombre. Converti en hexadécimal, il fait alors 5 caractères au lieu de 6, et `#1a2b3` n'est pas une couleur CSS valide : l'avatar n'a plus de fond. C'est rare, mais ça arrive environ une fois sur seize. Et à chaque rechargement, la même personne change de couleur.

**2. Le blanc sur jaune clair, on ne le lit pas.** Regarde le premier avatar et le rose pâle en bas : les initiales blanches disparaissent presque. Avec une couleur au hasard, le contraste est au hasard aussi.

**3. Trois initiales ne tiennent pas toujours sur une ligne.** « AW N » passe à la ligne parce que le W est large.

## La version que j'écrirais aujourd'hui

```js
function initials(fullname, max = 3) {
  return fullname
    .trim()
    .split(/\s+/)
    .slice(0, max)
    .map((word) => word.charAt(0).toUpperCase())
    .join("");
}

// Même nom = même couleur, et toujours assez sombre pour du texte blanc
function colorFrom(name) {
  let hash = 0;
  for (const char of name) hash = (hash * 31 + char.codePointAt(0)) | 0;
  return `hsl(${Math.abs(hash) % 360} 55% 30%)`;
}
```

- La couleur vient d'un **hash du nom** : elle est stable d'un affichage à l'autre, et on ne génère plus de valeur invalide.
- On ne fait varier que la **teinte**. Avec une luminosité fixée à 30 %, le blanc garde un contraste d'au moins 4,75:1 sur toutes les teintes, au-dessus du seuil AA des WCAG (4,5:1).
- Côté CSS, un `white-space: nowrap` et une taille de police adaptée au nombre d'initiales règlent le retour à la ligne.

## Ce que j'en retiens

Ces petits défis ne servaient pas à livrer un produit. Ils m'obligeaient à regarder de près des détails que les frameworks et l'IA cachent aujourd'hui : comment se construit une couleur, ce que fait vraiment `split`, ce qu'est un contraste lisible. Je continue à en faire, justement pour ça.

## Pour aller plus loin

- Le code source de 2023 : [github.com/sir-kain/avatar-from-text](https://github.com/sir-kain/avatar-from-text)
- Mon post de l'époque sur [X](https://x.com/_sir_kane/status/1614013048569712649)
- [Le contraste minimum selon les WCAG](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [`hsl()` sur MDN](https://developer.mozilla.org/fr/docs/Web/CSS/color_value/hsl)
