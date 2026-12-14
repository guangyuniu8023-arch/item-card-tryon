# Item Card Try-On · 实物图卡与试穿 Prompt 手册

## 1. Stage A：棚拍单品图卡 Prompt（生成 `cards/0i.jpg`）

### 赛道 A：潮流服装平铺图卡（OOTD Flat-Lay）
- **EN（推荐）：**
  `Generate ONE clean 3:4 studio e-commerce flat-lay product photograph on a pure soft off-white background (no person, no head, no hands, no hanger): {ITEM_DESC}. Softbox catalog lighting, centered with generous clean margin, zero text, zero watermark.`
- **推荐 5 套女装单品：**
  1. `清冷韩系`：soft heather-gray oversized ribbed knit cardigan layered over a crisp white crew-neck tee with a delicate thin silver necklace at the collar
  2. `千金小香`：tailored ivory cream bouclé Chanel-style tweed jacket with gold buttons and braided trim over an off-white collar with a dainty black silk bow ribbon and tiny pearl stud earrings
  3. `甜酷机车`：distressed cropped black faux-leather moto jacket open over a charcoal graphic baby-tee with chunky layered silver chain necklace
  4. `新中式`：luminous moon-white silk jacquard mandarin-collar blouse with knotted frog buttons and dainty celadon jade drop earrings
  5. `法式酒红`：romantic deep burgundy square-neck puff-sleeve textured cotton vintage blouse with delicate gold hoop earrings and thin gold pendant necklace

### 赛道 B：假发头模图卡（复刻抖音爆款假发试戴）
- **EN（推荐）：**
  `Generate ONE clean 3:4 salon mannequin head wig display photograph on a clean soft studio lavender-blue gradient background (smooth faceless white mannequin head showing ONLY the exact hairstyle): {HAIRSTYLE_DESC}. Crisp studio lighting, realistic glossy hair strands, centered, zero text, zero watermark.`
- **推荐 5 款假发头模：**
  1. `羊毛大卷`：voluminous long jet-black glossy wavy curls with wispy bangs
  2. `芭比浅金`：luxurious honey-platinum blonde long layered beach waves with air bangs
  3. `海王酒红`：vibrant rich wine-red collarbone-length layered hair with soft wispy bangs
  4. `初恋一刀切`：sleek ultra-glossy jet-black chin-length straight bob with middle part
  5. `高马尾公主卷`：high half-up voluminous dark-chocolate brown cascading curls with airy bangs

### 赛道 C：萌宠头套/小衣服图卡
- `Generate ONE clean 3:4 studio flat-lay pet costume product photograph on pure off-white background (no pet, no hands): {PET_ITEM_DESC} (e.g., cute knitted strawberry cat hat / tiny denim biker vest / royal plush mini crown). Centered, crisp lighting, zero text.`

---

## 2. Stage B：双图参考 1:1 精准试穿 Prompt（输入 `[用户底图, cards/0i.jpg]`）

- **ZH：**
  `将【图2】中的真实单品/发型 1:1 精准穿戴到【图1】中主体身上（颜色、材质、版型、细节与配饰与【图2】完全一致）。100% 严格锁死【图1】人物的真实五官长相、眼神表情、姿势动作、身体比例、机位构图与原始背景不变，严禁换脸或移动构图中心，自然融合原图光影。`
- **EN：**
  `Virtually dress/fit the exact item or hairstyle shown in Image 2 onto the subject in Image 1 with 1:1 fidelity to Image 2's color, fabric texture, cut, and accessories. Strictly lock 100% of Image 1's exact real face, expression, pose, body scale, camera framing, and original background unchanged, blending natural lighting seamlessly.`

---

## 3. 可选生视频 Prompt（I2V 活体试戴秀）

- **服装试穿 I2V（3–5s）：**
  `严格以输入图片为首帧无缝启动，固定机位不切镜。人物保持真实五官完全不变，自然展现对镜试衣的微动态：轻轻整理衣领、放松微转肩膀展示面料版型，眼神看向镜头露出自信轻笑。`
- **假发试戴 I2V（3–5s）：**
  `严格以输入图片为首帧无缝启动，固定机位不切镜。人物保持真实五官完全不变，轻轻抬手拨动一侧新发丝并自然微歪头微笑，发丝随动作呈现真实光泽飘动。`

---

## 4. 爆款发布文案与评论钩子

- 穿搭版：`把 5 件心动衣服直接往身上贴！评论区帮我选，明天出门穿第几件最显气质？#AI试衣 #OOTD #穿搭图鉴`
- 假发版：`原来我原本的发型才是本体锚点😂 第 3 个酒红头发好像还不错？姐妹们投一票！#AI换发型 #发型参考`
