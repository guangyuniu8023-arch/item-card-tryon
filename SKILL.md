---
name: item-card-tryon
description: >-
  将单张人像或萌宠照片制作成 1080×1920 60fps 抖音爆款「实物图卡贴身试戴/换装」动态视频（MP4）。
  参考抖音高赞假发头模贴脸玩法，彻底去文字标签：左侧悬浮真实棚拍实物单品图卡（服装平铺 / 假发头模 / 墨镜配饰 / 宠物头套），
  每拍图卡滑出放大并直接贴合主体对应部位融合穿戴。支持 Agent 两段式调用生图模型（先产棚拍单品图卡，再双图参考 1:1 精准上身试穿，
  亦支持直接导入用户商品图）+ 可选调用生视频模型（I2V 活体撩发/转肩试衣展示），由内置 60fps 排版脚本自动对齐并直出成片与质检接触表。
  当用户想要制作“实物图卡试戴 / 假发头模贴脸 / 商品图卡一键试穿 / 宠物头套试戴”视频时触发本 Skill。
license: "MIT"
---

# Item Card Try-On（实物图卡贴身试戴台）

**工作流本质：** Agent 用 Prompt 编排**生图模型**（生成/读取实物单品图卡 + 双图参考精准上身试穿）与**可选生视频模型**（I2V 活体试戴微动态），再运行包内独立排版脚本 [`scripts/render.py`](./scripts/render.py) 输出 1080×1920 60fps H.264+AAC 成片与质检图。

## 适用场景与核心卖点

- **零大字标签依赖**：直接用真实棚拍商品/头模图卡作为视觉触发介质，一眼秒懂，商业种草感拉满。
- **4 大高频赛道**：穿搭换装（平铺衣服图卡）、发型/假发试戴（无脸假发头模卡）、配饰试戴（墨镜/帽子/耳饰）、萌宠变装（可爱头套/小衣服）。
- **像素级锁脸控制变量**：内置有界相位相关自动对齐，杜绝切图时人脸跳动。

---

## 执行前硬约束

1. **必须有真实用户底图**：严禁无底图空跑；未收到照片时先请用户上传。
2. **图卡与上身结果必须 1:1 对应**：
   - 若用户自带商品图，直接作为 `card_image` 并用双图参考改图 `[用户底图, 商品图]` 生成上身图；
   - 若用户未带商品图，走**两段式生图**：先并发生成干净纯白底棚拍单品卡 `cards/01.jpg`..`05.jpg`，再双图参考精准穿戴到用户身上。
3. **交付前必查 `qa_contact_sheet.jpg`**：核验图卡落点准确、单品与穿戴图一致、人脸锁死无漂移。

---

## 标准 5 步执行流

### Step 1：审图与确定锚点 `anchor`
观察用户照片，确定目标贴合部位的归一化坐标 `[ax, ay]`：
- 换发型/假发/帽子：`[0.50, 0.28]`
- 换上衣/外套/连衣裙：`[0.50, 0.62]`
- 戴墨镜/耳饰：`[0.50, 0.36]`

### Step 2：调用生图模型（两段式并发出图）
参考 [`references/prompts.md`](./references/prompts.md) 中的中英 Prompt 模板：
1. **Stage A（产出 5 张棚拍单品图卡）**：并发生成干净纯浅底、无人物无文字的单品图卡保存至 `cards/01.jpg`..`05.jpg`（用户已提供商品图则跳过）。
2. **Stage B（双图参考 1:1 精准试穿）**：并发传入 `[用户底图, cards/0i.jpg]`，严格锁死人物五官、姿势、构图与背景，生成上身效果图保存至 `variants/01.jpg`..`05.jpg`。

### Step 3：可选调用生视频模型（I2V 活体试衣镜）
若当前 Agent 挂载了生视频模型（Seedance / Kling / Wan / Vidu / Veo）：
- **推荐档位（Tier 1 压轴高潮）**：对最惊艳的最后 1 套上身图调用 1 次 I2V（3–5s），生成自然撩发、整理衣领或微转肩线的活体展示 `variants/finale.mp4`，填入最后一步的 `"video"` 字段（Prompt 必加：`严格从输入图片首帧无缝启动，固定机位不切镜`）。
- **旗舰档位（Tier 2 全活体）**：为每套造型并发生成 2–3s I2V 片段填入各自 `"video"`。
- **无生视频工具（Tier 3）**：跳过本步，直接进入 Step 4。

### Step 4：写 `manifest.json` 并一键排版合成 60fps MP4

```json
{
  "base": "portrait_base.jpg",
  "anchor": [0.50, 0.62],
  "beat_sec": 1.95,
  "hold_outro_sec": 2.6,
  "fps": 60,
  "align": "auto",
  "audio": "sfx-only",
  "show_card_caption": false,
  "steps": [
    {"label": "清冷韩系", "card_image": "cards/01.jpg", "image": "variants/01.jpg"},
    {"label": "千金小香", "card_image": "cards/02.jpg", "image": "variants/02.jpg"},
    {"label": "甜酷机车", "card_image": "cards/03.jpg", "image": "variants/03.jpg"},
    {"label": "新中式",   "card_image": "cards/04.jpg", "image": "variants/04.jpg"},
    {"label": "法式酒红", "card_image": "cards/05.jpg", "image": "variants/05.jpg", "video": "variants/finale.mp4"}
  ]
}
```

运行独立渲染脚本：
```bash
python ".agents/skills/item-card-tryon/scripts/render.py" \
  --manifest "output_dir/manifest.json" \
  --out "output_dir"
```
- `audio` 默认 `"sfx-only"`（仅保留图卡滑入空气嗖声与贴合磁吸动效音，不含背景音乐，方便直接导入抖音/剪映搭配热门 BGM）；如确需混入自带音乐，可传入本地 `.mp3`/`.wav`/`.m4a` 路径，设为 `"mute"` 则完全静音。

### Step 5：质检交付
查看生成的 `qa_contact_sheet.jpg`，确认图卡美观完整、上身一致、人脸稳定，然后交付 `output.mp4`、`cover.jpg` 与高互动评论区钩子文案。
