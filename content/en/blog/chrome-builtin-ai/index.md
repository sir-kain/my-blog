---
title: "Talk: Chrome built-in AI APIs"
description: A recap of my talk at Hacktoberfest 2025 organised by Galsen Dev, where I talked about the AI APIs built natively into Chrome.
date: 2025-10-25
tags: Web Standard & Performance, AI, Talk
---


<iframe loading="lazy" src="https://docs.google.com/presentation/d/1AOr12gD7B9Y_7yTUVKyG6FTmrHMPdacD/embed?start=false&loop=false" width="100%" height="420" style="border:none;border-radius:8px;" allowfullscreen></iframe>

| | |
|:---|:---|
| **Date** | 25 October 2025 |
| **Where** | FST, UCAD, Dakar — [Hacktoberfest Galsen Dev](https://galsen.dev/) |

Demo: [chrome-ia.netlify.app](https://chrome-ia.netlify.app/)

*Version française : [Talk : Chrome built-in AI APIs](/blog/chrome-builtin-ai/)*

---

![Giving my talk on Chrome built-in AI APIs at Hacktoberfest Galsen Dev](/blog/chrome-builtin-ai/talk.jpg)

On 25 October 2025, [Galsen Dev](https://galsen.dev/) held its Hacktoberfest at the FST of UCAD. I had a slot to present something I had been following for a while in my tech watch: the **AI APIs built directly into Chrome**.

The topic resonated well with the room, so here is a summary.

![The room at the FST, UCAD](/blog/chrome-builtin-ai/salle.jpg)

> **Before you start**: Translator, Language Detector and Summarizer are stable since Chrome 138, and the Prompt API is available to web pages since Chrome 148 ([status](https://developer.chrome.com/docs/ai/built-in-apis)). Check the [hardware requirements](https://developer.chrome.com/docs/ai/get-started) first: desktop only, 22 GB of free storage, and a GPU with more than 4 GB of VRAM or 16 GB of RAM.

## The core idea

Today, adding AI to a web app always goes through a server: you send the request, the model runs somewhere in the cloud, the answer comes back. It works, but it means latency, costs, an internet connection — and the user's data leaves their device.

What Google is experimenting with is running **Gemini Nano** directly in Chrome. Not in the cloud. In the browser, on the user's machine. With three immediate benefits: **private, offline, fast**.

The exact size of the model can change with Chrome updates — currently around **4 GB**. To see the version installed on your machine, go to **`chrome://on-device-internals`**.

## What I showed

<img src="/blog/chrome-builtin-ai/demo-implementation.jpg" alt="Walking through the “Way to implement” slide: server side vs client side" style="max-width:420px;width:100%;display:block;margin:0 auto;">

The part that intrigued the room the most was how simple the code is. Calling an LLM from the browser looks like this:

```javascript
const session = await LanguageModel.create({
  expectedInputs: [{ type: "text", languages: ["en"] }],
  expectedOutputs: [{ type: "text", languages: ["en"] }]
});

const response = await session.prompt("Explain quantum computing like I'm five.");
```

No API key. No HTTP request. The model answers directly.

There is also a **Translator API**, a **Summarizer API**, a **Language Detector**... All features exposed natively, with no external dependency.

What convinced me this is a serious direction: **Bluesky already uses it** to translate posts. Thomas Steiner (@tomayac) talked about it [here](https://bsky.app/profile/tomayac.com/post/3lzlaf5kpq22x).

## What to remember

Translator, Summarizer and Language Detector are now stable, and the Prompt API is open to web pages. But the hardware requirements are high: on many machines, and on every phone, the model will not be available. So no production use without a fallback. Still, it is a direction worth following closely, especially for those building apps where privacy and offline mode matter.

On standardisation: Google has already proposed these APIs to the web community and submitted them to the **[W3C](https://www.w3.org/standards/about/)** and the **[Web Incubator Community Group (WICG)](https://wicg.io/)** for discussion. The long-term goal is for them to work in every browser, not just Chrome.

![Group photo at Hacktoberfest Galsen Dev 2025](/blog/chrome-builtin-ai/photo-de-groupe.jpg)

## What came next

The topic kept people curious: on 17 May 2026, I gave it again, online this time, for **Build with AI 2026** by [GDG Dakar](https://gdg.community.dev/gdg-dakar/).

<img src="/blog/chrome-builtin-ai/affiche-build-with-ai-2026.jpg" alt="GDG Dakar poster for my talk "Chrome Built-in AI APIs", Build with AI 2026, online, 17 May 2026" style="max-width:360px;width:100%;display:block;margin:0 auto;">

## Going further

- The talks programme announced by Galsen Dev: [the LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7386857759075565568/) and [the Hacktoberfest 2025 website](https://hfest25.galsen.dev)
- The slides: [open full screen](https://docs.google.com/presentation/d/1AOr12gD7B9Y_7yTUVKyG6FTmrHMPdacD/present)
- My interactive demo: [chrome-ia.netlify.app](https://chrome-ia.netlify.app/) *(Chrome required)*
- Source code: [github.com/sir-kain/chrome-ia](https://github.com/sir-kain/chrome-ia)
- API status: [developer.chrome.com/docs/ai/built-in-apis](https://developer.chrome.com/docs/ai/built-in-apis)
- More official demos to explore: [chrome.dev/web-ai-demos](https://chrome.dev/web-ai-demos/)
