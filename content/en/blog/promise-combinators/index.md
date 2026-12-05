---
title: "Promise combinators in JavaScript"
description: An overview of Promise.all, Promise.any, Promise.race and Promise.allSettled — when to use them and what they really return.
date: 2024-08-18
tags: Web Standard & Performance
---


<video class="lazy-video" preload="none" data-src="/blog/promise-combinators/promise-strategies.mp4" width="100%" style="border-radius:8px;aspect-ratio:1280 / 720;" loop muted playsinline></video>

*Version française : [Les combinateurs de promesses en JavaScript](/blog/promise-combinators/)*

As soon as you have several asynchronous tasks to run in parallel, the question comes up: how do you orchestrate them? That is where **promise combinators** come in. JavaScript ships four of them natively, and each one has a very specific behaviour.

To illustrate this, I built a small [showcase](https://promise-combinator.netlify.app/) with 3 promises that resolve or reject randomly within 3 seconds. You can watch live what each combinator returns depending on the results.

## Promise.all

**Rejects as soon as one promise rejects. Otherwise, returns an array of all results.**

This is the "all or nothing" combinator. If the 3 promises succeed, you get their 3 results in order. If a single one fails, you go straight to the `catch`, whatever the others did.

```js
const results = await Promise.all([p1, p2, p3]);
// → [result1, result2, result3]
// or rejects if one fails
```

Use it when every task is essential, for example loading a user's data and their permissions at the same time. If one fails, there is nothing to display.

## Promise.any

**Resolves as soon as one promise succeeds. Rejects only if all of them reject.**

The opposite of `all`, in a way. The first promise that succeeds wins, the others are ignored. If all fail, you get an `AggregateError` that groups every error.

```js
const result = await Promise.any([p1, p2, p3]);
// → the result of the first fulfilled promise
// or AggregateError if all fail
```

Useful for fallback strategies, for example trying several data sources and taking the first one that answers.

## Promise.race

**Settles with the first promise that settles, whether it succeeds or fails.**

Where `any` waits for a success, `race` reacts to any outcome, success or failure. The first one to finish wins.

```js
const result = await Promise.race([p1, p2, p3]);
// → result or error of the first settled promise
```

The classic use case: a timeout. You race the real request against a promise that rejects after N seconds. If the request is too slow, the timeout wins.

```js
const timeout = new Promise((_, reject) =>
  setTimeout(() => reject(new Error("Timeout")), 5000)
);
const result = await Promise.race([fetchData(), timeout]);
```

## Promise.allSettled

**Always resolves. Returns an array with the status of each promise, success or failure.**

Unlike the others, `allSettled` never gives up. It waits for every promise to finish and gives you a full report: what succeeded, what failed, and why.

```js
const results = await Promise.allSettled([p1, p2, p3]);
// → [
//   { status: "fulfilled", value: ... },
//   { status: "rejected", reason: ... },
//   { status: "fulfilled", value: ... },
// ]
```

It is the "safest" combinator. Useful when tasks are independent and you want to handle each result even if some fail: sending several notifications, or triggering parallel actions without one blocking the others.

## Summary

| Combinator | Resolves if... | Rejects if... |
|:---|:---|:---|
| `Promise.all` | all succeed | at least one fails |
| `Promise.any` | at least one succeeds | all fail |
| `Promise.race` | the first to settle succeeds | the first to settle fails |
| `Promise.allSettled` | always | never |

The source code and the interactive showcase are on [github.com/sir-kain/promise-combinator](https://github.com/sir-kain/promise-combinator). The demo lets you replay scenarios and see the results in real conditions.

## And in plain words?

When I shared the demo on [LinkedIn](https://www.linkedin.com/posts/ndiaye-ahmadou-waly-a61056ba_javascript-ugcPost-7230581543780466688-52F1/) and [X](https://x.com/_sir_kane/status/1824800762536382596), it got a little over 2,200 views on X and about thirty reactions on LinkedIn. But my favourite comment came from someone who is not a developer: "What does that mean, in plain words?"

Fair question. Imagine you order food from three restaurants at the same time:

- **`Promise.all`**: you wait for all three dishes before sitting down. If a single restaurant cancels, dinner is ruined.
- **`Promise.any`**: you eat the first dish that arrives. You only go hungry if all three cancel.
- **`Promise.race`**: you react to the very first message you get, whether it is "the driver is on the way" or "order cancelled".
- **`Promise.allSettled`**: you wait for an answer from all three, then take stock: what arrived, what was cancelled, and why.

That is exactly what an app does when it runs several tasks at once: loading data, sending notifications, calling several servers.

## Going further

- [MDN — Promise combinators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [Interactive demo](https://promise-combinator.netlify.app/)
- [Source code](https://github.com/sir-kain/promise-combinator)
- Discussion on [LinkedIn](https://www.linkedin.com/posts/ndiaye-ahmadou-waly-a61056ba_javascript-activity-7230581701834346496-ZfB2?utm_source=share&utm_medium=member_desktop&rcm=ACoAABlHo2kBLy8KE-CT5FHx-VPzPxL6RDQ_SQI) and [Twitter/X](https://x.com/_sir_kane/status/1824800762536382596)
