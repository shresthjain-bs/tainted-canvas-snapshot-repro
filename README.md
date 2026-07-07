# Tainted Canvas — Snapshot Serialization Repro

A self-contained static page that deterministically breaks any DOM-snapshot serializer which calls `canvas.toDataURL()` without guarding for tainted canvases.

## How it works

Each `<canvas>` draws a cross-origin image **without** setting the `crossorigin` attribute. Per the HTML canvas security model, drawing a cross-origin resource that was fetched without CORS sets the canvas's origin-clean flag to false — i.e. it **taints** the canvas — regardless of whether the image host sends `Access-Control-Allow-Origin`. Once tainted, `canvas.toDataURL()` (and `getImageData`) throw:

```
SecurityError: Failed to execute 'toDataURL' on 'HTMLCanvasElement': Tainted canvases may not be exported.
```

The canvases are:

- **above the fold** — a capture hits one without any scrolling;
- **painted on load and continuously repainted** — tainted within milliseconds and permanently thereafter;
- **backed by a fallback chain of cross-origin sources** — if one host is unreachable, the next taints instead.

So the failure does not depend on scroll position, viewport size, or capture timing.

## Why it matters for snapshot capture

A DOM-snapshot serializer inlines canvas pixels by calling `toDataURL()`. If it doesn't catch the `SecurityError` and fall back to an empty image, the exception aborts the whole snapshot. A common secondary failure: the error handler tries to enrich the caught error via `error.message = …`, but `DOMException.message` is getter-only, so that assignment throws `TypeError: Cannot set property message … which has only a getter` — masking the real cause and aborting serialization.

The safe behaviour is to catch the `SecurityError` per-canvas and substitute an empty `<img>` (an "ignore canvas serialization errors" path).

## Verifying

Open the page and observe each canvas report `TAINTED ✓`. Any tool that snapshots the DOM via `toDataURL()` without the guard will fail on this page.
