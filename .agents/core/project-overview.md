# 项目概览与文档归属

## 项目定位

`web-mask-layer` 是一个轻量级、零运行时依赖的浏览器端加载遮罩库，以单例模式在 `document.body` 或指定目标元素上挂载遮罩层。

- 包名：`web-mask-layer`（MIT，无运行时依赖）
- 包管理器约束：`packageManager: pnpm@9.15.9`
- 入口文件：`src/index.ts`（具名导出 `WebMaskLayer` 与 `MaskLayerOption`）
- 样式导出：`web-mask-layer/style.css`（指向 `dist/web-mask-layer.css`）
- 文档站：`https://xcy960815.github.io/web-mask-layer/`

## 目录职责

```text
src/
├── index.ts                      # 包入口与公共类型导出
├── types.ts                      # MaskLayerOption 类型定义
├── components/
│   ├── web-mask-layer.ts         # WebMaskLayer 单例类（DOM 挂载、动画与目标 position 恢复）
│   └── web-mask-layer.css        # 遮罩定位、省略号动画与进入/离开过渡样式
├── main.ts                       # 本地 Vite Demo 入口
└── App.vue                       # 本地 Demo 演示页面

docs/                             # 对外发布的 VitePress 双语文档站（非临时材料目录）
types/                            # Rollup 生成的包级类型声明（web-mask-layer.d.ts）
rollup.config.js                  # ESM/UMD/minified UMD/CSS/DTS 打包配置
.github/workflows/deploy-docs.yml # 推送 master 分支部署 GitHub Pages
```

## 关键实现与构建事实

- **行为约定**：默认值 `text: '数据加载中'`、`target: document.body`、`background: '#000'`、`color: '#fff'`、`opacity: '0.5'`、`customClass: ''`。传入字符串等价于 `{ text }`。
- **单实例与动画**：遮罩打开期间会记录并改写目标元素的内联 `position` 为 `'relative'`，关闭动画（`100ms`）结束后移除节点并恢复原值。打开状态下再次调用 `createLoading()` 仅更新文字；离开动画期间调用会新建遮罩。
- **SSR 安全**：`createLoading()` 与 `closeLoading()` 在缺少 `window` 或 `document` 时直接返回。
- **UMD 全局约定**：`rollup.config.js` 中 UMD 全局名为 `WebMaskLayer`（构造函数为 `WebMaskLayer.WebMaskLayer`）。
- **构建与发布**：`pnpm run build` 直接清空并重建 `dist/` 与 `types/`；当前无 npm 自动发布 workflow。
- **测试现状**：本仓库当前**未配置**自动化单元测试框架（无 Vitest / Jest）。

## 文档归属规则

本项目将文档分为两类：

- **`.agents/`**：长期有效、指导 AI 与维护者实现、排障、review 的执行规则与稳定架构边界（结论优先，不堆过程记录）。
- **`docs/`**：对外发布的 **VitePress 双语文档站**（英文 `docs/index.md`、`docs/guide/`；中文 `docs/zh-CN/`；配置在 `docs/.vitepress/config.mts`），通过 `.github/workflows/deploy-docs.yml` 部署至 GitHub Pages。`docs/` 是正式产品文档资产，**绝不能当作临时草稿或归档目录清理**。

维护规则：

1. 长期协作约束、验证要求、模块边界写入 `.agents/`。
2. 公开 API、样式引入方式或行为说明变更时，同步更新 `docs/`（中英文）与 `README.md` / `README.zh-CN.md`。
3. 不要把临时排障草稿或一次性过程笔记提交到 `docs/`。
