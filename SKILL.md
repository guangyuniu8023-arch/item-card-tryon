---
name: item-card-tryon
description: >-
  将单张人像或萌宠照片制作成 1080×1920 60fps 抖音爆款「实物图卡贴身试戴/换装」动态视频（MP4）。
  参考抖音高赞假发头模贴脸玩法，彻底去文字标签：左侧悬浮真实棚拍实物单品图卡（服装平铺 / 假发头模 / 墨镜配饰 / 宠物头套），
  每拍图卡滑出放大并直接贴合主体对应部位融合穿戴。支持 Agent 一次性输出全部 4 条独立 Prompt 后单轮批量出齐 4 张不同试穿图
  （1 条 Prompt 严格出 1 张，绝不对单款式生成 4 张重复图）+ 可选调用生视频模型（I2V 活体撩发/转肩试衣展示），
  由内置 60fps 排版脚本自动对齐并直出纯动效音轨（无背景音乐）成片与质检接触表。
  当用户想要制作“实物图卡试戴 / 假发头模贴脸 / 商品图卡一键试穿 / 宠物头套试戴”视频时触发本 Skill。
license: "MIT"
---

# Item Card Try-On（实物图卡贴身试戴台）

**工作流本质：** Agent 先一次性规划并输出全部 **4 条完整独立 Prompt**，再单轮批量调用**生图模型**出齐 4 张互不相同的单品/上身图（可选叠加 **I2V 生视频**活体微动态），最后运行包内独立排版脚本 [`scripts/render.py`](./scripts/render.py) 输出 1080×1920 60fps H.264+AAC 纯动效成片与质检图。

---

## 执行前硬约束（CRITICAL — 严格遵守！）

1. **必须有真实用户底图**：严禁无底图空跑；未收到照片时先请用户上传。
2. **先一次性输出全部 4 条独立 Prompt，再批量出齐 4 张不同图（严禁单图出 4 张重复候选 / 严禁分多轮中断！）**：
   - 在发起生图调用前，必须**一次性把全部 4 款单品的完整独立 Prompt（Prompt 1 ~ Prompt 4）全部写齐输出**，绝不能只写第 1 款就急着调生图。
   - **严格 1 款 = 1 张图，共出 4 张不同款式（绝不对同一款式生成 4 张候选图！）**：
     - 若生图工具支持并发多调用或 `prompts[]` 数组传参：在同一轮一次性提交全部 4 条不同 Prompt，且每条显式指定 **`n = 1` / `count = 1`（单张输出）**；
     - 若生图工具单次强制/默认输出 4 张组图（如端内 Seedream 组图模式）且每轮仅允许发 1 次调用：绝不要只传入 1 个款式让它重复出 4 张！必须将 4 条不同 Prompt 组织为清晰的**「4 张互不相同组图指令（图1=款式1；图2=款式2；图3=款式3；图4=款式4，4张分别对应4个不同款式，严禁重复）」**一次性生成 4 张不同图。
   - **禁止生完第 1 款就停下来问用户“是否继续生成剩余款式”**；必须拿到全部 4 张不同上身图后再自动合成 MP4。
3. **图卡与上身结果必须 1:1 对应**：
   - **用户已提供 4 张商品/发型图（推荐，仅需 1 轮批量出 4 张）**：直接用作 `cards/01..04.jpg`，一次性输出全部 4 条双图试穿 Prompt 并单轮批量出齐 4 张上身图。
   - **用户未提供商品图（两轮批量，每轮 4 张不同图）**：第 1 轮先一次性输出 4 条棚拍单品卡 Prompt 并批量出齐 4 张干净白底图卡 `cards/01..04.jpg`；第 2 轮再一次性输出 4 条双图参考试穿 Prompt 并批量出齐 4 张上身图 `variants/01..04.jpg`。
4. **交付前必查 `qa_contact_sheet.jpg`**：核验图卡落点准确、单品与穿戴图一致、人脸锁死无漂移。

---

## 标准 5 步执行流

### Step 1：审图定锚点 + 一次性输出全部 4 条 Prompt 规划
观察用户照片，确定目标贴合部位归一化坐标 `[ax, ay]`（发型/帽子 `[0.50, 0.28]`、上衣/外套 `[0.50, 0.62]`、墨镜 `[0.50, 0.36]`），参考 [`references/prompts.md`](./references/prompts.md) **一次性列出全部 4 款（Prompt 1 ~ Prompt 4）的完整生图指令**。

### Step 2：批量调用生图模型一次出齐 4 张不同图（每条 Prompt 严格只出 1 张）
按「执行前硬约束第 2–3 条」批量执行：
- Stage A（若用户未提供商品图）：将 4 条单品卡 Prompt 一次批量出齐 4 张不同棚拍单品图卡，保存至 `cards/01.jpg`..`04.jpg`。
- Stage B：将 4 条双图参考试穿 Prompt（`[用户底图, cards/0i.jpg]`）一次批量出齐 4 张不同上身图，保存至 `variants/01.jpg`..`04.jpg`。

### Step 3：可选调用生视频模型（I2V 活体试衣镜）
若当前 Agent 挂载了生视频模型（Seedance / Kling / Wan / Vidu / Veo）：
- **Tier 1（压轴高潮）**：对最后 1 套上身图调用 1 次 I2V（3–5s），生成自然撩发、整理衣领或微转肩线的活体展示 `variants/finale.mp4`，填入最后一步 `"video"` 字段（Prompt 必加：`严格从输入图片首帧无缝启动，固定机位不切镜`）。
- **Tier 3（无生视频工具）**：跳过本步，直接进入 Step 4。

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
    {"label": "新中式",   "card_image": "cards/03.jpg", "image": "variants/03.jpg"},
    {"label": "法式酒红", "card_image": "cards/04.jpg", "image": "variants/04.jpg"}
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
查看生成的 `qa_contact_sheet.jpg`，确认 4 张图卡与上身效果 1:1 一致、人脸稳定，交付 `output.mp4`、`cover.jpg` 与高互动评论区钩子文案。
