# web-mask-layer

[English README](./README.md)

- 文档地址：[https://xcy960815.github.io/web-mask-layer/](https://xcy960815.github.io/web-mask-layer/)
- 在线 Demo：[https://xcy960815.github.io/web-mask-layer/guide/demo](https://xcy960815.github.io/web-mask-layer/guide/demo)

`web-mask-layer` 在整个页面或某一个元素上显示加载遮罩。

它是一个普通 JavaScript 库，没有运行时依赖。整个页面共用一个实例。遮罩还开着时再次调用 `createLoading()`，会直接改文字。

## 功能特性

- 全页共用一个实例
- 可以遮住 `document.body`，也可以遮住指定元素
- 可配置文字、背景、文字颜色、透明度和额外的 CSS 类
- 带进入和离开动画
- z-index 高于页面上的其他元素
- SSR 安全：没有 `window` 或 `document` 时直接返回
- 内置 TypeScript 类型声明

## 安装

```bash
npm install web-mask-layer -S
```

```bash
pnpm add web-mask-layer
```

## 快速开始

```ts
import { WebMaskLayer } from 'web-mask-layer'
import 'web-mask-layer/style.css'

const maskLayer = WebMaskLayer.getInstance()

maskLayer.createLoading({
  text: '数据加载中',
  target: '.my-container',
})

setTimeout(() => {
  maskLayer.closeLoading()
}, 2000)
```

样式是单独的文件。要引入 `web-mask-layer/style.css`，否则遮罩没有布局，也没有动画。

`createLoading('数据加载中')` 用来设置文字，等价于 `createLoading({ text: '数据加载中' })`。

## CDN / UMD 用法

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

UMD 会把包挂到全局 `WebMaskLayer`。类是具名导出，所以构造函数是 `WebMaskLayer.WebMaskLayer`。

## API

### `WebMaskLayer.getInstance()`

返回这个单例。

### `createLoading(options)`

打开遮罩。已经打开时，这次调用会更新文字。

```ts
import type { MaskLayerOption } from 'web-mask-layer'
```

| 参数          | 类型                    | 默认值          | 说明                   |
| ------------- | ----------------------- | --------------- | ---------------------- |
| `text`        | `string`                | `"数据加载中"`  | 遮罩上的文字           |
| `target`      | `string \| HTMLElement` | `document.body` | 接收遮罩的元素         |
| `background`  | `string`                | `"#000"`        | 遮罩背景               |
| `color`       | `string`                | `"#fff"`        | 文字颜色               |
| `opacity`     | `string`                | `"0.5"`         | 透明度，0 到 1         |
| `customClass` | `string`                | `""`            | 加在遮罩根节点上的类名 |

传入字符串时，这个字符串就是 `text`。

### `closeLoading()`

播放离开动画，100 毫秒后移除遮罩。没有打开的遮罩时，这次调用什么也不做。

## 使用说明

- 遮罩是 `position: absolute`，铺满目标元素。打开期间，目标元素的内联 `position` 会被写成 `relative`，关闭时再恢复。
- `z-index` 比页面上其他元素高 1。
- 背景、文字颜色和透明度在创建遮罩时写入。遮罩还开着时，再次调用只会改文字。
- 离开动画还在播放时调用 `createLoading()`，会新建一个遮罩。
- 选择器没有匹配到元素时，沿用上一次的目标。第一次的默认目标是 `document.body`。
- 在服务端，`createLoading()` 和 `closeLoading()` 会直接返回，不操作 DOM。

## 构建产物说明

当前发布包里包含这些产物：

- `dist/web-mask-layer.es.js`：给现代 bundler 用的 ESM 版本
- `dist/web-mask-layer.umd.js`：给 script 标签或传统接入方式用的 UMD 版本
- `dist/web-mask-layer.umd.min.js`：压缩后的 UMD 版本
- `dist/web-mask-layer.css`：样式文件
- `types/web-mask-layer.d.ts`：TypeScript 类型声明

源码映射文件和 CommonJS 构建产物都不会进入最终发布包。

## 本地开发

```bash
pnpm install
pnpm run dev
pnpm run check
pnpm run build
```

## 项目结构

- `src/components/web-mask-layer.ts`：核心遮罩层逻辑
- `src/components/web-mask-layer.css`：遮罩层样式
- `src/index.ts`：库入口
- `src/App.vue`：本地调试用 demo 页面
- `rollup.config.js`：库构建和类型打包配置
- `vite.config.mts`：demo 开发配置

## License

MIT
