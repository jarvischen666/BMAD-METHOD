# BMM 規劃工作流程（第 2 階段）

**閱讀時間：** 約 10 分鐘

## 概述

第 2 階段（規劃）工作流程是**所有項目的必需**。它們使用**可適應規模的系統**將策略性願景轉化為可操作的需求，該系統根據項目複雜性自動選擇合適的規劃深度。

**核心原則：** 單一統一的入口點（`workflow-init`）智能地路由到適當的規劃方法 - 從快速技術規格到全面的 PRD。

**何時使用：** 所有項目都需要規劃。系統會根據複雜性自動調整深度。

---

## 第 2 階段規劃工作流程圖

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','fontSize':'16px','fontFamily':'arial'}}}%%
graph TB
    Start["<b>開始：workflow-init</b><br/>發現 + 路由"]

    subgraph QuickFlow["<b>快速流程（簡單規劃）</b>"]
        direction TB
        TechSpec["<b>PM: tech-spec</b><br/>技術文檔<br/>→ 故事或 Epic+故事<br/>通常 1-15 個故事"]
    end

    subgraph BMadMethod["<b>BMAD 方法（推薦）</b>"]
        direction TB
        PRD["<b>PM: prd</b><br/>戰略 PRD"]
        GDD["<b>遊戲設計師: gdd</b><br/>遊戲設計文檔"]
        Narrative["<b>遊戲設計師: narrative</b><br/>故事驅動設計"]

        Epics["<b>PM: create-epics-and-stories</b><br/>Epic+故事分解<br/>通常 10-50+ 個故事"]

        UXDesign["<b>UX 設計師: ux</b><br/>可選的 UX 規格"]
    end

    subgraph Enterprise["<b>企業方法</b>"]
        direction TB
        EntNote["<b>使用 BMad 方法規劃</b><br/>+<br/>擴展第 3 階段工作流程<br/>（架構 + 安全性 + DevOps）<br/>通常 30+ 個故事"]
    end

    subgraph Updates["<b>中途更新（隨時）</b>"]
        direction LR
        CorrectCourse["<b>PM/SM: correct-course</b><br/>更新需求/故事"]
    end

    Start -->|錯誤修復，簡單| QuickFlow
    Start -->|軟體產品| PRD
    Start -->|遊戲項目| GDD
    Start -->|故事驅動| Narrative
    Start -->|企業需求| Enterprise

    PRD --> Epics
    GDD --> Epics
    Narrative --> Epics
    Epics -.->|可選| UXDesign
    UXDesign -.->|可能更新| Epics

    QuickFlow --> Phase4["<b>第 4 階段：實施</b>"]
    Epics --> Phase3["<b>第 3 階段：架構</b>"]
    Enterprise -.->|使用 BMad 規劃| Epics
    Enterprise --> Phase3Ext["<b>第 3 階段：擴展</b><br/>（架構 + 安全 + DevOps）"]
    Phase3 --> Phase4
    Phase3Ext --> Phase4

    Phase4 -.->|重大變化| CorrectCourse
    CorrectCourse -.->|更新| Epics

    style Start fill:#fff9c4,stroke:#f57f17,stroke-width:3px,color:#000
    style QuickFlow fill:#c5e1a5,stroke:#33691e,stroke-width:3px,color:#000
    style BMadMethod fill:#e1bee7,stroke:#6a1b9a,stroke-width:3px,color:#000
    style Enterprise fill:#ffcdd2,stroke:#c62828,stroke-width:3px,color:#000
    style Updates fill:#ffecb3,stroke:#ff6f00,stroke-width:3px,color:#000
    style Phase3 fill:#90caf9,stroke:#0d47a1,stroke-width:2px,color:#000
    style Phase4 fill:#ffcc80,stroke:#e65100,stroke-width:2px,color:#000

    style TechSpec fill:#aed581,stroke:#1b5e20,stroke-width:2px,color:#000
    style PRD fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style GDD fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style Narrative fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style UXDesign fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style Epics fill:#ba68c8,stroke:#6a1b9a,stroke-width:3px,color:#000
    style EntNote fill:#ef9a9a,stroke:#c62828,stroke-width:2px,color:#000
    style Phase3Ext fill:#ef5350,stroke:#c62828,stroke-width:2px,color:#000
    style CorrectCourse fill:#ffb74d,stroke:#ff6f00,stroke-width:2px,color:#000
```

---

## 快速參考

| 工作流程                     | 代理人        | 軌道         | 目的                                         | 典型故事 |
| ---------------------------- | ------------- | ----------- | ------------------------------------------ | --------------- |
| **workflow-init**            | PM/分析師    | 全部         | 入口點：發現 + 路由                           | N/A             |
| **tech-spec**                | PM            | 快速流程    | 技術文檔 → 故事或 Epic+故事                   | 1-15            |
| **prd**                      | PM            | BMAD 方法   | 戰略 PRD                                    | 10-50+          |
| **gdd**                      | 遊戲設計師   | BMAD 方法   | 遊戲設計文檔                                 | 10-50+          |
| **narrative**                | 遊戲設計師   | BMAD 方法   | 故事驅動遊戲/體驗設計                        | 10-50+          |
| **create-epics-and-stories** | PM            | BMAD 方法   | 將 PRD/GDD 分解為 Epic+故事                  | N/A             |
| **ux**                       | UX 設計師    | BMAD 方法   | 可選的 UX 規格                               | N/A             |
| **correct-course**           | PM/SM         | 全部         | 中途需求變更                                 | N/A             |

**注意：** 故事計數是基於典型使用情況的指導，不是嚴格的定義。

---

## 可適應規模的規劃系統

BMM 使用三個不同的規劃軌道來適應項目複雜性：

### 軌道 1：快速流程

**最適合：** 錯誤修復、簡單功能、清晰範圍、增強功能

**規劃：** 僅技術規格 → 實施

**時間：** 幾小時到 1 天

**故事計數：** 通常 1-15（指導）

**文檔：** tech-spec.md + 故事文件

**示例：** "修復身份驗證錯誤"、"添加 OAuth 社交登錄"

---

### 軌道 2：BMAD 方法（推薦）

**最適合：** 產品、平台、複雜功能、多個史詩

**規劃：** PRD + 架構 → 實施

**時間：** 1-3 天

**故事計數：** 通常 10-50+（指導）

**文檔：** PRD.md（或 GDD.md）+ architecture.md + 史詩文件 + 故事文件

**綠地：** 產品簡介（可選）→ PRD → UX（可選）→ 架構 → 實施

**棕地：** document-project → PRD → 架構（推薦）→ 實施

**示例：** "客戶儀表板"、"電子商務平台"、"將搜索添加到現有應用程序"

**為什麼棕地使用架構？** 將龐大的代碼庫上下文提煉為針對您的特定項目的專注解決方案設計。

---

### 軌道 3：企業方法

**最適合：** 企業需求、多租戶、合規性、安全敏感

**規劃（第 2 階段）：** 使用 BMAD 方法規劃（PRD + Epic+故事）

**解決方案（第 3 階段）：** 擴展工作流程（架構 + 安全性 + DevOps + SecOps 作為可選添加）

**時間：** 總共 3-7 天（1-3 天規劃 + 2-4 天擴展解決方案）

**故事計數：** 通常 30+（但由企業需求定義）

**文檔第 2 階段：** PRD.md + 史詩 + 史詩文件 + 故事文件

**文檔第 3 階段：** architecture.md + security-architecture.md（可選）+ devops-strategy.md（可選）+ secops-strategy.md（可選）

**示例：** "多租戶 SaaS"、"符合 HIPAA 的門戶網站"、"添加 SOC2 審計日誌"

---

## 軌道選擇的工作原理

`workflow-init` 引導您進行教育性選擇：

1. **描述分析** - 分析項目描述的複雜性
2. **教育性演示** - 展示所有三個軌道及其取捨
3. **推薦** - 根據關鍵詞和上下文建議軌道
4. **用戶選擇** - 您選擇合適的軌道

系統引導但從不強制。您可以覆蓋建議。

---

## 工作流程說明

### workflow-init（入口點）

**目的：** 所有規劃的統一入口點。發現項目需求並智能地路由到適當的軌道。

**代理人：** PM（根據需要協調其他人）

**始終使用：** 這是您的規劃起點。除非跳過發現，否則不要直接調用 prd/gdd/tech-spec。

**過程：**

1. 發現（理解上下文、評估複雜性、識別關注點）
2. 路由決策（確定軌道、解釋理由、確認）
3. 執行目標工作流程（調用規劃工作流程、傳遞上下文）
4. 交接（記錄決策、推薦下一階段）

---

### tech-spec（快速流程）

**目的：** 簡單變化的輕量級技術規格（快速流程軌道）。生成技術文檔和故事或 epic+故事結構。

**代理人：** PM

**何時使用：**

- 錯誤修復
- 單個 API 端點添加
- 配置變更
- 小型 UI 組件添加
- 隔離的驗證規則

**主要輸出：**

- **tech-spec.md** - 技術文檔包含：
  - 問題陳述和解決方案
  - 源樹更改
  - 實施細節
  - 測試策略
  - 驗收標準
- **故事文件** - 單個故事或 epic+故事結構（通常 1-15 個故事）

**跳過至階段：** 4（實施）- 不需要第 3 階段架構

**示例：** "當用戶沒有資料圖片時修復空指針" → 單個文件更改、空指針檢查、單元測試、不需要數據庫遷移。

---

### prd（產品需求文檔）

**目的：** 針對軟體產品的戰略 PRD 與 epic 分解（BMAD 方法軌道）。

**代理人：** PM（有架構師和分析師支持）

**何時使用：**

- 中到大型功能集
- 多屏幕用戶體驗
- 複雜的業務邏輯
- 多個系統集成
- 需要分階段交付

**可適應規模的結構：**

- **輕量級：** 單個史詩、5-10 個故事、簡化分析（10-15 頁）
- **標準：** 2-4 個史詩、15-30 個故事、全面分析（20-30 頁）
- **全面：** 5+ 個史詩、30-50+ 個故事、多階段、廣泛的利益相關者分析（30-50+ 頁）

**主要輸出：**

- PRD.md（完整需求）
- epics.md（epic 分解）
- Epic 文件（epic-1-_.md、epic-2-_.md 等）

**集成：** 輸入到架構（第 3 階段）

**示例：** 電子商務結帳 → 3 個史詩（客人結帳、支付處理、訂單管理）、21 個故事、4-6 週的交付時間。

---

### gdd（遊戲設計文檔）

**目的：** 針對遊戲項目的完整遊戲設計文檔（BMAD 方法軌道）。

**代理人：** 遊戲設計師

**何時使用：**

- 設計任何遊戲（任何類型）
- 需要全面的設計文檔
- 團隊需要共同願景
- 發行商/利益相關者溝通

**BMM GDD 與傳統方式的區別：**

- 可適應規模的細節（不是瀑布式）
- 敏捷 epic 結構
- 直接交接給實施
- 與測試工作流程集成

**主要輸出：**

- GDD.md（完整遊戲設計）
- Epic 分解（核心循環、內容、進度、拋光）

**集成：** 輸入到架構（第 3 階段）

**示例：** Roguelike 卡牌遊戲 → 核心概念（Slay the Spire 遇見 Hades）、3 個角色、120 張卡、50 個敵人、26 個故事的 Epic 分解。

---

### narrative（敘事設計）

**目的：** 針對敘事為中心的遊戲/體驗的故事驅動設計工作流程（BMAD 方法軌道）。

**代理人：** 遊戲設計師（敘事設計師角色）+ 創意問題解決者（CIS）

**何時使用：**

- 故事是體驗的中心
- 帶有玩家選擇的分支敘述
- 角色驅動遊戲
- 視覺小說、冒險遊戲、RPG

**與 GDD 組合：**

1. 首先運行 `narrative`（故事結構）
2. 然後運行 `gdd`（將故事與遊戲玩法整合）

**主要輸出：**

- narrative-design.md（完整敘事規格）
- 故事結構（幕、場景、分支）
- 角色（資料、發展、關係）
- 對話系統設計
- 實施指南

**集成：** 與 GDD 組合，然後輸入到架構（第 3 階段）

**示例：** 選擇驅動的 RPG → 3 幕、12 章、5 個選擇點、3 個結局、60K 詞、40 個敘事場景。

---

### ux（UX 優先設計）

**目的：** 針對用戶體驗是主要差異化因素的項目的 UX 規格（BMAD 方法軌道）。

**代理人：** UX 設計師

**何時使用：**

- UX 是主要競爭優勢
- 需要設計思維的複雜用戶工作流程
- 創新交互模式
- 設計系統創建
- 可訪問性至關重要的體驗

**協作方法：**

1. 視覺探索（生成多個選項）
2. 知情決策（使用用戶需求評估）
3. 協作設計（迭代細化）
4. 實時文檔（隨項目發展）

**主要輸出：**

- ux-spec.md（完整的 UX 規格）
- 用戶旅程
- 線框圖和模型
- 交互規格
- 設計系統（組件、模式、令牌）
- Epic 分解（UX 故事）

**集成：** 輸入到 PRD 或更新 epics，然後架構（第 3 階段）

**示例：** 儀表板重新設計 → 帶有分割窗格切換的基於卡片的佈局、5 個卡片組件、12 個顏色令牌、響應式網格、3 個 epics（佈局、視覺化、可訪問性）。

---

### create-epics-and-stories

**目的：** 將 PRD/GDD 需求分解為組織在 epics 中的小塊故事（BMAD 方法軌道）。

**代理人：** PM

**何時使用：**

- PRD/GDD 完成後（通常自動運行）
- 也可以稍後單獨運行以重新生成 epics/故事
- 在主 PRD 工作流程之外規劃故事分解時

**主要輸出：**

- epics.md（所有帶有故事分解的 epics）
- Epic 文件（epic-1-\*.md 等）

**注意：** PRD 工作流程通常自動創建 epics。如果需要，此工作流程可以稍後單獨運行。

---

### correct-course

**目的：** 在實施期間處理重大需求變更（所有軌道）。

**代理人：** PM、架構師或 SM

**何時使用：**

- 優先級在項目中途改變
- 出現新的需求
- 需要範圍調整
- 技術障礙需要重新規劃

**過程：**

1. 分析變化的影響
2. 提出解決方案（繼續、轉向、暫停）
3. 更新受影響的文檔（PRD、epics、故事）
4. 重新路由以供實施

**集成：** 更新規劃工件，可能觸發架構審查

---

## 決策指南

### 選擇哪個規劃工作流程？

**使用 `workflow-init`（推薦）：** 讓系統發現需求並適當地路由。

**直接選擇（高級）：**

- **錯誤修復或單個變更** → `tech-spec`（快速流程）
- **軟體產品** → `prd`（BMAD 方法）
- **遊戲（遊戲玩法優先）** → `gdd`（BMAD 方法）
- **遊戲（故事優先）** → `narrative` + `gdd`（BMAD 方法）
- **UX 創新項目** → `ux` + `prd`（BMAD 方法）
- **企業合規性** → 在 `workflow-init` 中選擇軌道 → 企業方法

---

## 與第 3 階段（解決方案）的集成

規劃輸出輸入到解決方案中：

| 規劃輸出        | 解決方案輸入                           | 軌道決策                  |
| ------------------- | ------------------------------------ | ---------------------------- |
| tech-spec.md        | 跳過第 3 階段 → 直接到第 4 階段      | 快速流程（無架構）           |
| PRD.md              | **架構**（級別 3-4）                 | BMAD 方法（推薦）            |
| GDD.md              | **架構**（遊戲技術）                 | BMAD 方法（推薦）            |
| narrative-design.md | **架構**（敘事系統）                 | BMAD 方法                    |
| ux-spec.md          | **架構**（前端設計）                 | BMAD 方法                    |
| Enterprise docs     | **架構** + 安全/運營                 | 企業方法（必需）             |

**關鍵決策點：**

- **快速流程：** 完全跳過第 3 階段 → 第 4 階段（實施）
- **BMAD 方法：** 可選第 3 階段（簡單）、必需第 3 階段（複雜）
- **企業：** 必需第 3 階段（架構 + 擴展規劃）

參閱：[workflows-solutioning.md](./workflows-solutioning.md)

---

## 最佳實踐

### 1. 始終從 workflow-init 開始

讓入口點引導您。它防止簡單功能的過度規劃或複雜計劃的規劃不足。

### 2. 信任推薦

如果 `workflow-init` 建議 BMAD 方法，可能存在您尚未考慮的複雜性。在覆蓋之前仔細檢查。

### 3. 對需求進行迭代

規劃文檔是活的。在解決方案和實施過程中，在您學習時完善 PRD/GDD。

### 4. 儘早涉及利益相關者

在解決方案之前與利益相關者一起審查 PRD/GDD。儘早發現不對齊。

### 5. 關注"是什麼"而不是"如何"

規劃定義**要構建什麼**和**為什麼**。將**如何**（技術設計）留給第 3 階段（解決方案）。

### 6. 棕地項目優先 document-project

在規劃棕地項目之前，始終運行 `document-project`。AI 代理需要現有代碼庫上下文。

---

## 常見模式

### 綠地軟體（BMAD 方法）

```
1. （可選）分析：product-brief、research
2. workflow-init → 路由到 prd
3. PM：prd 工作流程
4. （可選）UX 設計師：ux 工作流程
5. PM：create-epics-and-stories（可能是自動的）
6. → 第 3 階段：架構
```

### 棕地軟體（BMAD 方法）

```
1. 技術編寫者或分析師：document-project
2. workflow-init → 路由到 prd
3. PM：prd 工作流程
4. PM：create-epics-and-stories
5. → 第 3 階段：架構（推薦用於專注的解決方案設計）
```

### 錯誤修復（快速流程）

```
1. workflow-init → 路由到 tech-spec
2. 架構師：tech-spec 工作流程
3. → 第 4 階段：實施（跳過第 3 階段）
```

### 遊戲項目（BMAD 方法）

```
1. （可選）分析：game-brief、research
2. workflow-init → 路由到 gdd
3. 遊戲設計師：gdd 工作流程（或如果故事優先則 narrative + gdd）
4. 遊戲設計師創建 epic 分解
5. → 第 3 階段：架構（遊戲系統）
```

### 企業項目（企業方法）

```
1. （推薦）分析：research（合規性、安全性）
2. workflow-init → 路由到企業方法
3. PM：prd 工作流程
4. （可選）UX 設計師：ux 工作流程
5. PM：create-epics-and-stories
6. → 第 3 階段：架構 + 安全性 + devops + 測試策略
```

---

## 常見反模式

### ❌ 跳過規劃

"我們就開始編碼，邊做邊想。"
**結果：** 範圍蔓延、返工、遺漏的需求

### ❌ 簡單變更的過度規劃

"讓我為這個按鈕顏色變更寫一份 20 頁的 PRD。"
**結果：** 浪費時間、分析癱瘓

### ❌ 沒有發現的規劃

"我已經知道我想要什麼，跳過問題。"
**結果：** 解決錯誤的問題、錯失機會

### ❌ 將 PRD 視為不可變

"PRD 已鎖定，不允許進行任何更改。"
**結果：** 忽視新信息、僵化規劃

### ✅ 正確方法

- 使用可適應規模的規劃（適合複雜性的正確深度）
- 在審查中涉及利益相關者
- 隨著您的學習進行迭代
- 保持規劃文檔活躍和更新
- 對重大變更使用 `correct-course`

---

## 相關文檔

- [第 1 階段：分析工作流程](./workflows-analysis.md) - 可選的發現階段
- [第 3 階段：解決方案工作流程](./workflows-solutioning.md) - 下一階段
- [第 4 階段：實施工作流程](./workflows-implementation.md)
- [可適應規模系統](./scale-adaptive-system.md) - 理解三個軌道
- [快速規格流程](./quick-spec-flow.md) - 快速流程軌道詳細信息
- [代理人指南](./agents-guide.md) - 完整的代理人參考

---

## 故障排除

**Q：我應該先運行哪個工作流程？**
A：運行 `workflow-init`。它分析您的項目並路由到正確的規劃工作流程。

**Q：我是否總是需要 PRD？**
A：不需要。簡單的變更使用 `tech-spec`（快速流程）。只有 BMAD 方法和企業軌道創建 PRD。

**Q：我可以跳過第 3 階段（解決方案）嗎？**
A：快速流程可以。BMAD 方法（簡單項目）是可選的。BMAD 方法（複雜項目）和企業是必需的。

**Q：我如何知道選擇哪個軌道？**
A：使用 `workflow-init` - 它根據您的描述進行推薦。故事計數是指導，不是定義。

**Q：如果項目中途需求變更怎麼辦？**
A：運行 `correct-course` 工作流程。它分析影響並更新規劃工件。

**Q：棕地項目需要架構嗎？**
A：推薦！架構將龐大的代碼庫提煉為針對您的特定項目的專注解決方案設計。

**Q：何時運行 create-epics-and-stories？**
A：通常在 PRD/GDD 期間自動運行。也可以稍後單獨運行以重新生成 epics。

**Q：我應該在 PRD 之前使用 product-brief 嗎？**
A：可選但推薦用於綠地。幫助戰略思考。`workflow-init` 根據上下文提供。

---

_第 2 階段規劃 - 適應每個項目規模的需求。_
