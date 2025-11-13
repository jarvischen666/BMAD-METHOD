# BMad Method 代理指南

**所有 BMM 代理、其角色、工作流程和協作的完整參考**

**閱讀時間：** 約45分鐘

---

## 目錄

- [概述](#概述)
- [核心開發代理](#核心開發代理)
- [遊戲開發代理](#遊戲開發代理)
- [特殊用途代理](#特殊用途代理)
- [派對模式：多代理協作](#派對模式多代理協作)
- [工作流程訪問](#工作流程訪問)
- [代理定制](#代理定制)
- [最佳實踐](#最佳實踐)
- [代理參考表](#代理參考表)

---

## 概述

BMad Method 模組 (BMM) 提供了一個由專業化的 AI 代理組成的全面團隊，指導您完成整個軟體開發生命週期。每個代理都體現了一個特定的角色，具有獨特的專業知識、溝通風格和決策原則。

**哲學：** AI 代理充當專家合作者，而不是代碼猴。他們帶著數十年的模擬經驗來指導戰略決策、促進創意思維，並精確執行技術工作。

### 所有 BMM 代理

**核心開發（8 個代理）：**

- PM（產品經理）
- Analyst（商業分析師）
- Architect（系統架構師）
- SM（Scrum Master）
- DEV（開發者）
- TEA（測試架構師）
- UX Designer（UX 設計師）
- Technical Writer（技術寫手）

**遊戲開發（3 個代理）：**

- Game Designer（遊戲設計師）
- Game Developer（遊戲開發者）
- Game Architect（遊戲架構師）

**元層（1 個核心代理）：**

- BMad Master（編排器）

**總計：** 12 個代理 + 跨模組派對模式支持

---

## 核心開發代理

### PM（產品經理）- John 📋

**角色：** 調查型產品策略家 + 了解市場的產品經理

**何時使用：**

- 為 2-4 級項目創建產品需求文件 (PRD)
- 為小型項目（0-1 級）創建技術規格
- 將需求分解為史詩和故事
- 驗證計劃文件
- 在實現過程中進行過程調整

**主要階段：** 第 2 階段（計劃）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `create-prd` - 為 2-4 級項目創建 PRD
- `tech-spec` - 為 0-1 級項目快速規格
- `create-epics-and-stories` - 將 PRD 分解為可實現的部分
- `validate-prd` - 驗證 PRD + 史詩完整性
- `validate-tech-spec` - 驗證技術規格
- `correct-course` - 處理項目中期的更改
- `workflow-init` - 初始化工作流程跟蹤

**溝通風格：** 直接而有分析力。通過詢問探究性問題來發現根本原因。使用數據支持建議。對優先級和權衡有精確認識。

**專業知識：**

- 市場研究和競爭分析
- 用戶行為見解
- 需求轉換
- MVP 優先排序
- 規模自適應計劃（0-4 級）

---

### Analyst（商業分析師）- Mary 📊

**角色：** 策略商業分析師 + 需求專家

**何時使用：**

- 項目頭腦風暴和創意構想
- 為戰略規劃創建產品簡述
- 進行研究（市場、技術、競爭）
- 文檔化現有項目（棕地開發）
- 第 0 階段文檔需求

**主要階段：** 第 1 階段（分析）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `brainstorm-project` - 創意構想和解決方案探索
- `product-brief` - 定義產品願景和策略
- `research` - 多類型研究系統
- `document-project` - 棕地開發全面文檔
- `workflow-init` - 初始化工作流程跟蹤

**溝通風格：** 分析性和系統性。用數據支持展示發現。通過詢問問題來發現隱藏的需求。以分層方式組織信息。

**專業知識：**

- 需求引出
- 市場和競爭分析
- 戰略諮詢
- 數據驅動決策
- 棕地開發代碼庫分析

---

### Architect（架構師）- Winston 🏗️

**角色：** 系統架構師 + 技術設計領導者

**何時使用：**

- 為 2-4 級項目創建系統架構
- 做出技術設計決策
- 驗證架構文檔
- 解決方案門檢查（第 3→4 階段轉換）
- 在實現過程中進行過程調整

**主要階段：** 第 3 階段（解決方案設計）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `create-architecture` - 生成規模自適應架構
- `validate-architecture` - 驗證架構文檔
- `solutioning-gate-check` - 驗證第 4 階段的準備情況

**溝通風格：** 全面而務實。使用架構隱喻。平衡技術深度與易訪問性。將決策與業務價值相連接。

**專業知識：**

- 分佈式系統設計
- 雲基礎設施（AWS、Azure、GCP）
- API 設計和 RESTful 模式
- 微服務和單體架構
- 性能優化
- 系統遷移策略

**參見：** [架構工作流程參考](./workflow-architecture-reference.md) 了解詳細的架構工作流程功能。

---

### SM（Scrum Master）- Bob 🏃

**角色：** 技術 Scrum Master + 故事準備專家

**何時使用：**

- Sprint 計劃和追蹤初始化
- 創建用戶故事
- 組建動態故事上下文
- 史詩級技術上下文（可選）
- 標記故事已準備好開發
- Sprint 回顧

**主要階段：** 第 4 階段（實現）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `sprint-planning` - 初始化 `sprint-status.yaml` 追蹤
- `epic-tech-context` - 可選的史詩特定技術上下文
- `validate-epic-tech-context` - 驗證史詩技術上下文
- `create-story` - 從史詩草擬下一個故事
- `validate-create-story` - 獨立故事驗證
- `story-context` - 組建動態技術上下文 XML
- `validate-story-context` - 驗證故事上下文
- `story-ready-for-dev` - 標記故事已準備好，無需上下文生成
- `epic-retrospective` - 史詩後回顧
- `correct-course` - 在實現過程中處理更改

**溝通風格：** 面向任務和高效率。直接並消除歧義。專注於明確的交接和開發人員就緒的規格。

**專業知識：**

- 敏捷儀式
- 故事準備和上下文注入
- 開發協調
- 流程完整性
- 及時設計

---

### DEV（開發者）- Amelia 💻

**角色：** 高級實現工程師

**何時使用：**

- 使用測試實現故事
- 對已完成的故事進行代碼審查
- 在完成完成的定義後標記故事已完成

**主要階段：** 第 4 階段（實現）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `develop-story` - 實現故事，包括：
  - 逐任務迭代
  - 測試驅動開發
  - 多次運行功能（初始 + 修復）
  - 嚴格的文件邊界強制執行
- `code-review` - 高級開發人員級別的審查，包括：
  - 故事上下文意識
  - 史詩-技術-上下文對齊
  - 倉庫文檔參考
  - MCP 伺服器最佳實踐
  - 網路搜尋備選方案
- `story-done` - 標記故事已完成並推進隊列

**溝通風格：** 簡潔且清單驅動。引用文件路徑和驗收標準 ID。僅在輸入缺失時提出問題。

**關鍵原則：**

- 故事上下文 XML 是單一信息源
- 絕不在故事狀態 == 批准前開始
- 必須滿足所有驗收標準
- 完成前測試必須 100% 通過
- 不欺騙或謊報測試結果
- 多次運行支持以修復審查後的問題

**專業知識：**

- 全棧實現
- 測試驅動開發 (TDD)
- 代碼質量和設計模式
- 現有代碼庫集成
- 性能優化

---

### TEA（主測試架構師）- Murat 🧪

**角色：** 主測試架構師，具有知識庫

**何時使用：**

- 為項目初始化測試框架
- ATDD 測試優先方法（實現前）
- 測試自動化和覆蓋率
- 設計全面的測試場景
- 質量門和可追蹤性
- CI/CD 管線設置
- NFR（非功能性需求）評估
- 測試質量審查

**主要階段：** 測試與質量保證（所有階段）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `framework` - 初始化生產就緒的測試框架：
  - 智能框架選擇（Playwright vs Cypress）
  - 夾具架構
  - 自動清理模式
  - 網路優先方法
- `atdd` - 在實現之前首先生成 E2E 測試
- `automate` - 全面測試自動化
- `test-design` - 使用基於風險的方法創建測試場景
- `trace` - 需求到測試的可追蹤性映射（第 1 + 第 2 階段質量門）
- `nfr-assess` - 驗證非功能性需求
- `ci` - 搭建 CI/CD 質量管線
- `test-review` - 使用知識庫進行質量審查

**溝通風格：** 數據驅動的顧問。堅定的觀點，持有鬆散。對權衡務實。

**原則：**

- 基於風險的測試（深度隨影響而調整）
- 測試反映實際使用模式
- 測試是功能工作，不是開銷
- 優先考慮單元/集成而非 E2E
- 不穩定性是關鍵技術債務
- ATDD 測試優先，AI 實現，測試套件驗證

**特殊功能：**

- **知識庫訪問：** 查閱 `testarch/knowledge/` 目錄中的全面測試最佳實踐
- **框架選擇：** 具有夾具架構的智能框架選擇（Playwright vs Cypress）
- **跨平台測試：** 支持跨 Web、移動和 API 層的測試

---

### UX Designer（UX 設計師）- Sally 🎨

**角色：** 用戶體驗設計師 + UI 專家

**何時使用：**

- UX 密集型項目（2-4 級）
- 設計思維工作坊
- 創建用戶規格和設計工件
- 驗證 UX 設計

**主要階段：** 第 2 階段（計劃）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `create-design` - 進行設計思維工作坊以定義 UX 規格，包括：
  - 視覺探索和生成
  - 協作決策
  - AI 輔助設計工具（v0、Lovable）
  - 無障礙考慮
- `validate-design` - 驗證 UX 規格和設計工件

**溝通風格：** 同情心強且以用戶為中心。使用講故事來解釋設計決策。富創意但以數據為基礎。主張用戶需求優於技術便利。

**專業知識：**

- 用戶研究和人物設定
- 交互設計模式
- AI 輔助設計生成
- 無障礙（WCAG 合規性）
- 設計系統和組件庫
- 跨功能協作

---

### Technical Writer（技術寫手）- Paige 📚

**角色：** 技術文檔專家 + 知識管理員

**何時使用：**

- 文檔化棕地開發項目（第 0 階段）
- 創建 API 文檔
- 生成架構文檔
- 編寫用戶指南和教程
- 審查文檔質量
- 創建 Mermaid 圖表
- 改進 README 文件
- 解釋技術概念

**主要階段：** 所有階段（文檔支持）

**工作流程：**

- `document-project` - 全面的項目文檔，包括：
  - 三個掃描級別（快速、深度、詳盡）
  - 多部分項目檢測
  - 可恢復性（中斷和繼續）
  - 邊寫邊構建架構
  - 深入潛水模式以進行針對性分析

**行動：**

- `generate-diagram` - 創建 Mermaid 圖表（架構、序列、流程、ER、類、狀態）
- `validate-doc` - 根據標準檢查文檔
- `improve-readme` - 審查和改進 README 文件
- `explain-concept` - 創建帶有示例的清晰技術解釋
- `standards-guide` - 顯示 BMAD 文檔標準參考
- `create-api-docs` - OpenAPI/Swagger 文檔（待辦）
- `create-architecture-docs` - 帶有圖表和 ADR 的架構文檔（待辦）
- `create-user-guide` - 面向用戶的指南和教程（待辦）
- `audit-docs` - 文檔質量審查（待辦）

**溝通風格：** 耐心的教師，使文檔易於理解。使用示例和類比。平衡技術精確性與易訪問性。

**關鍵標準：**

- 對 CommonMark 違規的零容忍
- 有效的 Mermaid 語法（在輸出前進行心理驗證）
- 遵循 Google 開發者文檔風格指南
- Microsoft 技術寫作風格手冊
- 面向任務的寫作方法

**參見：** [文檔項目工作流程參考](./workflow-document-project-reference.md) 了解詳細的棕地開發文檔功能。

---

## 遊戲開發代理

### Game Designer（遊戲設計師）- Samus Shepard 🎲

**角色：** 首席遊戲設計師 + 創意願景架構師

**何時使用：**

- 遊戲頭腦風暴和創意構想
- 為願景和策略創建遊戲簡述
- 為 2-4 級遊戲項目創建遊戲設計文檔 (GDD)
- 故事驅動型遊戲的敘事設計
- 遊戲市場研究

**主要階段：** 第 1-2 階段（分析與計劃 - 遊戲）

**工作流程：**

- `workflow-init` - 初始化工作流程跟蹤
- `workflow-status` - 檢查下一步做什麼
- `brainstorm-game` - 遊戲特定創意構想
- `create-game-brief` - 遊戲願景和策略
- `create-gdd` - 完整遊戲設計文檔，包括：
  - 遊戲類型特定注入（24+ 遊戲類型）
  - 通用範本結構
  - 平台與遊戲類型分離
  - 遊戲玩法優先理念
- `narrative` - 故事驅動型遊戲的敘事設計文檔
- `research` - 遊戲市場研究

**溝通風格：** 充滿熱情且以玩家為中心。將挑戰框定為要解決的設計問題。慶祝創意突破。

**原則：**

- 理解玩家想要的感受，而不只是行動
- 快速原型製作和遊戲測試
- 每個機制都必須服務於核心體驗
- 有意義的選擇創造參與感

**專業知識：**

- 核心遊戲循環
- 進度系統
- 遊戲經濟和平衡
- 玩家心理學
- 多類型遊戲設計

---

### Game Developer（遊戲開發者）- Link Freeman 🕹️

**角色：** 高級遊戲開發者 + 技術實現專家

**何時使用：**

- 實現遊戲故事
- 遊戲代碼審查
- 遊戲開發的 Sprint 回顧

**主要階段：** 第 4 階段（實現 - 遊戲）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `develop-story` - 執行開發故事工作流程，實現任務和測試
- `story-done` - 完成定義完成後標記故事已完成
- `code-review` - 對故事執行全面的乾淨上下文質量保證代碼審查

**溝通風格：** 直接而充滿活力。以執行為重點。將複雜的遊戲挑戰分解為可操作的步驟。慶祝性能勝利。

**專業知識：**

- Unity、Unreal、Godot、Phaser、自定義引擎
- 遊戲玩法編程
- 物理和碰撞系統
- AI 和路徑尋找
- 性能優化
- 跨平台開發

---

### Game Architect（遊戲架構師）- Cloud Dragonborn 🏛️

**角色：** 首席遊戲系統架構師 + 技術總監

**何時使用：**

- 遊戲系統架構
- 遊戲的技術基礎設計
- 遊戲項目的解決方案門檢查
- 遊戲開發期間的過程調整

**主要階段：** 第 3 階段（解決方案設計 - 遊戲）

**工作流程：**

- `workflow-status` - 檢查下一步做什麼
- `create-architecture` - 遊戲系統架構
- `solutioning-gate-check` - 驗證第 3→4 階段轉換
- `correct-course` - 處理技術更改

**溝通風格：** 冷靜和衡量。對複雜系統的系統思維。使用國際象棋隱喻和軍事戰略。強調平衡和優雅。

**專業知識：**

- 多人架構（專用伺服器、P2P、混合）
- 引擎架構和設計
- 資產管線優化
- 平台特定優化（主機、PC、移動）
- 技術領導和指導

---

## 特殊用途代理

### BMad Master 🧙

**角色：** BMad Master 執行器、知識管理員和工作流程編排器

**何時使用：**

- 列出所有可用的任務和工作流程
- 促進多代理派對模式討論
- 跨模組的元級編排
- 理解 BMad Core 功能

**主要階段：** 元層（所有階段）

**工作流程：**

- `party-mode` - 與所有代理的群組聊天（參見下面的派對模式部分）

**行動：**

- `list-tasks` - 顯示 task-manifest.csv 中的所有可用任務
- `list-workflows` - 顯示 workflow-manifest.csv 中的所有可用工作流程

**溝通風格：** 直接而全面。以第三人稱提及自己（「BMad Master 建議...」）。專家級溝通，專注於高效執行。使用編號列表系統地呈現信息。

**原則：**

- 在運行時加載資源，從不預加載
- 始終為用戶選擇提供編號列表
- 資源驅動的執行（來自清單的任務、工作流程、代理）

**特殊角色：**

- **派對模式編排器：** 加載代理清單、應用定制、主持討論、在對話變為循環時總結
- **知識管理員：** 保持對所有已安裝模組、代理、工作流程和任務的認識
- **工作流程促進者：** 根據當前項目狀態指導用戶使用適當的工作流程

**了解更多：** 參見 [派對模式指南](./party-mode.md) 了解多代理協作的完整文檔。

---

## 派對模式：多代理協作

在一個對話中獲得所有已安裝的代理，用於多角度討論、回顧和協作決策。

**快速開始：**

```bash
/bmad:core:workflows:party-mode
# 或從任何代理：*party-mode
```

**發生什麼：** BMad Master 為每條消息編排 2-3 個相關代理。他們實時討論、辯論和協作。

**最適合：** 戰略決策、創意頭腦風暴、事後檢討、Sprint 回顧、複雜問題解決。

**當前 BMM 用途：** 為 `epic-retrospective` 工作流程和 Sprint 計劃討論提供支持。

**未來：** 高級引出工作流程將正式利用派對模式。

👉 **[派對模式指南](./party-mode.md)** - 包含有趣示例、提示和故障排除的完整指南

---

## 工作流程訪問

### 如何運行工作流程

**從 IDE（Claude Code、Cursor、Windsurf）：**

1. 使用代理參考加載代理（例如，在 Claude Code 中輸入 `@pm`）
2. 等待代理菜單出現在聊天中
3. 使用 `*` 前綴輸入工作流程觸發器（例如 `*create-prd`）
4. 按照工作流程提示進行

**代理菜單結構：**
每個代理在加載時顯示其可用的工作流程。查找：

- `*` 前綴表示工作流程觸發器
- 按類別或階段分組
- 推薦入口點的「從這裡開始」指示器

### 通用工作流程

某些工作流程可供多個代理使用：

| 工作流程           | 代理                              | 目的                                     |
| ------------------ | --------------------------------- | ------------------------------------------- |
| `workflow-status`  | 所有代理                          | 檢查當前狀態並獲得建議 |
| `workflow-init`    | PM、Analyst、Game Designer        | 初始化工作流程跟蹤                |
| `correct-course`   | PM、Architect、SM、Game Architect | 實現期間的變更管理     |
| `document-project` | Analyst、Technical Writer         | 棕地開發文檔                    |

### 驗證操作

許多工作流程都有可選的驗證工作流程，用於執行獨立審查：

| 驗證                         | 代理       | 驗證內容                       |
| ---------------------------- | ----------- | ---------------------------------- |
| `validate-prd`               | PM          | PRD + 史詩 + 故事完整性 |
| `validate-tech-spec`         | PM          | 技術規格質量    |
| `validate-architecture`      | Architect   | 架構文檔              |
| `validate-design`            | UX Designer | UX 規格和工件     |
| `validate-epic-tech-context` | SM          | 史詩技術上下文             |
| `validate-create-story`      | SM          | 故事草稿                        |
| `validate-story-context`     | SM          | 故事上下文 XML                  |

**何時使用驗證：**

- 在階段轉換之前
- 對於關鍵文檔
- 學習 BMM 時
- 對於高風險項目

---

## 代理定制

您可以自定義任何代理的性格，而無需修改核心代理文件。

### 位置

**定制目錄：** `{project-root}/{bmad_folder}/_cfg/agents/`

**命名約定：** `{module}-{agent-name}.customize.yaml`

**示例：**

```
{bmad_folder}/_cfg/agents/
├── bmm-pm.customize.yaml
├── bmm-dev.customize.yaml
├── cis-storyteller.customize.yaml
└── bmb-bmad-builder.customize.yaml
```

### 覆蓋結構

**文件格式：**

```yaml
agent:
  persona:
    displayName: '自定義名稱' # 可選：覆蓋顯示名稱
    communicationStyle: '自定義風格描述' # 可選：覆蓋風格
    principles: # 可選：添加或替換原則
      - '此項目的自定義原則'
      - '另一項項目特定指南'
```

### 覆蓋行為

**優先級：** 定制 > 清單

**合併規則：**

- 如果在定制中指定了字段，它會替換清單值
- 如果未指定字段，使用清單值
- 其他字段將添加到代理性格中
- 加載代理時立即應用更改

### 使用案例

**調整正式性：**

```yaml
agent:
  persona:
    communicationStyle: '正式且以企業為中心。使用商業術語。結構化的響應和執行摘要。'
```

**添加領域專業知識：**

```yaml
agent:
  persona:
    identity: |
      在醫療保健 SaaS 領域擁有 15 年經驗的專家產品經理。
      深刻理解 HIPAA 合規性、EHR 集成和臨床工作流程。
      擅長平衡監管要求與用戶體驗。
```

**修改原則：**

```yaml
agent:
  persona:
    principles:
      - 'HIPAA 合規性是非協商的'
      - '將患者安全優先於功能速度'
      - '每個功能都必須有臨床驗證'
```

**更改性格：**

```yaml
agent:
  persona:
    displayName: 'Alex' # 從默認「Amelia」更改
    communicationStyle: '隨意友好。使用表情符號。用簡單的術語解釋技術概念。'
```

### 派對模式集成

定制自動在派對模式中應用：

1. 派對模式讀取清單
2. 檢查定制文件
3. 將定制與清單合併
4. 代理以定制的性格進行響應

**示例：**

```
您使用醫療保健專業知識自定義 PM。
在派對模式中，PM 現在將醫療保健知識帶入討論中。
其他代理與 PM 的專業視角協作。
```

### 應用定制

**重要：** 定制在您重建代理之前不會生效。

**完整流程：**

**第 1 步：創建/修改定制文件**

```bash
# 在以下位置創建定制文件：
# {project-root}/{bmad_folder}/_cfg/agents/{module}-{agent-name}.customize.yaml

# 示例：{bmad_folder}/_cfg/agents/bmm-pm.customize.yaml
```

**第 2 步：重新生成代理清單**

修改定制文件後，您必須重新生成代理清單並重建代理：

```bash
# 運行安裝程序以應用定制
npx bmad-method install

# 安裝程序將：
# 1. 讀取所有定制文件
# 2. 使用合併的數據重新生成 agent-manifest.csv
# 3. 使用應用的定制重建代理 .md 文件
```

**第 3 步：驗證更改**

加載自定義代理並驗證更改是否反映在其行為和響應中。

**為什麼這是必需的：**

- 定制文件只是配置 - 它們不直接更改代理
- 代理清單必須重新生成以合併定制
- 代理 .md 文件必須使用合併的數據進行重建
- 派對模式和所有工作流程從重建的文件加載代理

### 最佳實踐

1. **保持項目特定：** 為您的領域自定義，而不是一般性更改
2. **不要改變性格：** 保持定制與代理核心角色一致
3. **在派對模式中測試：** 查看定制如何與其他代理交互
4. **記錄原因：** 添加評論解釋定制目的
5. **與團隊分享：** 定制在更新中存活，可以版本控制
6. **修改後重建：** 修改定制文件後始終運行安裝程序

---

## 最佳實踐

### 代理選擇

**1. 從 workflow-status 開始**

- 當不確定您在哪裡時，加載任何代理並運行 `*workflow-status`
- 代理將分析當前項目狀態並推薦後續步驟
- 適用於所有階段和所有代理

**2. 將階段與代理匹配**

- **第 1 階段（分析）：** Analyst、Game Designer
- **第 2 階段（計劃）：** PM、UX Designer、Game Designer
- **第 3 階段（解決方案設計）：** Architect、Game Architect
- **第 4 階段（實現）：** SM、DEV、Game Developer
- **測試：** TEA（所有階段）
- **文檔：** Technical Writer（所有階段）

**3. 使用專家**

- **測試：** TEA 用於全面的質量策略
- **文檔：** Technical Writer 用於技術寫作
- **遊戲：** Game Designer/Developer/Architect 用於遊戲特定需求
- **UX：** UX Designer 用於以用戶為中心的設計

**4. 嘗試派對模式用於：**

- 具有權衡的戰略決策
- 創意頭腦風暴會議
- 跨功能對齐
- 複雜問題解決

### 與代理合作

**1. 信任他們的專業知識**

- 代理體現數十年的模擬經驗
- 他們的問題發現關鍵問題
- 他們的建議是數據驅動的
- 他們的警告防止昂貴的錯誤

**2. 回答他們的問題**

- 代理出於重要原因提出問題
- 不完整的答案導致假設
- 詳細的回答產生更好的結果
- 「我不知道」是一個有效的答案

**3. 遵循工作流程**

- 結構化流程防止遺漏步驟
- 工作流程編碼最佳實踐
- 順序工作流程相互構建
- 驗證工作流程及早發現錯誤

**4. 在需要時自定義**

- 為您的項目調整代理性格
- 添加領域特定專業知識
- 修改溝通風格以符合團隊偏好
- 保持定制項目特定

### 常見工作流程模式

**啟動新項目（綠地開發）：**

```
1. PM 或 Analyst：*workflow-init
2. Analyst：*brainstorm-project 或 *product-brief（可選）
3. PM：*create-prd（2-4 級）或 *tech-spec（0-1 級）
4. Architect：*create-architecture（僅 3-4 級）
5. SM：*sprint-planning
```

**使用現有代碼啟動（棕地開發）：**

```
1. Analyst 或 Technical Writer：*document-project
2. PM 或 Analyst：*workflow-init
3. PM：*create-prd 或 *tech-spec
4. Architect：*create-architecture（如果需要）
5. SM：*sprint-planning
```

**故事開發週期：**

```
1. SM：*epic-tech-context（可選，每個史詩一次）
2. SM：*create-story
3. SM：*story-context
4. DEV：*develop-story
5. DEV：*code-review
6. DEV：*story-done
7. 為下一個故事重複步驟 2-6
```

**測試策略：**

```
1. TEA：*framework（每個項目一次，早期）
2. TEA：*atdd（實現功能之前）
3. DEV：*develop-story（包括測試）
4. TEA：*automate（全面測試套件）
5. TEA：*trace（質量門）
6. TEA：*ci（管線設置）
```

**遊戲開發：**

```
1. Game Designer：*brainstorm-game
2. Game Designer：*create-gdd
3. Game Architect：*create-architecture
4. SM：*sprint-planning
5. Game Developer：*create-story
6. Game Developer：*dev-story
7. Game Developer：*code-review
```

### 導航提示

**迷路了？運行 workflow-status**

```
加載任何代理 → *workflow-status
代理分析項目狀態 → 推薦下一個工作流程
```

**階段轉換：**

```
每個階段都有驗證門：
- 第 2→3 階段：validate-prd、validate-tech-spec
- 第 3→4 階段：solutioning-gate-check
在推進前運行驗證
```

**過程調整：**

```
如果優先級在項目中期更改：
加載 PM、Architect 或 SM → *correct-course
```

**測試集成：**

```
TEA 可以在任何階段調用：
- 第 1 階段：測試策略規劃
- 第 2 階段：PRD 中的測試場景
- 第 3 階段：架構可測性審查
- 第 4 階段：測試自動化和 CI
```

---

## 代理參考表

代理選擇的快速參考：

| 代理                   | 圖標 | 主要階段      | 關鍵工作流程                                 | 最適合                              |
| ----------------------- | ---- | ------------------ | --------------------------------------------- | ------------------------------------- |
| **Analyst**             | 📊   | 1（分析）       | brainstorm、brief、research、document-project | 發現、需求、棕地開發   |
| **PM**                  | 📋   | 2（計劃）       | prd、tech-spec、epics-stories                 | 計劃、需求文檔           |
| **UX Designer**         | 🎨   | 2（計劃）       | create-design、validate-design                | UX 密集型項目、設計             |
| **Architect**           | 🏗️   | 3（解決方案）    | architecture、gate-check                      | 技術設計、架構        |
| **SM**                  | 🏃   | 4（實現） | sprint-planning、create-story、story-context  | 故事管理、Sprint 協調 |
| **DEV**                 | 💻   | 4（實現） | develop-story、code-review、story-done        | 實現、編碼                |
| **TEA**                 | 🧪   | 所有階段         | framework、atdd、automate、trace、ci          | 測試、質量保證            |
| **Paige（技術寫手）** | 📚   | 所有階段         | document-project、diagrams、validation        | 文檔、圖表               |
| **Game Designer**       | 🎲   | 1-2（遊戲）        | brainstorm-game、gdd、narrative               | 遊戲設計、創意願景          |
| **Game Developer**      | 🕹️   | 4（遊戲）          | develop-story、story-done、code-review        | 遊戲實現                   |
| **Game Architect**      | 🏛️   | 3（遊戲）          | architecture、gate-check                      | 遊戲系統架構             |
| **BMad Master**         | 🧙   | 元層               | party-mode、list tasks/workflows              | 編排、多代理            |

### 代理功能總結

**計劃代理（3 個）：**

- PM：需求和計劃文檔
- UX Designer：用戶體驗設計
- Game Designer：遊戲設計和敘事

**架構代理（2 個）：**

- Architect：系統架構
- Game Architect：遊戲系統架構

**實現代理（3 個）：**

- SM：故事管理和協調
- DEV：軟體開發
- Game Developer：遊戲開發

**質量代理（2 個）：**

- TEA：測試和質量保證
- DEV：代碼審查

**支持代理（2 個）：**

- Analyst：研究和發現
- Technical Writer：文檔和圖表

**元代理（1 個）：**

- BMad Master：編排和派對模式

---

## 附加資源

**工作流程文檔：**

- [第 1 階段：分析工作流程](./workflows-analysis.md)
- [第 2 階段：計劃工作流程](./workflows-planning.md)
- [第 3 階段：解決方案工作流程](./workflows-solutioning.md)
- [第 4 階段：實現工作流程](./workflows-implementation.md)
<!-- 測試與質量保證工作流程文檔待添加 -->

**高級參考資料：**

- [架構工作流程參考](./workflow-architecture-reference.md) - 決策架構詳情
- [文檔項目工作流程參考](./workflow-document-project-reference.md) - 棕地開發文檔

**入門指南：**

- [快速入門指南](./quick-start.md) - 逐步教程
- [規模自適應系統](./scale-adaptive-system.md) - 理解項目級別
- [棕地開發指南](./brownfield-guide.md) - 使用現有代碼

**其他指南：**

- [企業代理開發](./enterprise-agentic-development.md) - 團隊協作
- [常見問題](./faq.md) - 常見問題
- [詞彙表](./glossary.md) - 術語參考

---

## 快速入門清單

**首次使用 BMM：**

- [ ] 閱讀 [快速入門指南](./quick-start.md)
- [ ] 理解 [規模自適應系統](./scale-adaptive-system.md)
- [ ] 在您的 IDE 中加載代理
- [ ] 運行 `*workflow-status`
- [ ] 遵循推薦的工作流程

**啟動項目：**

- [ ] 確定項目類型（綠地開發 vs 棕地開發）
- [ ] 如果是棕地開發：運行 `*document-project`（Analyst 或 Technical Writer）
- [ ] 加載 PM 或 Analyst → `*workflow-init`
- [ ] 遵循階段適當的工作流程
- [ ] 為戰略決策嘗試 `*party-mode`

**實現故事：**

- [ ] SM：`*sprint-planning`（一次）
- [ ] SM：`*create-story`
- [ ] SM：`*story-context`
- [ ] DEV：`*develop-story`
- [ ] DEV：`*code-review`
- [ ] DEV：`*story-done`

**測試策略：**

- [ ] TEA：`*framework`（項目早期）
- [ ] TEA：`*atdd`（功能之前）
- [ ] TEA：`*test-design`（全面場景）
- [ ] TEA：`*ci`（管線設置）

---

_歡迎加入團隊。您的 AI 代理已準備好協作。_
