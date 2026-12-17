# 东方明珠 · ORIENTAL PEARL

全屏生成式线描交互网页 —— 一个可以直接部署到 GitHub Pages 的单文件站点。

## 直接部署（无需构建）

1. 在 GitHub 新建一个仓库；
2. 把本文件夹里的 `index.html`（以及这份 `README.md`）上传到仓库**根目录**；
3. 打开仓库的 **Settings → Pages**，在 **Build and deployment** 中选择：
   - **Source**: `Deploy from a branch`
   - **Branch**: `main`，目录选 `/ (root)`
4. 保存后等待 1–2 分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`。

## 说明

- `index.html` 已内联全部 JS、CSS 和图形，没有任何外部图片、字体或接口请求；
- 完整保留字符场初始页、点击/触摸转场、线描东方明珠、触水涟漪、全屏与重置交互；
- 支持桌面、平板、手机竖屏以及 `prefers-reduced-motion`；
- 不需要安装 Node、不需要执行构建命令，仓库根目录只有这一个网页也能正常运行。

## 备注

如果以后想继续改源码，请使用完整工程目录里的 `src/`、`scripts/` 与 `pnpm build:site` 命令重新生成 `index.html`。
