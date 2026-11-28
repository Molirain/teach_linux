# Debian Linux 基础操作（Slidev 幻灯片）

面向团队技术小例会的 **Debian Linux 基础操作** 幻灯片，基于 [Slidev](https://sli.dev/) 构建，极简文档排版，可直接通过 GitHub + Cloudflare Pages 自动构建并静态部署。

## 本地开发与构建

```bash
npm install
npm run dev      # 启动本地预览
npm run build    # 构建静态站点到 dist/
```

## 常用快捷键

- `→` / `Space` / `PageDown`：下一页
- `←` / `PageUp`：上一页
- `O`：打开全部页面概览
- `F`：全屏切换

## Cloudflare Pages 部署配置

在 Cloudflare Dashboard → **Workers & Pages** → **Pages** → **Connect to Git** 关联仓库后，填写以下构建参数：

- **Framework preset**：`None`
- **Build command**：`npm run build`
- **Build output directory**：`dist`
- 环境变量建议配置 `NODE_VERSION=20`（或 `22`）
