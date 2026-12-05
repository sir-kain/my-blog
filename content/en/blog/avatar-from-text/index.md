---
title: "Before AI, I gave myself small challenges: an avatar generator"
description: In 2023, I wrote a vanilla JavaScript avatar generator from user names. Three years later, I reread it and found three instructive bugs.
date: 2026-12-05
tags: JavaScript, Accessibility
---

*Version française : [lire en français](/blog/avatar-from-text/)*

One evening in January 2023, I had no particular topic and I missed vanilla JavaScript. So I gave myself a small challenge: generate avatars from user names, like the round initials you see everywhere when there is no photo. No framework, no library, and no AI yet to write the code for me.

I [shared it on X](https://x.com/_sir_kane/status/1614013048569712649) with a line I still believe: no matter the size of the project, there is always something to learn in JavaScript.

## The challenge

A list of names as input, deliberately tricky:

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

As output, one coloured circle per person with at most three initials. The core of the code was a few lines:

```js
const initials = names.map((fullname) =>
  fullname.split(" ").map((name) => name.charAt(0)).slice(0, 3)
);

$item.style.background = "#" + Math.floor(Math.random() * 16777215).toString(16);
```

And here is the result at the time:

![The 2023 result: seven round avatars with white initials on random colours](/blog/avatar-from-text/resultat-2023.png)

## What I see rereading it in 2026

It works. But with some distance, three things stand out.

**1. The random colour is not always a colour.** `Math.random() * 16777215` can return a small number. In hexadecimal it then has 5 characters instead of 6, and `#1a2b3` is not a valid CSS colour: the avatar loses its background. It's rare, but it happens about once in sixteen. And on every reload, the same person gets a different colour.

**2. White on light yellow is unreadable.** Look at the first avatar and the pale pink one at the bottom: the white initials almost disappear. With a random colour, the contrast is random too.

**3. Three initials don't always fit on one line.** "AW N" wraps because the W is wide.

## The version I would write today

```js
function initials(fullname, max = 3) {
  return fullname
    .trim()
    .split(/\s+/)
    .slice(0, max)
    .map((word) => word.charAt(0).toUpperCase())
    .join("");
}

// Same name = same colour, and always dark enough for white text
function colorFrom(name) {
  let hash = 0;
  for (const char of name) hash = (hash * 31 + char.codePointAt(0)) | 0;
  return `hsl(${Math.abs(hash) % 360} 55% 30%)`;
}
```

- The colour comes from a **hash of the name**: it stays the same across renders, and it can no longer be invalid.
- Only the **hue** varies. With lightness fixed at 30%, white keeps a contrast of at least 4.75:1 on every hue, above the WCAG AA threshold (4.5:1).
- In CSS, `white-space: nowrap` and a font size that adapts to the number of initials fix the wrapping.

## What I take away

These small challenges were never about shipping a product. They forced me to look closely at details that frameworks and AI hide today: how a colour is built, what `split` really does, what readable contrast means. I still do them, for exactly that reason.

## Going further

- The 2023 source code: [github.com/sir-kain/avatar-from-text](https://github.com/sir-kain/avatar-from-text)
- My post at the time on [X](https://x.com/_sir_kane/status/1614013048569712649)
- [WCAG contrast minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [`hsl()` on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hsl)
