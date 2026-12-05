# 本地补丁说明（fork 内改动）

本 fork 在上游 `lark980-web/tapbook` 基础上做了一轮针对**跨页版式绘本**的阅读器改进与两处缺陷修复。
改动集中在 4 个文件，共 +284 / −33 行；不涉及 `book.json` 格式、不改变打包产物结构。

验证环境：Windows 11 + Python 3.11 + Poppler 26.09 + Tesseract 5.4，样本为 Book Dash《A House for Mouse》（19 页、98 个可点读词、68 段音频），产物 Lighthouse 移动端快照 A11y/Best Practices/SEO/Agentic 均为 100。

## 1. `scripts/render_pdf.py`

| 改动 | 原因 |
| --- | --- |
| `run_tool()` 的 `subprocess.run` 增加 `encoding="utf-8", errors="replace"` | Windows 中文环境默认 GBK，遇到 InDesign 导出的全角引号（UTF-8 `0x9d`）会抛 `UnicodeDecodeError`，随后 `extracted.stdout` 为 `None` 再抛 `TypeError`，整条渲染链失败 |
| 新增 `--jpeg-quality`（60–100，默认 92） | 页图体积可控；78 质量相比 92 的 PSNR 为 48.3 dB（视觉无损），单页 218 KB → 146 KB |
| `render-manifest.json` 记录 `jpegQuality` | 复现构建参数 |

## 2. `assets/reader/index.html`

- 内联 SVG `favicon`（data URI）：此前每次打开都会请求 `favicon.ico` 得到 404，控制台常驻红字。
- 新增「整页 / 左半页 / 右半页」切换按钮 `#spread-half`，窄屏只显示图标，宽屏显示「◫ 整页」。
- 无障碍修复：
  - `aria-label` 改为包含可见文字（「整本读：按所选范围朗读整本」等），满足 `label-content-name-mismatch`；
  - 为 `.topbar-actions`、`.book-spread`、`.hotspot-layer`、`.dock-controls`、`.sentence-controls`、`.page-controls` 补 `role="group"`（无 role 的 div 上 `aria-label` 非法）；
  - 移除 `p#active-english` 上非法的 `aria-label`；
  - 新增 `meta name="description"`（启动时按书名覆写）。
- 页图加 `decoding="async"`。

## 3. `assets/reader/reader.css`

- 半页裁切：`.book-page.is-zoomed-half .page-image` 200% 宽 + `translateX(0 | -50%)`，配合页框按半张原图计算。
- 整页跨页时的书脊折痕（`.book-spread.is-source-spread:not(.is-half) .page-left::after`）。
- 首屏骨架 `.book-page::before`（柔光渐变 + 1.5 s 循环，`.is-loaded` 淡出；`prefers-reduced-motion` 下不动画）。
- `.dock-word` 提升到 `min-height: 24px`（原 21.6 px，不满足触控目标尺寸）。

## 4. `assets/reader/reader.js`

- 半页模式：`state.spreadHalf`（0 整页 / 1 左半 / 2 右半）、`spreadHalfWindow()`、热区按半页窗口重映射（跨书脊的词框裁剪，另一侧不渲染）。
- 窄屏自动判定：< 620 px 时按该页词框中心统计（≥75% 在左 → 左半；≤25% → 右半；否则整页）；封面/尾页这类无词页显示「非文字侧」（`bookTextSide()`）。
- 交互：点按钮循环切换并写入 `localStorage` 锁定；竖向滑动 > 80 px 切换半页；首次自动放大显示一次性提示（6 s 过期，`applySpreadHint()` 在每次渲染后贴回）。
- 预取相邻页（±1、+2，`Set` 去重），翻页从「取图+解码」变为 0 次网络。
- 首屏骨架标记：页图 `onload` 时给页框加 `is-loaded`，回收页框时移除。

## 附：未包含在本提交里的本地改动

- `assets/reader/themes/backgrounds/*.webp` 曾在本地用 libwebp q72 重压（3.16 MB → 1.74 MB，PSNR 39.3 dB）。属共享素材再编码，未提交；需要更小的书可在打包后单独处理。
