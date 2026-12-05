---
title: "Talk: JavaScript tooling - Bundlers"
description: A recap of my talk at DevFest Dakar where I covered the 4 pillars of JS tooling — minification, bundling, tree shaking and code splitting.
date: 2025-01-13
tags: Web Standard & Performance, Talk
---


<iframe loading="lazy" src="https://docs.google.com/presentation/d/1pxSYyPwBO1oXnx7nU0klt_atwqYBsA3SgAU1M7DkJ2g/embed?start=false&loop=false" width="100%" height="420" style="border:none;border-radius:8px;" allowfullscreen></iframe>

| | |
|:---|:---|
| **Date** | 11 January 2025 |
| **Where** | Hôtel Sea Plaza, Dakar — <img src="/img/devfest.png" alt="DevFest" width="32" eleventy:ignore> [DevFest Dakar](https://gdg.community.dev/gdg-dakar/) |

*Version française : [Talk : L'outillage JavaScript - Les bundler](/blog/devfest-dakar/)*

---

<img src="/blog/devfest-dakar/affiche-speaker.jpg" alt="GDG Dakar poster for my talk on JavaScript tooling, DevFest Dakar 2024" style="max-width:420px;width:100%;display:block;margin:0 auto;">

![Presenting JavaScript tooling at DevFest Dakar 2025](/blog/devfest-dakar/devfest-dakar.jpeg)

When we talk about JavaScript tooling, we often name Webpack, Vite, Rollup... without really knowing what they do under the hood. At DevFest Dakar, I chose to break down the four core mechanisms behind these tools.

## Minification

**Goal: reduce the size of the files the browser has to load.**

The browser does not need readable code. It only needs working code. Minification uses that by applying several successive transformations:

1. Removing comments, spaces and unnecessary line breaks
2. Renaming variables to short names (`firstNumber` → `f`)
3. Rewriting with more compact operators (ternaries, etc.)

A concrete result on a `math.js` file: **228 characters → 98 characters**, with the same behaviour.

```js
// Before (math.js) — 228 chars
export function add(firstNumber, secondNumber) {
  return firstNumber + secondNumber;
}
// Recursivity
export function factorial(number) {
  if (number === 0) {
    return 1;
  }
  return number * factorial(number - 1);
}

// After (math.min.js) — 98 chars
export function add(f,s){return f+s}export function factorial(n){return n===0?1:n*factorial(n-1)}
```

The main tools, from slowest to fastest: **Terser** (JS, 2018), **SWC** (Rust, 2019), **esbuild** (Go, 2020).

> "Don't minify what you don't need. Minification without tree-shaking is like compressing a trash can without taking out the garbage." — *Philip Walton*

## Bundling

**Goal: concatenate several files into one.**

A modern JS project is split into modules. Without a bundler, the browser has to make one HTTP request per file. Bundling gathers everything into a single `bundle.js`.

```js
// math.js
export const add = (a, b) => a + b

// index.js
import { add } from './math'
console.log(add(2, 3))

// → bundle.js
const add = (a, b) => a + b
console.log(add(2, 3))
```

The `import`/`export` statements disappear and the code is inlined. One network request instead of two.

## Tree shaking

**Goal: remove unused code.**

Tree shaking is what makes sure that if you import `add` from a file that also exports `subtract`, only `add` ends up in the final bundle. But it only works with **ES modules** (named exports), not with CommonJS.

```js
// ❌ Not tree-shakable — exports a whole object
// math.js
const math = { add: (a, b) => a + b, subtract: (a, b) => a - b }
export default math
// index.js — imports the whole object even if only add is used
import math from './math'

// ✅ Tree-shakable — named exports
// math.js
export const add = (a, b) => a + b
export const subtract = (a, b) => a - b
// index.js — only add is included in the bundle
import { add } from './math'
```

An example that speaks for itself: **moment.js** (~250 KB) vs **day.js** (~7 KB) for the same use. A large part of the difference comes from moment.js not being tree-shakable.

## Code splitting

**Goal: load files on demand, not all at once.**

Bundling creates one file. But if that file weighs 2 MB, the user downloads all of it on first load, even the parts they will never see. Code splitting flips the logic: you split into several chunks, loaded only when needed.

The native primitive is the **dynamic import**:

```js
document.querySelector('button').addEventListener("click", async () => {
  const { hello } = await import("./utils/hello.js");
  console.log(hello("Sir Kane"));
});
```

`hello.js` is only downloaded on click. Before that, zero requests.

Frameworks add their own abstractions on top: `defineAsyncComponent` in Vue, `client:` directives in Astro (`client:load`, `client:idle`, `client:visible`...).

![Group photo at DevFest Dakar, Seanema, Sea Plaza](/blog/devfest-dakar/photo-de-groupe.jpg)

## Going further

- The slides: [open full screen](https://docs.google.com/presentation/d/1pxSYyPwBO1oXnx7nU0klt_atwqYBsA3SgAU1M7DkJ2g/present)
- Demo source code: [github.com/sir-kain/js-tools](https://github.com/sir-kain/js-tools)
- [Code splitting with Astro client directives](https://docs.astro.build/en/reference/directives-reference/#client-directives)
- [Hubert Sablonnière's talk on compression (French)](https://www.youtube.com/watch?v=zxiJXQpRa4E)
- [Bundlephobia: check the size of an npm package](https://bundlephobia.com/)
- [LCP on web.dev](https://web.dev/articles/lcp)
