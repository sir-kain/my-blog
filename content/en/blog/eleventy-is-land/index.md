---
title: "When my is-land demo made it into the Eleventy Changelog"
description: In 2022, I turned an old interactive app into an Eleventy site using the is-land web component and my existing Lit components. Zach Leatherman showed it in Eleventy Changelog №17.
date: 2026-12-05
tags: Web Standard & Performance, Eleventy, Web Components
---

*Version française : [lire en français](/blog/eleventy-is-land/)*

In August 2022, Eleventy had just released [`is-land`](https://github.com/11ty/is-land), a small web component to handle client-side components. I wanted to try it on a real case rather than a "Hello world". So I took an old dynamic, interactive app and turned it into an Eleventy site.

Two days later, Zach Leatherman, the creator of Eleventy, showed my demo live in [Eleventy Changelog №17](https://www.youtube.com/watch?v=hJAtWQ9nmKU). I filmed it with my phone:

<video preload="metadata" src="/blog/eleventy-is-land/eleventy-changelog-17.mp4" width="100%" style="border-radius:8px;max-width:360px;display:block;margin:0 auto;" controls muted playsinline></video>

## The starting app

It was a small configurator: on the left, a list of hosting offers pulled from Clever Cloud's public API; in the middle, the sizes available for the selected offer; on the right, a cart; and at the top, a running total. The interactive parts were already web components written with [Lit](https://lit.dev/): `cc-variant`, `cc-flavor`, `cc-cart` and `cc-counter`.

Before, everything happened in the browser: the page arrived empty, a `fetch` loaded the offers, then JavaScript built the list.

## What I changed with Eleventy and is-land

**Data at build time.** With [`@11ty/eleventy-fetch`](https://www.11ty.dev/docs/plugins/fetch/), a `_data/variants.js` file calls the API once and caches the response for a day. The list of offers is generated as HTML, so it is there on first paint.

**Each component becomes an "island".** In the template, each Lit component is wrapped in an `<is-land>` that loads its own script:

```html
{% raw %}{% for item in variants %}
  <is-land import="./js/components/variant.js">
    <cc-variant variant="{{ item.variant | dump }}" flavors="{{ item.flavors | dump }}"></cc-variant>
  </is-land>
{% endfor %}{% endraw %}
```

The rest of the page stays static HTML. Only the islands load JavaScript, and only when needed.

**Islands talk through events.** When you pick an offer, `cc-variant` dispatches a `CustomEvent`. A small script then creates new islands on the fly for the sizes, then for the cart, and the counter updates on every add or remove. No store, no framework: just browser events.

## What I took away

- **Integrating existing web components was easy.** I didn't rewrite my Lit components: I just placed them inside islands.
- **The developer experience was pleasant.** Eleventy for HTML and data, `is-land` for hydration, and that's it.
- **Islands are a question of "when".** It's the same idea as in my [lazy loading](/en/blog/lazy-loading/) talk: only load JavaScript at the moment it's useful.

Today the live demo no longer loads the offers, but the code is still on GitHub.

## Going further

- Source code: [github.com/sir-kain/11ty-client-components](https://github.com/sir-kain/11ty-client-components)
- The demo (2022): [11ty-cc-tp.netlify.app](https://11ty-cc-tp.netlify.app/)
- `is-land`: [github.com/11ty/is-land](https://github.com/11ty/is-land)
- The episode: [Eleventy Changelog №17 on YouTube](https://www.youtube.com/watch?v=hJAtWQ9nmKU)
- My post at the time on [X](https://x.com/_sir_kane/status/1562115808171622400)
