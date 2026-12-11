# AI 輔助網頁遊戲開發 5 步工作流 (Web Game Dev Playbook)

這份文檔針對 **Web 全棧工程師 + Coding Agents** 的協作場景, 將 Matt Pocock 的 `The Main Flow` (`grill-with-docs -> to-spec -> to-tickets`) 與遊戲工程的 **垂直切片 (Vertical Slice)** 及 **路徑 B (AI 風格化資產 + 自動預處理管線)** 深度結合, 徹底解決"純代碼難拓展"與"後期換皮變拼貼"的痛點.

## 核心工作流總覽

```mermaid
flowchart LR
    S1["Step 1: 極簡灰盒 Prototype<br/>(驗證核心玩法)"] --> S2A["Step 2a: 鎖定 Game Creative Brief<br/>(Skill: game-creative-brief)"]
    S2A --> S2B["Step 2b: 鎖定 Art & Asset Spec<br/>(Skill: game-art-spec)"]
    S2B --> S3["Step 3: 遊戲化 The Main Flow<br/>(grill -> spec -> tickets)"]
    S3 --> S4A["Step 4a: Path B 生成基礎資產<br/>(風格錨點 + 批量提示詞)"]
    S4A --> S4B["Step 4b: 資產自動預處理與 QA<br/>(Skill: game-asset-pipeline)"]
    S4B --> S4C["Step 4c: Vertical Slice 融合驗收<br/>(1 場景 + 光影/後處理 + 調參)"]
    S4C --> S5["Step 5: 數據驅動規模化迭代<br/>(配置表擴展 + 批量跑管線)"]
```

### 與傳統 Web 開發流程的關鍵差異
1. **先定視覺規格, 再寫技術 Spec**: 美術風格決定了渲染管線, 坐標系, 投影視角與資產接口, 必須在 `to-spec` 之前鎖定.
2. **灰盒不求好看, 切片必須達標**: Prototype 階段只驗玩法; 真正決定畫質上限的是 Step 4 的單屏垂直切片 (Vertical Slice), 而非開發完所有功能後再換皮.
3. **統一性 > 單體精細度**: 寧要全場風格, 光影, 色盤 100% 統一的簡潔資產, 也不要 10 張各自精緻但彼此割裂的 AI 原圖.

---

## Step 1: 極簡灰盒 Prototype (純玩法驗證)

**目標**: 用最低成本驗證"核心操作與玩法循環是否好玩", 絕不在這一步打磨視覺.

### 執行要點
- 向 Coding Agent 明確下達**灰盒約束**:
  - 僅使用純色幾何圖形 (方塊, 圓形, 膠囊體) 與最基礎的純色背景.
  - 禁止花時間寫複雜著色器, 精細繪製函數或華麗 UI 動效.
  - 聚焦核心循環 (Core Loop): 操作輸入 -> 空間移動/碰撞 -> 核心反饋 -> 勝敗條件.
- 建議將此階段產物視為**可拋棄原型 (Throwaway Prototype)**, 只提取其中驗證有效的核心數值與狀態機邏輯.

### 驗收出口 (Exit Gate)
- 你自己連續試玩 3-5 分鐘, 覺得這個玩法機制本身有趣, 值得投入視覺與工程化建設.

---

## Step 2: 鎖定 `ART_ASSET_SPEC.md` (視覺與資產技術合約)

**目標**: 在寫任何正式架構 Spec 之前, 先把視覺風格, 渲染方式, 色盤與資產標準全部固化成一份機器可讀的規格文檔 `docs/ART_ASSET_SPEC.md`.

### 執行方式
直接喚起 **`game-art-spec`** Skill (用法與 `grilling` 一致, 採用分輪決策樹拷問, 每一輪給出推薦項供你快速確認):

1. **對齊顆粒度**: 先確認本次項目的規模檔位 (`Lite` 輕量實驗 / `Standard` 標準獨立小遊戲 / `Production` 多場景完整版).
2. **鎖定視覺基準**:
   - 渲染方式與維度 (2D 像素 / 2D 風格化插畫 / 2.5D 等距 / 3D Low-Poly / 3D 卡通著色 / 純程序化).
   - 攝像機視角與尺度單位 (例如 2D 3/4 俯視角, 或 3D 正交/透視 FOV 與 `1 unit = 1m`).
   - **主色盤 (嚴格限制 5-8 個語義色)**: 按背景層, 環境層, 交互/主角層, 危險/特效層, UI 層分配具體 Hex 色值, 鎖定明度層級 (背景暗/低飽和, 交互物高對比).
   - **光影歸屬權**: 鎖定單一全局光照方向, 並明確規定**"原始資產不含地面陰影, 陰影由引擎代碼統一渲染"**.
3. **鎖定資產技術標準與垂直切片清單**:
   - 2D: 目標解析度, 透明通道規則, 留白比例, 錨點規則 (如角色腳底居中 `(0.5, 1.0)`), 無縫平鋪要求.
   - 3D: `.glb` 格式, 統一高度與朝向 (`+Z` 朝前, `+Y` 朝上), 原點歸零至底部中心, 面數預算, 貼圖規格.
   - 明確 Step 4 垂直切片僅需的 4-6 個最小資產清單 (1 主角 + 1 敵人/障礙 + 1 地表 + 1 道具/特效 + 1 HUD 框架) 及對應 `AssetManifest` ID.
   - 若選擇路徑 B, Skill 會在文檔末尾自動填入**可直接複製的項目定制版 AI 生圖提示詞**與**預處理管線參數配置**.

### 驗收出口 (Exit Gate)
- 項目內生成 `docs/ART_ASSET_SPEC.md`, 且你確認其中每一項規格與垂直切片資產清單.

---

## Step 3: 遊戲化改造的 `The Main Flow` (`grill-with-docs -> to-spec -> to-tickets`)

**目標**: 將 `docs/ART_ASSET_SPEC.md` 作為前置輸入, 走你熟悉的 Matt Pocock 工作流產出正式工程 Spec 與 Tickets.

### 必須注入的四條架構紅線
在執行 `grill-with-docs` 與 `to-spec` 時, 明確要求把以下四條寫入架構決策 (ADR / Implementation Decisions):

1. **邏輯與表現徹底分離 (Headless Simulation vs Presentation)**:
   - `src/simulation/`: 純遊戲規則, 物理碰撞, 狀態機與數值計算, **禁止引入任何渲染庫 (Canvas/PixiJS/Three.js) 或 DOM API**.
   - `src/presentation/`: 渲染器, 攝像機, 資產加載, 粒子與音效, 通過只讀狀態快照或事件總線 (Event Bus) 驅動畫面.
2. **資產註冊表驅動 (`AssetManifest`-Driven)**:
   - 所有視覺資源統一通過 `assets/asset-manifest.json` 映射加載, 禁止在業務代碼中硬編碼圖片路徑, 尺寸或手寫臨時繪圖兜底邏輯.
   - 在真實資產導入前, 渲染層僅通過 Manifest 的尺寸與錨點渲染標準灰盒佔位符.
3. **數據驅動配置 (`src/data/`)**:
   - 關卡結構, 角色屬性, 敵人波次, 技能參數全部抽離為 JSON / TypeScript Schema, 方便日後零改代碼拓展玩法.
4. **內置實時調參面板 (Live Tuning)**:
   - 開發模式下默認掛載 `lil-gui` 或 `Tweakpane`, 暴露光照強度, 色調, 霧效, 鏡頭角度, 角色速度, 重力與 Juice 反饋參數, 支持實時拖動調優並導出 JSON 配置回寫.

### Ticket 拆分原則
- **Milestone 1 必須是 Step 4 的 Vertical Slice (垂直切片)**, 不要先把所有關卡與複雜系統全開發完再接美術!

---

## Step 4: Vertical Slice 垂直切片 + Path B 資產管線

**目標**: 先用最小資產集合 (4-6 個資產) 完整跑通 `AI 生成 -> 自動預處理清洗 -> 代碼加載 -> 場景光影融合` 的全鏈路, 確保**單屏畫面質感達到預期**後再規模化擴展.

### 4.1 路徑 B: 用 AI 生成單一風格基礎資產的通用提示詞套組

> **核心鐵律 (防拼貼翻車)**:
> 1. **先定錨點, 再量產**: 先生成一張包含多個元素的 **風格錨點表 (Style Anchor Sheet)** 作為視覺基準, 後續單體生成盡量配合生圖模型的 Reference / Image-to-Image / Style Reference (`--sref` 或參考圖上傳) 功能鎖定畫風.
> 2. **把"去背與光影"留給管線和引擎**: 要求 AI 畫在純色平塗背景 (Chroma Background) 上, 不要地面陰影, 不要場景裝飾, 不要裁切邊緣.
> 3. **把變數替換為 `ART_ASSET_SPEC.md` 中的鎖定值**: 下列 `{{...}}` 佔位符均直接對應 Step 2 鎖定的規格.

---

#### 模板 1: 風格錨點表提示詞 (2D Style Anchor Sheet -- 第一步必做)
先用此提示詞生成一張 4-6 個核心元素同框的風格基準圖, 滿意後保存為 `assets/raw/_style_anchor.png`, 後續所有生圖都把它作為風格參考圖傳入.

```text
Game art style bible sheet for a {{GENRE}} game, {{ART_STYLE}} style.
Strict camera view: {{CAMERA_ANGLE}} (consistent across every item).
Strict limited color palette ONLY using these hex colors and their direct tints/shades: {{PALETTE_HEX_LIST}}.
Lighting: soft uniform diffused light from {{LIGHTING_DIR}}, subtle clean shading, NO baked ground shadows, NO dramatic rim light bleeding.
Layout: cleanly arranged on a flat solid {{CHROMA_BG_COLOR}} background with generous spacing between items:
1. {{HERO_DESC}}
2. {{ENEMY_DESC}}
3. {{PROP_DESC}}
4. {{PICKUP_OR_ICON_DESC}}
5. {{GROUND_TILE_SAMPLE_DESC}}
Consistent line weight ({{LINE_STYLE}}), crisp readable silhouette, game-ready asset design, high craft, cohesive visual identity.
Avoid: text, labels, grid lines, frames, borders, UI boxes, cast drop shadows on floor, cluttered background, gradients on background, photorealistic noise, cropped edges.
```

---

#### 模板 2: 2D 單體資產批量生成提示詞 (角色 / 敵人 / 道具 / 建築)
配合 `assets/raw/_style_anchor.png` 作為風格參考圖使用, 每次只替換 `{{SUBJECT_DESC}}` 與 `{{POSE_OR_ORIENTATION}}`.

```text
Single isolated 2D game sprite asset of {{SUBJECT_DESC}}, {{POSE_OR_ORIENTATION}}.
Match the exact art style, brush/pixel density, line weight ({{LINE_STYLE}}), and proportions of the reference style sheet.
Camera perspective: strict {{CAMERA_ANGLE}}, fully visible from head to base, centered with 15% empty margin on all four sides (never cropped).
Color palette strictly restricted to: {{PALETTE_HEX_LIST}}.
Lighting: soft even lighting from {{LIGHTING_DIR}}, clean material readability, ZERO cast shadow on the ground, ZERO ambient occlusion floor smudge.
Background: completely flat, uniform, untextured solid {{CHROMA_BG_COLOR}} background for clean alpha extraction.
Clean silhouette readable at small in-game size ({{TARGET_DISPLAY_SIZE}}).
Avoid: multiple objects, ground plane, shadow underneath, pedestal, aura glow bleeding into background, text, watermark, frame, vignette, background gradient.
```

> **背景色 (Chroma) 選擇技巧**: 不要永遠用純白! 如果資產本身包含白色或淺米色, 背景用高對比的純綠 `#00FF00` 或純洋紅 `#FF00FF` (且該色不在你的色盤內); 如果資產含綠色, 用純洋紅 `#FF00FF`, 這樣預處理腳本去背最乾淨, 不會誤傷主體.

---

#### 模板 3: 2D 無縫平鋪地表 / 背景紋理提示詞 (Seamless Tileable Texture)

```text
Seamless tileable 2D game ground texture of {{GROUND_DESC}}, {{ART_STYLE}} style.
Strict top-down flat orthographic view (90 degrees straight down), zero perspective distortion, perfectly repeatable on all four edges (seamless tile).
Low-frequency background value hierarchy: muted saturation and gentle contrast so foreground game characters stand out clearly against it.
Color palette strictly restricted to ground/environment subset: {{GROUND_PALETTE_HEX_LIST}}.
Uniform flat illumination with zero directional vignette and no dark corners.
Avoid: large focal landmarks that reveal tiling seams, harsh high-contrast shadows, borders, frames, text, characters, perspective slant.
```

---

#### 模板 4: 3D 基礎模型生成提示詞 (Text-to-3D 或 Multi-View Turnaround 圖轉 3D)
適用於 Meshy / Tripo / Rodin, 或先用圖像模型生成正交三視圖再送入 Image-to-3D. **關鍵是要求"無烘焙陰影的乾淨幾何與漫反射貼圖"**, 把光影交給 Three.js / Babylon.js 引擎實時打光.

```text
Single isolated 3D game asset of {{SUBJECT_DESC}}, {{ART_STYLE_3D}} style (e.g., stylized low-poly, clean hand-painted toon).
Standing upright in neutral symmetrical pose ({{POSE_3D}}, e.g., A-pose or clean front-facing neutral stance), facing straight forward along front axis, resting flat on invisible ground plane.
Clean, bold, watertight simplified geometry with clear chunky silhouette readable from {{CAMERA_ANGLE}} game camera.
Texture & material: matte stylized surface, clean flat/unlit albedo color map strictly using palette {{PALETTE_HEX_LIST}}, NO baked directional shadows, NO baked specular highlights, NO heavy metallic reflections.
Plain solid neutral background, centered with generous margin, zero floor plane, zero pedestal, zero floating detached tiny debris.
Avoid: photorealistic micro-noise, thin fragile wires/hairs, baked dark cast shadows, dramatic studio rim lights, asymmetrical tilted base, text.
```

---

#### 模板 5: 提升路徑 B 一致性的 3 個實戰補充技巧
1. **靜態主體 + 代碼程序化動畫 (替代 AI 多幀精靈圖)**: AI 生成多幀連續動作極易閃爍變形. 獨立網頁遊戲更推薦生成 1-2 張高質量關鍵姿態 (如待機 / 動作關鍵幀), 結合代碼實現**擠壓拉伸 (Squash & Stretch), 走路上下彈跳 (Bobbing), 受擊閃白 (Hit Flash), 傾斜慣性 (Tilt)**, 效果往往比抽搐的 AI 幀動畫好 10 倍.
2. **高解析度生成, 低解析度管線下採樣**: 即使最終遊戲是 `64x64` 或 `128x128` 精靈圖, 也讓 AI 以 `1024x1024` 清晰生成, 再由預處理管線統一去背, 對齊, 縮放並映射到鎖定色盤.
3. **固定原圖留檔**: 所有 AI 原始輸出統一放進 `assets/raw/`, 絕不手動覆蓋原圖, 方便日後隨時調整管線參數一鍵重跑.

---

### 4.2 執行資產預處理流水線 (呼叫 `game-asset-pipeline` Skill)

將生成好的原始資產放入 `assets/raw/` 後, 直接調用 **`game-asset-pipeline`** Skill, 並指向你的 `docs/ART_ASSET_SPEC.md` 與原始資產目錄. Coding Agent 會為你自動完成:
1. 讀取 `ART_ASSET_SPEC.md` 中的規格與色盤契約.
2. 編寫項目內可復用的冪等預處理腳本 (`scripts/process-assets.*`), 執行:
   - **2D**: 智能去背 + 邊緣去白邊/防溢色 (Defringe) -> 自動裁切並按錨點對齊至統一畫布尺寸 -> 統一縮放採樣 -> **強制色盤拉齊 / 色調統一化 (Palette Quantization / Color Pull)** -> 平鋪校驗 (地表).
   - **3D**: `.glb` 尺寸歸一化 (`1 unit = 1m`) -> 底部中心原點歸零 -> 統一 `+Z` 朝向 -> 減面優化 (Decimate) -> 貼圖縮放與色盤統一化 -> 材質粗糙度/金屬度校準.
3. 生成標準化的 `assets/asset-manifest.json`.
4. 輸出 **視覺 QA 拼版對比圖 (`assets/qa/contact-sheet.png`)** 並由 Agent 主動看圖驗收 (檢查白邊, 比例, 基線對齊, 色調統一性), 發現個別不達標的原圖會直接指出並給出重生成修正建議.

### 4.3 垂直切片畫面融合驗收 (Compositing & Juice)
將預處理好的資產接入 Milestone 1 切片後, 不要急著加新玩法, 先打開實時調參面板 (`lil-gui` / `Tweakpane`) 調校這 4 層融合效果:
- **接觸陰影 (Contact Shadow)**: 給每個接地物體加統一的半透明橢圓陰影或實時定向陰影, 徹底消除"貼紙漂浮感".
- **全局氛圍統一**: 調整環境光/霧效/色彩分級 (ACES Tone Mapping / Subtle Vignette), 讓背景退後, 主角與交互物跳出.
- **UI 統一性**: 確保 HUD 字體, 圓角, 邊框與色值嚴格復用 `ART_ASSET_SPEC.md` 的色盤.
- **基礎手感 (Juice)**: 加上最基礎的反饋 (擊中頓幀, 輕微震屏, 粒子與音效).

### 驗收出口 (Exit Gate)
- 截一張實時運行的垂直切片畫面: **單看這張截圖, 它像一個完整商業獨立遊戲的片段, 沒有明顯的風格割裂與貼圖廉價感.**

---

## Step 5: 數據驅動的規模化迭代

垂直切片驗收通過後, 項目進入高確定性的線性擴張期:
- **加內容 (新敵人 / 新道具 / 新關卡)**:
  1. 在 `docs/ART_ASSET_SPEC.md` 的清單中追加新 `assetId`.
  2. 用相同的參考圖 + Path B 提示詞生成原圖放入 `assets/raw/`.
  3. 運行一行命令重跑 `scripts/process-assets.*` (自動清洗, 拉齊色調, 更新 `asset-manifest.json` 與 QA 拼版).
  4. 在 `src/data/` 配置表中添加數值與關卡引用.
- **加新機制**: 繼續走 `grill-with-docs -> to-spec -> to-tickets` -> `implement`, 因為邏輯層與渲染/資產層已解耦, 新功能不會破壞既有視覺質感.

---

## 附錄: Skills 協作速查表

| 階段 | 對應 Skill | 輸入 | 核心產出 |
| :--- | :--- | :--- | :--- |
| Step 1 玩法原型 | `prototype` (或直接對話) | 一段玩法概念 | 可拋棄的極簡灰盒原型 |
| Step 2a 題材與節奏 | **`game-creative-brief`** | 玩法概念 / 原型結論 | `docs/GAME_BRIEF.md` (題材, 世界觀, 玩法節奏, 視覺顆粒度, 核心主體清單) |
| Step 2b 視覺合約 | **`game-art-spec`** | `docs/GAME_BRIEF.md` + 參考圖(可選) | `docs/ART_ASSET_SPEC.md` (含色盤, 管線參數, Path B 定制提示詞) |
| Step 3 工程規劃 | `grill-with-docs` -> `to-spec` -> `to-tickets` | `docs/GAME_BRIEF.md` + `docs/ART_ASSET_SPEC.md` | 解耦架構 Spec, ADR, 垂直切片優先的 Tickets |
| Step 4 資產清洗 | **`game-asset-pipeline`** | `docs/ART_ASSET_SPEC.md` + `assets/raw/` | 冪等處理腳本, `assets/processed/`, `asset-manifest.json`, `qa/contact-sheet.png` |
| Step 4-5 實現 | `implement` / `tdd` | Tickets + `asset-manifest.json` | 垂直切片與持續擴展的遊戲版本 |
