# Debian / Linux 基础操作入门（网页幻灯片）

面向团队技术小例会的 **Debian / Linux 基础操作实战** 交互式演示文稿，采用现代浅色 Bento 卡片风格设计，单文件零构建依赖，打开即用，适合明亮会议室投屏及直接托管至 Cloudflare Pages。

## 文件结构

- `index.html`：完整幻灯片（13 页，内联样式、SVG 图表与交互脚本，无外部字体/图片依赖）

## 演示快捷键

| 按键 / 操作 | 功能 |
| --- | --- |
| `→` / `↓` / `Space` / `PageDown` | 下一页 |
| `←` / `↑` / `PageUp` | 上一页 |
| `Home` / `End` | 跳至首页 / 尾页 |
| `O`（或点击左下角「目录」） | 打开 13 页目录总览并快速跳转 |
| `F` | 切换全屏模式 |
| 鼠标滚轮 / 触控左右滑动 | 翻页 |
| 点击代码块「复制」或速查表命令 | 一键复制命令到剪贴板 |

## 本地预览

直接用浏览器打开根目录下的 `index.html`，或在项目目录运行任意静态文件服务即可：

```bash
python3 -m http.server 8080
```

## 部署到 Cloudflare Pages

1. 将本仓库推送到 GitHub。
2. 在 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git** 中选择该仓库。
3. 构建配置保持静态直出即可：
   - **Framework preset**：`None`
   - **Build command**：留空
   - **Build output directory**：`/`（或 `.`）
4. 点击 **Save and Deploy**，数秒内即可生成全球 CDN 演示链接。
