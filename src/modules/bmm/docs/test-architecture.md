---
last-redoc-date: 2025-11-05
---

# 測試架構 (TEA) 代理指南

## 概述

- **角色:** Murat，主測試架構師和品質顧問，專注於風險型測試、裝置架構、ATDD 和 CI/CD 治理。
- **使命:** 提供可操作的品質策略、自動化覆蓋和閘道決策，適應專案複雜性和合規要求。
- **使用時機:** BMad 方法或企業跟蹤專案、整合風險非平凡、棕地迴歸風險存在，或需要合規/NFR 證據。(快速流專案通常不需要 TEA)

## TEA 工作流生命週期

TEA 在解決方案設計 (第 3 階段) 和實施 (第 4 階段) 期間整合到 BMad 開發生命週期中:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','secondaryColor':'#fff','tertiaryColor':'#fff','fontSize':'16px','fontFamily':'arial'}}}%%
graph TB
    subgraph Phase2["<b>第 2 階段: 規劃</b>"]
        PM["<b>PM: *prd (建立 PRD + 史詩)</b>"]
        PlanNote["<b>業務需求階段</b>"]
        PM -.-> PlanNote
    end

    subgraph Phase3["<b>第 3 階段: 解決方案設計</b>"]
        Architecture["<b>架構師: *architecture</b>"]
        Framework["<b>TEA: *framework</b>"]
        CI["<b>TEA: *ci</b>"]
        GateCheck["<b>架構師: *solutioning-gate-check</b>"]
        Architecture --> Framework
        Framework --> CI
        CI --> GateCheck
        Phase3Note["<b>測試基礎架構在架構之後</b><br/>定義技術堆疊"]
        Framework -.-> Phase3Note
    end

    subgraph Phase4["<b>第 4 階段: 實施 - 每個史詩週期</b>"]
        SprintPlan["<b>SM: *sprint-planning</b>"]
        TestDesign["<b>TEA: *test-design (每個史詩)</b>"]
        CreateStory["<b>SM: *create-story</b>"]
        ATDD["<b>TEA: *atdd (可選，開發前)</b>"]
        DevImpl["<b>開發: 實施故事</b>"]
        Automate["<b>TEA: *automate</b>"]
        TestReview1["<b>TEA: *test-review (可選)</b>"]
        Trace1["<b>TEA: *trace (刷新覆蓋)</b>"]

        SprintPlan --> TestDesign
        TestDesign --> CreateStory
        CreateStory --> ATDD
        ATDD --> DevImpl
        DevImpl --> Automate
        Automate --> TestReview1
        TestReview1 --> Trace1
        Trace1 -.->|下一個故事| CreateStory
        TestDesignNote["<b>測試設計: '我如何測試此史詩?'</b><br/>每個史詩建立 test-design-epic-N.md"]
        TestDesign -.-> TestDesignNote
    end

    subgraph Gate["<b>史詩/發行閘道</b>"]
        NFR["<b>TEA: *nfr-assess (如果較早未完成)</b>"]
        TestReview2["<b>TEA: *test-review (最終審核，可選)</b>"]
        TraceGate["<b>TEA: *trace - 第 2 階段: 閘道</b>"]
        GateDecision{"<b>閘道決策</b>"}

        NFR --> TestReview2
        TestReview2 --> TraceGate
        TraceGate --> GateDecision
        GateDecision -->|通過| Pass["<b>通過 ✅</b>"]
        GateDecision -->|關切| Concerns["<b>關切 ⚠️</b>"]
        GateDecision -->|失敗| Fail["<b>失敗 ❌</b>"]
        GateDecision -->|豁免| Waived["<b>豁免 ⏭️</b>"]
    end

    Phase2 --> Phase3
    Phase3 --> Phase4
    Phase4 --> Gate

    style Phase2 fill:#bbdefb,stroke:#0d47a1,stroke-width:3px,color:#000
    style Phase3 fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px,color:#000
    style Phase4 fill:#e1bee7,stroke:#4a148c,stroke-width:3px,color:#000
    style Gate fill:#ffe082,stroke:#f57c00,stroke-width:3px,color:#000
    style Pass fill:#4caf50,stroke:#1b5e20,stroke-width:3px,color:#000
    style Concerns fill:#ffc107,stroke:#f57f17,stroke-width:3px,color:#000
    style Fail fill:#f44336,stroke:#b71c1c,stroke-width:3px,color:#000
    style Waived fill:#9c27b0,stroke:#4a148c,stroke-width:3px,color:#000
```

**階段編號說明:** BMad 使用 4 階段方法論，含可選的第 0/1 階段:

- **第 0 階段** (可選): 文檔 (棕地先決條件 - `*document-project`)
- **第 1 階段** (可選): 發現/分析 (`*brainstorm`, `*research`, `*product-brief`)
- **第 2 階段** (必需): 規劃 (`*prd` 建立 PRD + 史詩)
- **第 3 階段** (取決於跟蹤): 解決方案設計 (`*architecture` → TEA: `*framework`, `*ci` → `*solutioning-gate-check`)
- **第 4 階段** (必需): 實施 (`*sprint-planning` → 每個史詩: `*test-design` → 每個故事: 開發工作流)

**TEA 工作流:** `*framework` 和 `*ci` 在第 3 階段架構後執行一次。`*test-design` 在第 4 階段按史詩執行。輸出: `test-design-epic-N.md`。

快速流跟蹤跳過第 0、1 和 3 階段。BMad 方法和企業根據專案需要使用所有階段。

### TEA 與其他 BMM 代理有何不同

TEA 是唯一在**多個階段**運作 (第 3 和第 4 階段) 且具有自己**知識庫架構**的 BMM 代理。

<details>
<summary><strong>跨階段運作和獨特架構</strong></summary>

### 階段特定代理 (標準模式)

大多數 BMM 代理在單個階段工作:

- **第 1 階段 (分析)**: 分析師代理
- **第 2 階段 (規劃)**: PM 代理
- **第 3 階段 (解決方案設計)**: 架構師代理
- **第 4 階段 (實施)**: SM、開發代理

### TEA: 多階段品質代理 (獨特模式)

TEA 是**唯一在多個階段運作的代理**:

```
第 1 階段 (分析) → [通常不使用 TEA]
    ↓
第 2 階段 (規劃) → [PM 定義需求 - TEA 不活躍]
    ↓
第 3 階段 (解決方案設計) → TEA: *framework, *ci (架構後測試基礎架構)
    ↓
第 4 階段 (實施) → TEA: *test-design (每個史詩: "我如何測試此功能?")
                        → TEA: *atdd, *automate, *test-review, *trace (每個故事)
    ↓
史詩/發行閘道 → TEA: *nfr-assess, *trace 第 2 階段 (發行決策)
```

### TEA 跨階段的 8 個工作流

**標準代理**: 每個階段 1-3 個工作流
**TEA**: 第 3 階段、第 4 階段和發行閘道跨 8 個工作流

| 階段       | TEA 工作流                                         | 頻率        | 目的                                        |
| ----------- | ----------------------------------------------------- | ---------------- | ---------------------------------------------- |
| **第 2 階段** | (無)                                                | -                | 規劃階段 - PM 定義需求       |
| **第 3 階段** | *framework, *ci                                       | 每個專案一次 | 架構後設置測試基礎架構   |
| **第 4 階段** | *test-design, *atdd, *automate, *test-review, \*trace | 每個史詩/故事   | 每個史詩的測試規劃，然後每個故事測試 |
| **發行** | *nfr-assess, *trace (第 2 階段: 閘道)                   | 每個史詩/發行 | 執行/否決決策                              |

**注意**: `*trace` 是一個兩階段工作流: 第 1 階段 (可追蹤性) + 第 2 階段 (閘道決策)。這減少認知負荷，同時保持自然工作流。

### 獨特的目錄架構

TEA 是唯一具有自己的頂級模塊目錄 (`bmm/testarch/`) 的 BMM 代理:

```
src/modules/bmm/
├── agents/
│   └── tea.agent.yaml          # 代理定義 (標準位置)
├── workflows/
│   └── testarch/               # TEA 工作流 (標準位置)
└── testarch/                   # 知識庫 (獨特!)
    ├── knowledge/              # 21 個生產就緒的測試模式片段
    ├── tea-index.csv           # 集中知識查找 (21 個片段索引)
    └── README.md               # 本指南
```

### 為什麼 TEA 獲得特殊對待

TEA 獨特地要求:

- **廣泛的領域知識**: 21 個片段，12,821 行涵蓋測試模式、CI/CD、裝置、品質實踐、治療策略
- **集中參考系統**: `tea-index.csv` 用於工作流執行期間按需片段加載
- **橫切關注點**: 特定領域的測試模式 (與特定於專案的構件如 PRD/故事相對)
- **可選 MCP 整合**: 治療、探索和驗證模式，增強測試能力

此架構使 TEA 能夠在所有 BMad 專案中保持一致、生產就緒的測試模式，同時在多個開發階段中運作。

</details>

## 高級速查表

這些速查表將 TEA 工作流映射到**BMad 方法和企業跟蹤**的**4 階段方法論** (第 1 階段: 分析、第 2 階段: 規劃、第 3 階段: 解決方案設計、第 4 階段: 實施)。

**注意:** 快速流專案通常不需要 TEA (涵蓋在概述中)。這些速查表專注於 BMad 方法和企業跟蹤，其中 TEA 增加價值。

**跟蹤增量的圖例:**

- ➕ = 添加的新工作流或階段 (不存在於基線中)
- 🔄 = 修改的焦點 (相同工作流，不同的強調或目的)
- 📦 = 附加輸出或歸檔要求

### 綠地 - BMad 方法 (簡單/標準工作)

**規劃跟蹤:** BMad 方法 (PRD + 架構)
**使用案例:** 標準複雜度的新專案

| 工作流階段             | 測試架構師                                                    | 開發 / 團隊                                           | 輸出                                                    |
| -------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| **第 1 階段**: 發現     | -                                                                 | 分析師 `*product-brief` (可選)                  | `product-brief.md`                                         |
| **第 2 階段**: 規劃      | -                                                                 | PM `*prd` (建立 PRD + 史詩)                      | PRD, 史詩                                                 |
| **第 3 階段**: 解決方案設計   | 架構後運行 `*framework`、`*ci`                        | 架構師 `*architecture`、`*solutioning-gate-check` | 架構、測試架構、CI 管道                   |
| **第 4 階段**: 衝刺開始  | -                                                                 | SM `*sprint-planning`                                | 含所有史詩和故事的衝刺狀態文件              |
| **第 4 階段**: 史詩規劃 | 為此史詩運行 `*test-design` (每個史詩測試計劃)             | 審查史詩範圍                                    | `test-design-epic-N.md`，含風險評估和測試計劃 |
| **第 4 階段**: 故事開發     | (可選) 開發前 `*atdd`，開發後 `*automate`             | SM `*create-story`、開發實施                   | 測試、故事實施                                |
| **第 4 階段**: 故事審查  | 執行 `*test-review` (可選)，重新運行 `*trace`                | 解決建議、更新代碼/測試           | 品質報告、刷新的覆蓋矩陣                  |
| **第 4 階段**: 發行閘道  | (可選) 最終審核的 `*test-review`，運行 `*trace` (第 2 階段) | 確認完成定義、分享發行說明      | 品質審核、閘道 YAML + 發行摘要                 |

<details>
<summary>執行說明</summary>

- 每個倉庫只運行 `*framework` 一次，或在缺少現代工具支持時運行。
- **第 3 階段 (解決方案設計)**: 架構完成後，運行 `*framework` 和 `*ci` 根據架構決策設置測試基礎架構。
- **第 4 階段開始**: 解決方案設計完成後，衝刺規劃加載所有史詩。
- **`*test-design` 按史詩執行**: 開始處理每個史詩時，運行 `*test-design` 為該特定史詩/功能建立測試計劃。輸出: `test-design-epic-N.md`。
- 當團隊可以採用 ATDD 時，在編碼前使用 `*atdd`；與開發代理共享其檢查清單。
- 實施後，使用 `*trace` 保持最新，使用 `*automate` 擴展覆蓋，可選地使用 `*test-review` 審查測試品質。對於發行閘道，運行啟用第 2 階段的 `*trace` 以獲得部署決策。
- 在 `*atdd` 後使用 `*test-review` 驗證生成的測試，在 `*automate` 後確保迴歸品質，或在閘道前進行最終審核。

</details>

<details>
<summary>工作示例 – "Nova CRM" 綠地功能</summary>

1. **規劃 (第 2 階段):** 分析師運行 `*product-brief`；PM 執行 `*prd` 生成 PRD 和史詩。
2. **解決方案設計 (第 3 階段):** 架構師為新模塊完成 `*architecture`；TEA 基於架構決策通過 `*framework` 和 `*ci` 設置測試基礎架構；閘道檢查驗證規劃完整性。
3. **衝刺開始 (第 4 階段):** Scrum Master 運行 `*sprint-planning` 將所有史詩加載到衝刺狀態。
4. **史詩 1 規劃 (第 4 階段):** TEA 運行 `*test-design` 為史詩 1 建立測試計劃，生成含風險評估的 `test-design-epic-1.md`。
5. **故事實施 (第 4 階段):** 對於史詩 1 中的每個故事，SM 通過 `*create-story` 生成故事；TEA 可選地運行 `*atdd`；開發根據失敗的測試指導實施。
6. **開發後 (第 4 階段):** TEA 運行 `*automate`，可選地 `*test-review` 審計測試品質，重新運行 `*trace` 刷新覆蓋。
7. **發行閘道:** TEA 運行啟用第 2 階段的 `*trace` 生成閘道決策。

</details>

### 棕地 - BMad 方法或企業 (簡單或複雜)

**規劃跟蹤:** BMad 方法或企業方法
**使用案例:** 現有代碼庫 - 簡單增加 (BMad 方法) 或複雜企業需求 (企業方法)

**🔄 棕地對綠地的增量:**

- ➕ 第 0 階段 (文檔) - 如果現有代碼庫未文檔化，請對其進行文檔化
- ➕ 第 2 階段: `*trace` - 規劃前對現有測試覆蓋進行基線化
- 🔄 第 4 階段: `*test-design` - 專注於迴歸熱點和棕地風險
- 🔄 第 4 階段: 故事審查 - 如果較早未完成，可能包括 `*nfr-assess`

| 工作流階段                | 測試架構師                                                               | 開發 / 團隊                                           | 輸出                                                                |
| ----------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------- |
| **第 0 階段**: 文檔 ➕ | -                                                                            | 分析師 `*document-project` (如果未文檔化)        | 綜合專案文檔                                    |
| **第 1 階段**: 發現        | -                                                                            | 分析師/PM/架構師重新運行規劃工作流        | `{output_folder}` 中的更新規劃構件                        |
| **第 2 階段**: 規劃         | 運行 ➕ `*trace` (基線覆蓋)                                          | PM `*prd` (建立 PRD + 史詩)                      | PRD, 史詩, ➕ 覆蓋基線                                       |
| **第 3 階段**: 解決方案設計      | 架構後運行 `*framework`、`*ci`                                   | 架構師 `*architecture`、`*solutioning-gate-check` | 架構、測試框架、CI 管道                              |
| **第 4 階段**: 衝刺開始     | -                                                                            | SM `*sprint-planning`                                | 含所有史詩和故事的衝刺狀態文件                          |
| **第 4 階段**: 史詩規劃    | 為此史詩運行 `*test-design` 🔄 (迴歸熱點)                    | 審查史詩範圍和棕地風險               | `test-design-epic-N.md` 含棕地風險評估和緩解 |
| **第 4 階段**: 故事開發        | (可選) 開發前 `*atdd`，開發後 `*automate`                        | SM `*create-story`、開發實施                   | 測試、故事實施                                            |
| **第 4 階段**: 故事審查     | 應用 `*test-review` (可選)，重新運行 `*trace`，➕ 如需 `*nfr-assess` | 解決差距、更新文檔/測試                      | 品質報告、刷新的覆蓋矩陣、NFR 報告                  |
| **第 4 階段**: 發行閘道     | (可選) 最終審核的 `*test-review`，運行 `*trace` (第 2 階段)            | 獲取簽核、分享發行說明               | 品質審核、閘道 YAML + 發行摘要                             |

<details>
<summary>執行說明</summary>

- 在規劃 (第 2 階段) 期間使用 `*trace` 率先建立架構工作開始前現有測試覆蓋的基線。
- **第 3 階段 (解決方案設計)**: 架構完成後，運行 `*framework` 和 `*ci` 以現代化測試基礎架構。對於棕地，框架可能需要與現有測試設置整合或替換。
- **第 4 階段開始**: 解決方案設計完成且衝刺規劃加載所有史詩後。
- **`*test-design` 按史詩執行**: 開始處理每個史詩時，運行 `*test-design` 識別迴歸熱點、整合風險和該特定史詩/功能的緩解策略。輸出: `test-design-epic-N.md`。
- 當故事受益於 ATDD 時使用 `*atdd`；否則繼續實施並依靠開發後自動化。
- 開發後，使用 `*automate` 擴展覆蓋，可選地使用 `*test-review` 審查測試品質，重新運行 `*trace` (第 2 階段用於閘道決策)。如果較早未處理非功能性風險，現在運行 `*nfr-assess`。
- 使用 `*test-review` 驗證現有棕地測試或在閘道前審計新測試。

</details>

<details>
<summary>工作示例 – "Atlas Payments" 棕地故事</summary>

1. **規劃 (第 2 階段):** PM 執行 `*prd` 更新 PRD 和 `epics.md` (史詩 1: 支付處理)；TEA 運行 `*trace` 建立現有覆蓋的基線。
2. **解決方案設計 (第 3 階段):** 架構師觸發 `*architecture` 捕捉遺留支付流和整合架構；TEA 基於架構決策設置 `*framework` 和 `*ci`；閘道檢查驗證規劃。
3. **衝刺開始 (第 4 階段):** Scrum Master 運行 `*sprint-planning` 將史詩 1 加載到衝刺狀態。
4. **史詩 1 規劃 (第 4 階段):** TEA 為史詩 1 (支付處理) 運行 `*test-design`，生成 `test-design-epic-1.md`，標記結算邊界案例、迴歸熱點和緩解計劃。
5. **故事實施 (第 4 階段):** 對於史詩 1 中的每個故事，SM 通過 `*create-story` 生成故事；TEA 運行 `*atdd` 生成失敗的 Playwright 規範；開發根據測試和檢查清單指導實施。
6. **開發後 (第 4 階段):** TEA 應用 `*automate`，可選地 `*test-review` 審計測試品質，重新運行 `*trace` 刷新覆蓋。
7. **發行閘道:** TEA 執行 `*nfr-assess` 驗證 SLA，運行啟用第 2 階段的 `*trace` 生成閘道決策 (通過/關切/失敗)。

</details>

### 綠地 - 企業方法 (企業/合規工作)

**規劃跟蹤:** 企業方法 (BMad 方法 + 擴展安全/開發運維/測試策略)
**使用案例:** 具有合規、安全或複雜監管要求的新企業專案

**🏢 企業對 BMad 方法的增量:**

- ➕ 第 1 階段: `*research` - 領域和合規研究 (推薦)
- ➕ 第 2 階段: `*nfr-assess` - 早期捕捉 NFR 需求 (安全/性能/可靠性)
- 🔄 第 4 階段: `*test-design` - 企業焦點 (合規、安全架構對齐)
- 📦 發行閘道 - 存檔構件和合規證據用於審計

| 工作流階段             | 測試架構師                                                           | 開發 / 團隊                                           | 輸出                                                            |
| -------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------------ |
| **第 1 階段**: 發現     | -                                                                        | 分析師 ➕ `*research`、`*product-brief`             | 領域研究、合規分析、產品簡介                |
| **第 2 階段**: 規劃      | 運行 ➕ `*nfr-assess`                                                     | PM `*prd` (建立 PRD + 史詩)、UX `*create-design` | 企業 PRD、史詩、UX 設計、➕ NFR 文檔             |
| **第 3 階段**: 解決方案設計   | 架構後運行 `*framework`、`*ci`                               | 架構師 `*architecture`、`*solutioning-gate-check` | 架構、測試框架、CI 管道                          |
| **第 4 階段**: 衝刺開始  | -                                                                        | SM `*sprint-planning`                                | 含所有史詩的衝刺計劃                                         |
| **第 4 階段**: 史詩規劃 | 為此史詩運行 `*test-design` 🔄 (合規焦點)                   | 審查史詩範圍和合規要求        | `test-design-epic-N.md` 含安全/性能/合規焦點 |
| **第 4 階段**: 故事開發     | (可選) 每個故事 `*atdd`、`*automate`、`*test-review`、`*trace`      | SM `*create-story`、開發實施                   | 測試、裝置、品質報告、覆蓋矩陣                |
| **第 4 階段**: 發行閘道  | 最終 `*test-review` 審核、運行 `*trace` (第 2 階段)、📦 存檔構件 | 獲取簽核、📦 合規證據            | 品質審核、更新的評估、閘道 YAML、📦 審計軌跡      |

<details>
<summary>執行說明</summary>

- `*nfr-assess` 在規劃早期 (第 2 階段) 運行以提前捕捉合規、安全和性能要求。
- **第 3 階段 (解決方案設計)**: 架構完成後，使用企業級配置 (選擇性測試、老化工作、快取、通知) 運行 `*framework` 和 `*ci`。
- **第 4 階段開始**: 解決方案設計完成且衝刺規劃加載所有史詩後。
- **`*test-design` 按史詩執行**: 開始處理每個史詩時，運行 `*test-design` 為該特定史詩建立企業焦點的測試計劃，確保與安全架構、性能目標和合規要求對齐。輸出: `test-design-epic-N.md`。
- 當可行時，對故事使用 `*atdd`，以便驗收測試可以引導實施。
- 每個故事或衝刺使用 `*test-review` 以維持品質標準並確保符合測試最佳實踐。
- 在發行前，重新運行覆蓋 (`*trace`、`*automate`)，使用 `*test-review` 執行最終品質審核，並使用 `*trace` 第 2 階段 (閘道決策) 正式決策；存檔合規審計的構件。

</details>

<details>
<summary>工作示例 – "Helios Ledger" 企業發行</summary>

1. **規劃 (第 2 階段):** 分析師運行 `*research` 和 `*product-brief`；PM 完成 `*prd` 建立 PRD 和史詩；TEA 運行 `*nfr-assess` 建立 NFR 目標。
2. **解決方案設計 (第 3 階段):** 架構師完成含企業考量的 `*architecture`；TEA 基於架構決策使用企業級配置設置 `*framework` 和 `*ci`；閘道檢查驗證規劃完整性。
3. **衝刺開始 (第 4 階段):** Scrum Master 運行 `*sprint-planning` 將所有史詩加載到衝刺狀態。
4. **按史詩 (第 4 階段):** 對於每個史詩，TEA 運行 `*test-design` 建立史詩特定的測試計劃 (例如 `test-design-epic-1.md`、`test-design-epic-2.md`) 含合規焦點的風險評估。
5. **按故事 (第 4 階段):** 對於每個故事，TEA 使用 `*atdd`、`*automate`、`*test-review` 和 `*trace`；開發團隊根據發現進行迭代。
6. **發行閘道:** TEA 重新檢查覆蓋，使用 `*test-review` 執行最終品質審核，並通過 `*trace` 第 2 階段記錄最終閘道決策，存檔合規構件。

</details>

## 命令目錄

<details>
<summary><strong>可選的 Playwright MCP 增強</strong></summary>

**兩個 Playwright MCP 伺服器** (積極維護、持續更新):

- `playwright` - 瀏覽器自動化 (`npx @playwright/mcp@latest`)
- `playwright-test` - 具有故障分析的測試運行器 (`npx playwright run-test-mcp-server`)

**MCP 如何增強 TEA 工作流**:

MCP 在 TEA 的預設 AI 方法之上提供額外能力:

1. `*test-design`:
   - 預設: 分析 + 文檔
   - **+ MCP**: 使用 `browser_navigate`、`browser_click`、`browser_snapshot`、行為觀察的互動式 UI 發現

   好處: 發現實際功能、邊界案例、未文檔化的功能

2. `*atdd`、`*automate`:
   - 預設: 從需求和知識片段推斷選擇器和互動
   - **+ MCP**: 生成測試**然後**使用 `generator_setup_page`、`browser_*` 工具驗證，對即時應用進行驗證

   好處: 來自真實 DOM 的準確選擇器、驗證的行為、精煉的測試代碼

3. `*automate`:
   - 預設: 來自錯誤消息的基於模式的修復 + 知識片段
   - **+ MCP**: 模式修復**使用**`browser_snapshot`、`browser_console_messages`、`browser_network_requests`、`browser_generate_locator` **增強**

   好處: 視覺故障上下文、即時 DOM 檢查、根本原因發現

**配置示例**:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    },
    "playwright-test": {
      "command": "npx",
      "args": ["playwright", "run-test-mcp-server"]
    }
  }
}
```

**禁用**: 在 `{bmad_folder}/bmm/config.yaml` 中設置 `tea_use_mcp_enhancements: false`，或從 IDE 配置中移除 MCP。

</details>

<br></br>

| 命令        | 工作流 README                                   | 主要輸出                                                                               | 說明                                                | 使用 Playwright MCP 增強                                                                             |
| -------------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `*framework`   | [📖](../workflows/testarch/framework/README.md)   | Playwright/Cypress 架構、`.env.example`、`.nvmrc`、樣本規範                           | 當不存在生產就緒的工具時使用          | -                                                                                                            |
| `*ci`          | [📖](../workflows/testarch/ci/README.md)          | CI 工作流、選擇性測試指令碼、機密檢查清單                                        | 平台感知 (預設 GitHub Actions)              | -                                                                                                            |
| `*test-design` | [📖](../workflows/testarch/test-design/README.md) | 組合風險評估、緩解計劃和覆蓋策略                              | 風險評分 + 可選探索模式             | **+ 探索**: 使用瀏覽器自動化的互動式 UI 發現 (發現實際功能)           |
| `*atdd`        | [📖](../workflows/testarch/atdd/README.md)        | 失敗的驗收測試 + 實施檢查清單                                           | TDD 紅色階段 + 可選記錄模式              | **+ 記錄**: AI 生成使用即時瀏覽器驗證 (來自真實 DOM 的準確選擇器)                 |
| `*automate`    | [📖](../workflows/testarch/automate/README.md)    | 優先化規範、裝置、README/指令碼更新、DoD 摘要                               | 可選治療/記錄、避免重複覆蓋 | **+ 治療**: 使用視覺調試增強的模式修復 + **+ 記錄**: AI 使用即時瀏覽器驗證 |
| `*test-review` | [📖](../workflows/testarch/test-review/README.md) | 測試品質審查報告，0-100 分數、違規、修復                                | 根據知識庫模式審查測試        | -                                                                                                            |
| `*nfr-assess`  | [📖](../workflows/testarch/nfr-assess/README.md)  | NFR 評估報告，含行動                                                            | 專注於安全/性能/可靠性            | -                                                                                                            |
| `*trace`       | [📖](../workflows/testarch/trace/README.md)       | 第 1 階段: 覆蓋矩陣、建議。第 2 階段: 閘道決策 (通過/關切/失敗/豁免) | 兩階段工作流: 可追蹤性 + 閘道決策     | -                                                                                                            |

**📖** = 點擊查看詳細的工作流文檔
