---
title: "My Sass mixins for media queries, and what CSS can do on its own today"
description: In 2021, I started every project with Sass mixins to handle breakpoints. In 2026, native CSS does almost all of the work.
date: 2026-12-05
tags: CSS, Web Standard & Performance
---

*Version française : [lire en français](/blog/media-queries-sass-css-natif/)*

I admit it: I'm a fan of web standards. But in 2021, writing clean media queries still needed a preprocessor. So I had my own small toolbox, [sass-helpers](https://github.com/sir-kain/sass-helpers), that I started every project with.

In January 2022, George Moller shared the most commonly used responsive breakpoints on X. I replied by showing how I combined them with Sass variables and mixins: [my post](https://x.com/_sir_kane/status/1481006434292842503).

## The Sass version

The idea: variables for the breakpoints, one mixin per screen size, and media queries written right inside the selector they affect. Here is the demo file from the repository:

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

You can see straight away what changes with the screen size, without hunting for an `@media` block at the other end of the file. That was the whole point.

## The same thing in native CSS, in 2026

Since 2023, two standards are available in all major browsers:

- **CSS nesting**: you can write an `@media` inside a selector, no Sass needed.
- **Range syntax** for media queries: `(width >= 768px)` instead of `(min-width: 768px)`, easier to read.

The same example, with no build tool at all (breakpoints are examples):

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

## What is still missing

The only real advantage Sass still has here is **naming** breakpoints. The standard meant for that is `@custom-media`:

```css
@custom-media --tablet (width >= 768px);

body {
  @media (--tablet) { /* ... */ }
}
```

But as of December 2026, no browser supports it yet ([status](https://web-platform-dx.github.io/web-features-explorer/features/custom-media-queries/)). Until then, I keep the values inline, or let a tool like PostCSS do the conversion.

Another option: for a component, the right question is often no longer "how wide is the screen?" but "how much room do I have in my container?". **Container queries** (`@container`), also available everywhere since 2023, answer that.

## What I take away

My mixins weren't a mistake: they filled a gap in CSS. The web eventually standardised what tools were doing for it. That's why I like following standards: one day the browser does the job on its own, and you remove a dependency.

## Going further

- The repository: [github.com/sir-kain/sass-helpers](https://github.com/sir-kain/sass-helpers)
- [CSS nesting on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting)
- [Media query range syntax on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries#syntax_improvements_in_level_4)
- [Container queries on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
- [`@custom-media` status](https://web-platform-dx.github.io/web-features-explorer/features/custom-media-queries/)
