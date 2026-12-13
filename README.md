# 我的 Slidev 模版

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
