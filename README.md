# web-mask-layer

[![npm](https://img.shields.io/npm/v/web-mask-layer.svg)](https://www.npmjs.com/package/web-mask-layer)
[![License](https://img.shields.io/npm/l/web-mask-layer.svg)](https://github.com/xcy960815/web-mask-layer)
[![npm](https://img.shields.io/npm/dm/web-mask-layer.svg)](https://github.com/xcy960815/web-mask-layer)
[![CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/xcy960815/web-mask-layer/actions)
[![GitHub issues](https://img.shields.io/github/issues/xcy960815/web-mask-layer.svg)](https://github.com/xcy960815/web-mask-layer/issues)
[![GitHub stars](https://img.shields.io/github/stars/xcy960815/web-mask-layer.svg?style=social&label=Stars)](https://github.com/xcy960815/web-mask-layer)
[![GitHub forks](https://img.shields.io/github/forks/xcy960815/web-mask-layer.svg?style=social&label=Fork)](https://github.com/xcy960815/web-mask-layer)

- Documentation: [https://xcy960815.github.io/web-mask-layer/](https://xcy960815.github.io/web-mask-layer/)
- Online Demo: [https://xcy960815.github.io/web-mask-layer/guide/demo](https://xcy960815.github.io/web-mask-layer/guide/demo)
- 中文说明：[README.zh-CN.md](./README.zh-CN.md)

`web-mask-layer` puts a loading mask over the page, or over one element.

It is a plain JavaScript library with zero runtime dependencies. One singleton owns the mask. Calling `createLoading()` again while that mask is open updates the text in place.

## Features

- One shared instance for the whole page
- Target `document.body` or any element, by selector or node
- Text, background, text color, opacity, and an extra CSS class
- Enter and leave animations
- z-index sits above the rest of the page
- SSR-safe: calls return immediately when `window` or `document` is missing
- TypeScript definitions included

## Installation

```bash
npm install web-mask-layer -S
```

```bash
pnpm add web-mask-layer
```

## Quick Start

```ts
import { WebMaskLayer } from 'web-mask-layer'
import 'web-mask-layer/style.css'

const maskLayer = WebMaskLayer.getInstance()

maskLayer.createLoading({
  text: 'Loading data',
  target: '.my-container',
})

setTimeout(() => {
  maskLayer.closeLoading()
}, 2000)
```

The stylesheet is a separate file. Import `web-mask-layer/style.css`, or the mask has no layout and no animation.

`createLoading('Loading data')` sets the text. It is the same as `createLoading({ text: 'Loading data' })`.

## CDN / UMD Example

```html
<link
  rel="stylesheet"
  href="https://unpkg.com/web-mask-layer/dist/web-mask-layer.css"
/>
<script src="https://unpkg.com/web-mask-layer/dist/web-mask-layer.umd.min.js"></script>
<script>
  const maskLayer = WebMaskLayer.WebMaskLayer.getInstance()

  maskLayer.createLoading({
    text: 'Hello from UMD',
  })

  setTimeout(function () {
    maskLayer.closeLoading()
  }, 2000)
</script>
```

The UMD build assigns the package to `WebMaskLayer`. The class is a named export, so the constructor is `WebMaskLayer.WebMaskLayer`.

## API

### `WebMaskLayer.getInstance()`

Returns the singleton mask manager.

### `createLoading(options)`

Opens the mask, or updates its text when one is already open.

```ts
import type { MaskLayerOption } from 'web-mask-layer'
```

| Option        | Type                    | Default         | Description                    |
| ------------- | ----------------------- | --------------- | ------------------------------ |
| `text`        | `string`                | `"数据加载中"`  | Text on the mask               |
| `target`      | `string \| HTMLElement` | `document.body` | Element that receives the mask |
| `background`  | `string`                | `"#000"`        | Mask background                |
| `color`       | `string`                | `"#fff"`        | Text color                     |
| `opacity`     | `string`                | `"0.5"`         | Mask opacity, from 0 to 1      |
| `customClass` | `string`                | `""`            | Extra class on the mask root   |

A string argument is shorthand for `text`.

### `closeLoading()`

Plays the leave animation and removes the mask after 100ms. Calling it when no mask is open does nothing.

## Notes

- The mask is `position: absolute` and covers its target. While it is open, the target's inline `position` becomes `relative`. That inline value is restored on close.
- `z-index` is one higher than any other element on the page.
- Background, color, and opacity are applied when the mask is created. A later `createLoading()` while it is open changes the text.
- Calling `createLoading()` during the leave animation creates a new mask.
- A selector that matches nothing keeps the previous target. The first target is `document.body`.
- On the server, `createLoading()` and `closeLoading()` return without touching the DOM.

## Build Artifacts

The published package currently includes:

- `dist/web-mask-layer.es.js`: ESM build for modern bundlers
- `dist/web-mask-layer.umd.js`: UMD build for script-tag or legacy integration
- `dist/web-mask-layer.umd.min.js`: minified UMD build
- `dist/web-mask-layer.css`: stylesheet
- `types/web-mask-layer.d.ts`: TypeScript declarations

Source maps and CommonJS output are intentionally not published.

## Development

```bash
pnpm install
pnpm run dev
pnpm run check
pnpm run build
```

## Project Structure

- `src/components/web-mask-layer.ts`: core mask layer logic
- `src/components/web-mask-layer.css`: component styles
- `src/index.ts`: library entry
- `src/App.vue`: local demo playground
- `rollup.config.js`: Rollup build for library bundles and bundled declarations
- `vite.config.mts`: Vite config for the demo app

## License

MIT
