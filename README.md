# 🎬 Film Style Reference

**全球名导演视觉风格图鉴 · A visual style codex of world-famous film directors, built for AIGC prompt engineering.**

一个单文件 HTML 网页，整理了 21 位经典导演 / 工作室的视觉语言、调色、构图特征，以及可直接复制到 Midjourney / Stable Diffusion / 即梦等 AI 绘图工具的提示词关键词。

👉 **Live preview:** [https://xwen111.github.io/film-style-reference/](https://xwen111.github.io/film-style-reference/) *(after enabling GitHub Pages)*

---

## ✨ 收录导演

### 🌍 欧美 (9)
Wes Anderson · Christopher Nolan · Stanley Kubrick · Quentin Tarantino · David Fincher · Denis Villeneuve · Tim Burton · Steven Spielberg · Guillermo del Toro

### 🌏 亚洲 (8)
Wong Kar-wai (王家卫) · King Hu (胡金铨) · Shaw Brothers (邵氏武侠) · Shunji Iwai (岩井俊二) · Akira Kurosawa (黑泽明) · Zhang Yimou (张艺谋) · Hou Hsiao-hsien (侯孝贤) · Hirokazu Kore-eda (是枝裕和)

### 🎨 动画 (4)
Hayao Miyazaki / Studio Ghibli · Makoto Shinkai (新海诚) · Pixar

---

## 🚀 用法

1. 下载 `index.html`，双击在浏览器中打开即可
2. 顶部切换 **欧美 / 亚洲 / 动画** 分类筛选
3. 点击任一导演卡片 → 弹出大窗：
   - 自动加载每部代表作的海报预览（Wikipedia API）
   - 一键复制 AI 提示词
   - 跳转 Google / Pinterest / Letterboxd / **Shotdeck** / **Film-Grab** 等专业图库搜更多视觉参考

---

## 🛠️ 技术栈

- 纯静态 HTML + CSS + 原生 JavaScript，无任何依赖
- Wikipedia REST API 动态拉取电影海报（CORS-friendly）
- 响应式布局，支持移动端

---

## 📝 数据来源

资料整理自 StudioBinder, BFI, Criterion, Wikipedia 等公开影评与电影研究资料。图片版权归原作者及版权方所有，本仓库仅作学习与 AIGC 研究参考。

---

## 📄 License

MIT — feel free to fork, remix, and use in your own AI workflows.
