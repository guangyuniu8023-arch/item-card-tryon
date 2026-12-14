# item-card-tryon

将单张人像或萌宠照片制作成 **1080×1920 · 60fps** 抖音爆款**「实物图卡贴身试戴 / 换装」**竖屏视频（MP4）的 Agent Skill。

## 效果特点
- **彻底去文字标签**：左侧悬浮真实棚拍单品图卡（服装平铺 / 假发头模 / 墨镜配饰 / 宠物头套），每拍图卡滑出放大并精准贴合主体部位融合穿戴。
- **生图 + 可选生视频双层编排**：支持 Agent 两段式调用生图模型（生成干净单品图卡 → 双图参考 1:1 锁脸试穿，亦支持直接导入商品图），可选接入 I2V 生视频实现试戴后撩发/转肩活体展示。
- **纯动效交互音轨（无背景音乐）**：默认仅保留图卡滑入空气嗖声与贴合磁吸动效音，方便导入抖音 / 剪映直接配热门 BGM。
- **像素级自动对齐**：内置有界相位相关纠偏，杜绝换装切图时人脸抖动。

## 目录结构
- [`SKILL.md`](./SKILL.md) — Agent 完整执行协议与质检门禁
- [`references/prompts.md`](./references/prompts.md) — 服装平铺 / 假发头模 / 萌宠单品两段式生图与 I2V Prompt 模板
- [`scripts/render.py`](./scripts/render.py) — 独立 1080×1920 60fps 合成与质检脚本
- [`requirements.txt`](./requirements.txt) — Python 依赖

## 快速运行
```bash
pip install -r requirements.txt
python scripts/render.py --manifest path/to/manifest.json --out path/to/out
```
输出 `output.mp4`（H.264 `yuv420p` + AAC 纯动效音轨）、`qa_contact_sheet.jpg` 与 `cover.jpg`。
