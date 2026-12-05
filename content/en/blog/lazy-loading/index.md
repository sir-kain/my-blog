---
title: "Talk: Lazy-Loading (improving performance)"
description: A recap of my talk at TheCodingMachine on lazy loading strategies that stick to native web standards.
date: 2025-12-05
tags: Web Standard & Performance, Talk
---


<iframe loading="lazy" src="https://docs.google.com/presentation/d/1UhLKGDT5KhIEVRGLFDIIyUtN8A1uzNbd/embed?start=false&loop=false" width="100%" height="420" style="border:none;border-radius:8px;" allowfullscreen></iframe>

| | |
|:---|:---|
| **Date** | 5 December 2025 |
| **Where** | <img src="/img/tcm.svg" alt="TheCodingMachine" width="32" height="32" style="width:64px" eleventy:ignore> [TheCodingMachine](https://www.thecodingmachine.com/) · online |
| **Demo** | [sir-kain.github.io/lazy-loading](https://sir-kain.github.io/lazy-loading/) |

*Version française : [Talk : Le Lazy-Loading (amélioration des perfs)](/blog/lazy-loading/)*

---

Lazy loading is a technique to load content on a web page efficiently. It answers one single question: **when should something load?** Not what, not how. Just when.

The idea: only load an element when it is about to become visible. Not the "install this library and it works" version, but the "here is what the browser can already do on its own" version.

---

## Why should you care?

A web page loads everything it finds in the HTML, even what sits three scrolls away and what the user may never see. That means wasted network, longer load times, and Lighthouse metrics that suffer (FCP, LCP, Speed Index...).

## Images: the easiest case

### `loading="lazy"` is all you need

The good news is that for images, the browser has done the work for years. One attribute is enough:

```html
<img src="my-image.jpg" alt="never forget this one" loading="lazy">
```

No JavaScript. No library. Just a native HTML attribute, supported everywhere. The image is only downloaded when it gets close to the viewport.

### The `<picture>` element: displaying vs displaying well

The other thing I showed is the difference between "displaying an image" and "displaying an image well". A basic `<img>` sends the same JPEG to everyone: mobile, desktop, slow connection, Retina screen. That is rarely optimal.

This isn't a new topic for me: I was already [posting about it on X in October 2021](https://x.com/_sir_kane/status/1448982869880320007), with the same wording.

The `<picture>` element lets the browser pick the best format and size for the context:

```html
<picture>
  <source
    type="image/avif"
    srcset="/image-400.avif 400w, /image-800.avif 800w, /image-1200.avif 1200w"
    sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 800px"
  />
  <source
    type="image/webp"
    srcset="/image-400.webp 400w, /image-800.webp 800w, /image-1200.webp 1200w"
    sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 800px"
  />
  <img
    src="/image-800.jpeg"
    srcset="/image-400.jpeg 400w, /image-800.jpeg 800w"
    sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 800px"
    alt="Image description"
    width="1600"
    height="900"
    loading="lazy"
    decoding="async"
  />
</picture>
```

The browser goes down the list: if AVIF is supported, it takes AVIF. Otherwise WebP. Otherwise JPEG. It also picks the right size based on the display width. And `loading="lazy"` + `decoding="async"` on the inner `<img>` still apply in this context.

## Heavy content: IntersectionObserver

For everything that is not an image (iframes, heavy components, videos, whole sections), there is no magic attribute. But there is a native API: **IntersectionObserver**.

Its job: detect when an element enters the viewport, without polling and without an expensive `scroll` listener.

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // load here
    }
  });
}, {
  threshold: 0.5,
  rootMargin: '0px'
});

document.querySelectorAll('.my-class').forEach(el => {
  observer.observe(el);
});
```

`threshold: 0.5` means the callback fires when 50% of the element is visible. `rootMargin` lets you start loading before the element is visible (for example `'200px'` to load 200px before it reaches the viewport).

This API is behind most modern lazy loading implementations, including in frameworks like Vue, React or Angular.

## The demo

To illustrate all this, I built a small demo page: [sir-kain.github.io/lazy-loading](https://sir-kain.github.io/lazy-loading/)

Two things to watch:

- **Responsive images**: the mobile image only loads on mobile, the desktop image only on desktop, thanks to `<picture>` and its `<source>` elements with media queries.
- **IntersectionObserver in action**: each section logs a message in the console (`Partie 1 affichée`, `Partie 2 affichée`...) only when it becomes visible. Open DevTools and scroll: you will see the logs appear at the right moment.

## Going further

- The slides: [open full screen](https://docs.google.com/presentation/d/1UhLKGDT5KhIEVRGLFDIIyUtN8A1uzNbd/present)
- The demo: [sir-kain.github.io/lazy-loading](https://sir-kain.github.io/lazy-loading/)
- Source code: [github.com/sir-kain/lazy-loading](https://github.com/sir-kain/lazy-loading)
- [`loading` on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img#loading)
- [`<picture>` on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture)
- [Intersection Observer API on MDN](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
- [Lighthouse metrics (FCP, LCP, CLS...)](https://developer.chrome.com/docs/lighthouse/performance/first-contentful-paint)
