# v2ex.k

基于 `WXT + Vue 3 + Manifest V3` 重建的 V2EX 界面增强插件，支持 Chrome 和 Microsoft Edge。

## 开发

```bash
npm install
npm run dev
```

执行 `npm run dev` 时会自动打开 `https://v2ex.com/` 方便联调。

## 构建

```bash
npm run build
npm run zip
npm run build:edge
npm run zip:edge
```

Chrome 构建产物位于 `.output/chrome-mv3/`，Edge 构建产物位于 `.output/edge-mv3/`；打包后的 ZIP 位于 `.output/` 目录。

本地安装时，在 Chrome 的 `chrome://extensions` 或 Edge 的 `edge://extensions` 中开启开发者模式，选择“加载已解压的扩展程序”，然后选择对应的构建目录。

## 当前迁移范围

- 首页 / 节点页 / `recent` / `my/topics` 列表增强
- 左侧导航与 tab 栏
- 阅读面板 iframe
- 主题切换与持久化
- 图片链接转图片

## 说明

- 新实现以 `entrypoints/content.ts` 和 `wxt.config.ts` 为发布入口。
