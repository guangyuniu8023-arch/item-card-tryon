# item-card-tryon

将单张人像或萌宠照片制作成 **1080×1920 · 60fps** 抖音爆款**「实物图卡贴身试戴 / 换装」**竖屏视频（MP4）的 Agent Skill。

## 效果特点
- **彻底去文字标签**：左侧悬浮真实实物单品图卡（服装平铺 / 假发头模 / 墨镜配饰 / 宠物头套），每拍图卡滑出放大并精准贴合主体部位融合穿戴。
- **默认 1 轮出齐 4 张不同试穿图**：省略 `card_image` 时脚本自动从每套试穿图锚点部位智能裁切清晰实物图卡，免去额外生图轮次；亦支持传入 4 张独立商品图或 `card_grid_sheet` 实现 1:1 双图试穿。
- **纯 Pillow + NumPy + FFmpeg（零 OpenCV）**：内置纯 NumPy 二维 FFT 相位相关自动纠偏对齐，100% 兼容端内沙箱单命令 `--config-json` 执行与本地 `--manifest` 调试。
- **纯动效音轨（无背景音乐）**：默认 `audio: "sfx-only"`，仅保留图卡滑出呼啸声与贴合磁吸动效音，方便导入抖音 / 剪映直接配热门 BGM。

## 目录结构
- [`SKILL.md`](./SKILL.md) — Agent 完整执行协议、端内沙箱契约与交付门禁
- [`references/prompts.md`](./references/prompts.md) — 潮流穿搭 / 假发试戴 / 萌宠装扮 Prompt 模板（含并发单图、4 图不同组图与 2×2 兜底模板）
- [`scripts/render.py`](./scripts/render.py) — 纯 Pillow+NumPy+FFmpeg 1080×1920 60fps 独立渲染脚本
- [`requirements.txt`](./requirements.txt) — Python 依赖（无 OpenCV）

## 快速运行
```bash
# 单命令 inline JSON 模式（端内沙箱推荐，省略 card_image 时自动裁切锚点图卡）
python3 scripts/render.py --out path/to/out --config-json '{"base":"base.jpg","anchor":[0.5,0.62],"steps":[{"label":"清冷韩系","image":"01.jpg"},{"label":"千金小香","image":"02.jpg"},{"label":"新中式","image":"03.jpg"},{"label":"法式酒红","image":"04.jpg"}]}'

# 本地 manifest 文件模式
python3 scripts/render.py --manifest path/to/manifest.json --out path/to/out
```
输出严格隔离：`outputs/final.mp4`（唯一可发布成片，H.264 `yuv420p` + AAC 纯动效音轨）、`work/qa_contact_sheet.jpg` 与 `work/cover.jpg`。
