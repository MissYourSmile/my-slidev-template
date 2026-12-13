# 我的 Slidev 模版

在线预览：<https://missyoursmile.github.io/my-slidev-template/>

[![Deploy to GitHub Pages](https://github.com/MissYourSmile/my-slidev-template/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/MissYourSmile/my-slidev-template/actions/workflows/deploy-pages.yml)

## Quick start

**环境要求**：Node.js 24（与 Netlify 部署环境一致）、pnpm（仓库使用 `pnpm-lock.yaml`）。

```bash
# 安装依赖
pnpm install

# 启动开发服务器，自动打开浏览器
pnpm dev

# 构建静态站点到 dist/
pnpm build

# 导出 PDF / PNG / PPTX
pnpm export
```

## 设计原则

- 正文字体：杨任东竹石体
- 代码字体：Fira Code Nerd Font
- 字体大小：
  - `h1`: `36px`, `bold`
  - `h2`: `32px`, `bold`
  - `h3`: `28px`, `bold`
  - `h4`: `24px`, `bold`
  - `h5`: `20px`, `bold`
  - `h6`: `16px`, `bold`
  - `p`, `li`, `pre`, `code`: `16px`
- [slides.md](slides.md) 作为入口，通过 frontmatter 的 src 引入：

  ```md
  ---
  src: pages/xxx.md
  ---
  ```

## 常用 Layout

- [Cover](pages/_cover.md)
- [Section](pages/_section.md)
- [Default](pages/_default.md)
- [Two Cols](pages/_two-cols.md)
- [Image](pages/_image.md)
- [Image Left](pages/_image-left.md)
- [Image Right](pages/_image-right.md)
- [Center](pages/_center.md)

## 部署

推送到 `main` 后，[deploy-pages.yml](.github/workflows/deploy-pages.yml) 会自动构建并发布到 GitHub Pages：

- 访问地址：<https://missyoursmile.github.io/my-slidev-template/>
- 构建命令：`pnpm exec slidev build --base "/my-slidev-template/"`，产物在 `dist/`
- 也支持在 Actions 页面手动触发（`workflow_dispatch`）

首次部署前需在仓库 **Settings → Pages → Build and deployment** 中把 Source 设为 **GitHub Actions**。

如果仓库改名、迁移到 `<owner>.github.io` 仓库或绑定自定义域名，`--base` 需要相应调整（用户主页仓库应为 `/`）。
