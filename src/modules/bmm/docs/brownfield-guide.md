# BMad 方法棕地開發指南

**使用現有程式碼庫的完整指南**

**閱讀時間：** 約 35 分鐘

---

## 快速導航

**跳至：**

- [快速參考](#快速參考) - 命令和檔案
- [常見場景](#常見場景) - 實際範例
- [最佳實踐](#最佳實踐) - 成功提示

---

## 什麼是棕地開發？

棕地專案涉及在現有程式碼庫中工作，而不是從頭開始：

- **錯誤修復** - 單一檔案更改
- **小功能** - 添加到現有模組
- **功能集** - 多個相關功能
- **主要整合** - 複雜的架構添加
- **系統擴展** - 企業級增強

**與綠地的關鍵區別：** 您必須理解並尊重現有的模式、架構和限制。

**核心原則：** AI 代理需要全面的文件來理解現有程式碼，然後才能有效地規劃或實作更改。

---

## 快速開始

### 了解規劃軌道

有關完整軌道詳情，請參見[規模自適應系統](./scale-adaptive-system.md)。

**棕地軌道一覽：**

| 軌道 | 範圍 | 典型故事數 | 關鍵區別 |
| --------------------- | -------------------------- | --------------- | ----------------------------------------------- |
| **快速流程** | 錯誤修復、小功能 | 1-15 | 必須理解受影響的程式碼和模式 |
| **BMad 方法** | 功能集、整合 | 10-50+ | 與現有架構整合 |
| **企業方法** | 企業擴展 | 30+ | 需要完整系統文件 + 合規性 |

**注意：** 故事數量是指引，不是定義。軌道是根據規劃需求選擇的。

### 棕地的軌道選擇

當您執行 `workflow-init` 時，它會智能地處理棕地：

**步驟 1：顯示它找到的內容**

- 舊的規劃文件（PRD、史詩、故事）
- 現有程式碼庫

**步驟 2：詢問您的工作**

> "這些是進行中的工作、以前的努力還是提議的工作？"

- **(a) 進行中的工作** → 使用工件來確定級別
- **(b) 以前的努力** → 要求您描述新工作
- **(c) 提議的工作** → 使用工件作為指引
- **(d) 以上都不是** → 您解釋您的工作

**步驟 3：分析您的描述**

- 關鍵字："fix"、"bug" → 快速流程，"dashboard"、"platform" → BMad 方法，"enterprise"、"multi-tenant" → 企業方法
- 複雜性評估
- 與您確認建議的軌道

**關鍵原則：** 系統首先詢問您當前的工作，僅將舊工件用作上下文。

**範例：舊的複雜 PRD，新的簡單工作**

```
系統："找到 PRD.md（BMad 方法軌道，30 個故事，6 個月前）"
系統："這是進行中的工作還是以前的努力？"
您："以前的努力 - 我現在只是修復一個錯誤"
系統："告訴我您當前的工作"
您："更新支付方法枚舉"
系統："快速流程軌道（tech-spec 方法）。正確嗎？"
您："是的"
✅ 創建快速流程工作流程
```

---

## 階段 0：文件（關鍵的第一步）

🚨 **對於棕地專案：在規劃之前始終確保有足夠的 AI 可用文件**

### 預設建議：執行 document-project

**最佳實踐：** 除非您有**經過確認、可信賴、針對 AI 優化的文件**，否則執行 `document-project` 工作流程。

### 為什麼 Document-Project 幾乎總是正確的選擇

現有文件通常存在會破壞 AI 工作流程的品質問題：

**常見問題：**

- **資訊過多（TMI）：** 包含數十或數百個二級標題的大型 markdown 檔案
- **過時：** 文件未隨最近的程式碼更改而更新
- **格式錯誤：** 為人類編寫，而非 AI 代理（缺乏結構、索引、清晰模式）
- **覆蓋不完整：** 缺少關鍵架構、模式或設定資訊
- **品質不一致：** 某些區域記錄良好，其他區域則完全沒有

**對 AI 代理的影響：**

- AI 代理讀取大型檔案時達到 token 限制
- 過時的文件導致幻覺（代理認為舊模式仍然適用）
- 缺少結構意味著代理找不到相關資訊
- 覆蓋不完整導致不正確的假設

### 文件決策樹

**步驟 1：評估現有文件品質**

問問自己：

- ✅ 是否**最新**（最近 30 天內更新）？
- ✅ 是否**針對 AI 優化**（結構化，帶有 index.md、清晰的部分、每個檔案 <500 行）？
- ✅ 是否**全面**（架構、模式、設定都已記錄）？
- ✅ 您是否完全**信任**它供 AI 代理使用？

**如果任何答案為否 → 執行 `document-project`**

**步驟 2：檢查大型文件**

如果您有文件但檔案很大（>500 行，10+ 個二級標題）：

1. **首先：** 執行 `shard-doc` 工具來分割大檔案：

   ```bash
   # 載入 BMad Master 或任何代理
   {bmad_folder}/core/tools/shard-doc.xml --input docs/massive-doc.md
   ```

   - 預設按二級標題分割
   - 創建有組織的、可管理的檔案
   - 保持內容完整性

2. **然後：** 執行 `index-docs` 任務來創建導航：

   ```bash
   {bmad_folder}/core/tasks/index-docs.xml --directory ./docs
   ```

3. **最後：** 驗證品質 - 如果分片文件仍然似乎不完整/過時 → 執行 `document-project`

### 四個實際場景

| 場景 | 您有 | 操作 | 為什麼 |
| -------- | ------------------------------------------ | -------------------------- | --------------------------------------- |
| **A** | 無文件 | `document-project` | 唯一選擇 - 從頭生成 |
| **B** | 文件存在但龐大/過時/不完整 | `document-project` | 重新生成比信任壞文件更安全 |
| **C** | 好的文件但沒有結構 | `shard-doc` → `index-docs` | 為 AI 結構化現有內容 |
| **D** | 經確認的針對 AI 優化的文件，帶有 index.md | 跳過階段 0 | 罕見 - 只有當您 100% 確信時 |

### 場景 A：無文件（最常見）

**操作：執行 document-project 工作流程**

1. 載入 Analyst 或 Technical Writer（Paige）代理
2. 執行 `*document-project`
3. 選擇掃描級別：
   - **快速**（2-5 分鐘）：模式分析，不讀取原始碼
   - **深入**（10-30 分鐘）：讀取關鍵路徑 - **推薦**
   - **詳盡**（30-120 分鐘）：讀取所有檔案

**輸出：**

- `docs/index.md` - 主 AI 入口點
- `docs/project-overview.md` - 執行摘要
- `docs/architecture.md` - 架構分析
- `docs/source-tree-analysis.md` - 目錄結構
- 根據專案類型的其他檔案（API、web 應用程式等）

### 場景 B：文件存在但品質未知/差（非常常見）

**操作：執行 document-project 工作流程（重新生成）**

即使 `docs/` 資料夾存在，如果您不確定品質 → **重新生成**。

**為什麼重新生成而不是索引？**

- 過時的文件 → AI 做出錯誤假設
- 不完整的文件 → AI 發明缺失的資訊
- TMI 文件 → AI 達到 token 限制，錯過關鍵資訊
- 以人為中心的文件 → 缺少對 AI 至關重要的結構

**document-project** 將：

- 掃描實際程式碼庫（真實來源）
- 生成新鮮、準確的文件
- 為 AI 消費進行適當結構化
- 僅包含相關的、最新的資訊

### 場景 C：好的文件但需要結構

**操作：分片大型檔案，然後索引**

如果您有**良好、最新的文件**但它在大型檔案中：

**步驟 1：分片大型文件**

```bash
# 對於每個大型文件（>500 行或 10+ 個二級標題）
{bmad_folder}/core/tools/shard-doc.xml \
  --input docs/api-documentation.md \
  --output docs/api/ \
  --level 2  # 按 ## 標題分割（預設）
```

**步驟 2：生成索引**

```bash
{bmad_folder}/core/tasks/index-docs.xml --directory ./docs
```

**步驟 3：驗證**

- 查看生成的 `docs/index.md`
- 檢查分片檔案每個都 <500 行
- 驗證內容是最新且準確的
- **如果有任何問題 → 改為執行 document-project**

### 場景 D：經確認的針對 AI 優化的文件（罕見）

**操作：跳過階段 0**

只有在滿足所有條件時才跳過：

- ✅ `docs/index.md` 存在且全面
- ✅ 文件在最近 30 天內更新
- ✅ 所有文件檔案 <500 行，結構清晰
- ✅ 涵蓋架構、模式、設定、API 表面
- ✅ 您個人驗證了 AI 消費的品質
- ✅ 以前的 AI 代理成功使用過它

**如果不確定 → 執行 document-project**（花費 10-30 分鐘，節省數小時的混亂）

### 為什麼 document-project 至關重要

沒有針對 AI 優化的文件，工作流程會失敗：

- **tech-spec**（快速流程）無法自動檢測堆疊/模式 → 做出錯誤假設
- **PRD**（BMad 方法）無法引用現有程式碼 → 設計不相容的功能
- **architecture** 無法基於現有結構構建 → 建議衝突的模式
- **story-context** 無法注入現有模式 → 開發代理重寫工作程式碼
- **dev-story** 發明實作 → 破壞現有整合

### 關鍵原則

**有疑問時，執行 document-project。**

花 10-30 分鐘生成新鮮、準確的文件，比花數小時調試從壞文件工作的 AI 代理要好。

---

## 按軌道的工作流程階段

### 階段 1：分析（可選）

**工作流程：**

- `brainstorm-project` - 解決方案探索
- `research` - 技術/市場研究
- `product-brief` - 戰略規劃（僅 BMad 方法/企業軌道）

**何時使用：** 複雜功能、技術決策、戰略添加

**何時跳過：** 錯誤修復、充分理解的功能、時間敏感的更改

請參見 [BMM README 中的工作流程部分](../README.md) 以了解詳情。

### 階段 2：規劃（必需）

**規劃方法按軌道適應：**

**快速流程：** 使用 `tech-spec` 工作流程

- 創建 tech-spec.md
- 自動檢測現有堆疊（棕地）
- 與您確認慣例
- 生成準備實作的故事

**BMad 方法/企業：** 使用 `prd` 工作流程

- 創建 PRD.md + 史詩分解
- 引用現有架構
- 規劃整合點

**棕地特定：** 請參見[規模自適應系統](./scale-adaptive-system.md)以了解按軌道的完整工作流程路徑。

### 階段 3：解決方案（僅 BMad 方法/企業）

**對棕地至關重要：**

- 首先審查現有架構
- 明確記錄整合點
- 規劃向後相容性
- 考慮遷移策略

**工作流程：**

- `create-architecture` - 擴展架構文件（BMad 方法/企業）
- `solutioning-gate-check` - 實作前驗證（BMad 方法/企業）

### 階段 4：實作（所有軌道）

**通過故事迭代的基於衝刺的開發：**

```mermaid
flowchart TD
    SPRINT[sprint-planning<br/>初始化追蹤]
    EPIC[epic-tech-context<br/>每個史詩]
    CREATE[create-story]
    CONTEXT[story-context]
    DEV[dev-story]
    REVIEW[code-review]
    CHECK{更多故事？}
    RETRO[retrospective<br/>每個史詩]

    SPRINT --> EPIC
    EPIC --> CREATE
    CREATE --> CONTEXT
    CONTEXT --> DEV
    DEV --> REVIEW
    REVIEW --> CHECK
    CHECK -->|是| CREATE
    CHECK -->|否| RETRO

    style SPRINT fill:#bfb,stroke:#333,stroke-width:2px,color:#000
    style RETRO fill:#fbf,stroke:#333,stroke-width:2px,color:#000
```

**狀態進展：**

- 史詩：`backlog → contexted`
- 故事：`backlog → drafted → ready-for-dev → in-progress → review → done`

**棕地特定的實作提示：**

1. **尊重現有模式** - 遵循既定慣例
2. **徹底測試整合** - 驗證與現有程式碼的互動
3. **使用功能標誌** - 啟用逐步推出
4. **上下文注入很重要** - epic-tech-context 和 story-context 引用現有模式

---

## 最佳實踐

### 1. 始終先記錄

即使您了解程式碼，AI 代理也需要 `document-project` 輸出來提供上下文。在規劃之前執行它。

### 2. 對當前工作要具體

當 workflow-init 詢問您的工作時：

- ✅ "更新支付方法枚舉以包含 Apple Pay"
- ❌ "修復東西"

### 3. 選擇正確的文件方法

- **有好的文件，沒有索引？** → 執行 `index-docs` 任務（快速）
- **沒有文件或需要程式碼庫分析？** → 執行 `document-project`（深入掃描）

### 4. 尊重現有模式

Tech-spec 和 story-context 將檢測慣例。遵循它們，除非明確現代化。

### 5. 明確規劃整合點

在 tech-spec/architecture 中記錄：

- 您將修改哪些現有模組
- 您將與哪些 API/服務整合
- 新舊程式碼之間的資料流

### 6. 為逐步推出設計

- 為新功能使用功能標誌
- 規劃回滾策略
- 維持向後相容性
- 如果需要，創建遷移腳本

### 7. 徹底測試整合

- 現有功能的回歸測試
- 整合點驗證
- 性能影響評估
- API 合約驗證

### 8. 有效使用衝刺規劃

- 在階段 4 開始時執行 `sprint-planning`
- 在起草故事之前上下文化史詩
- 隨著工作進展更新 `sprint-status.yaml`

### 9. 利用上下文注入

- 在故事起草之前執行 `epic-tech-context`
- 在實作之前始終創建 `story-context`
- 這些引用現有模式以保持一致性

### 10. 持續學習

- 在每個史詩之後執行 `retrospective`
- 將學習融入下一個故事
- 更新發現的模式
- 跨團隊分享見解

---

## 常見場景

### 場景 1：錯誤修復（快速流程）

**情況：** 身份驗證 token 過期導致登出問題

**軌道：** 快速流程

**工作流程：**

1. **記錄：** 如果身份驗證系統已記錄則跳過，否則執行 `document-project`（快速掃描）
2. **規劃：** 載入 PM → 執行 `tech-spec`
   - 分析錯誤
   - 檢測堆疊（Express、Jest）
   - 確認慣例
   - 創建 tech-spec.md + 故事
3. **實作：** 載入 DEV → 執行 `dev-story`
4. **審查：** 載入 DEV → 執行 `code-review`

**時間：** 2-4 小時

---

### 場景 2：小功能（快速流程）

**情況：** 向現有身份驗證系統添加"忘記密碼"

**軌道：** 快速流程

**工作流程：**

1. **記錄：** 如果未記錄，執行 `document-project`（深入掃描身份驗證模組）
2. **規劃：** 載入 PM → 執行 `tech-spec`
   - 檢測 Next.js 13.4、NextAuth.js
   - 分析現有身份驗證模式
   - 確認慣例
   - 創建 tech-spec.md + 史詩 + 3-5 個故事
3. **實作：** 載入 SM → `sprint-planning` → `create-story` → `story-context`
   載入 DEV → 每個故事執行 `dev-story`
4. **審查：** 載入 DEV → `code-review`

**時間：** 1-3 天

---

### 場景 3：功能集（BMad 方法）

**情況：** 添加包含分析、偏好設定、活動的使用者儀表板

**軌道：** BMad 方法

**工作流程：**

1. **記錄：** 執行 `document-project`（深入掃描）- 對於理解現有 UI 模式至關重要
2. **分析：** 載入 Analyst → `research`（如果評估分析庫）
3. **規劃：** 載入 PM → `prd`
4. **解決方案：** 載入 Architect → `create-architecture` → `solutioning-gate-check`
5. **實作：** 基於衝刺（10-15 個故事）
   - 載入 SM → `sprint-planning`
   - 每個史詩：`epic-tech-context` → 故事
   - 載入 DEV → 每個故事執行 `dev-story`
6. **審查：** 每個故事完成時

**時間：** 1-2 週

---

### 場景 4：複雜整合（BMad 方法）

**情況：** 向文件編輯器添加即時協作

**軌道：** BMad 方法

**工作流程：**

1. **記錄：** 執行 `document-project`（如果未記錄則詳盡）- **強制性**
2. **分析：** 載入 Analyst → `research`（WebSocket vs WebRTC vs CRDT）
3. **規劃：** 載入 PM → `prd`
4. **解決方案：**
   - 載入 Architect → `create-architecture`（為即時層擴展）
   - 載入 Architect → `solutioning-gate-check`
5. **實作：** 基於衝刺（20-30 個故事）

**時間：** 3-6 週

---

### 場景 5：企業擴展（企業方法）

**情況：** 向單租戶 SaaS 平台添加多租戶

**軌道：** 企業方法

**工作流程：**

1. **記錄：** 執行 `document-project`（詳盡）- **強制性**
2. **分析：** **必需**
   - `brainstorm-project` - 探索多租戶方法
   - `research` - 資料庫分片、租戶隔離、定價
   - `product-brief` - 戰略文件
3. **規劃：** 載入 PM → `prd`（全面）
4. **解決方案：**
   - `create-architecture` - 完整系統架構
   - `integration-planning` - 分階段遷移策略
   - `create-architecture` - 多租戶架構
   - `validate-architecture` - 外部審查
   - `solutioning-gate-check` - 執行批准
5. **實作：** 分階段的基於衝刺（50+ 個故事）

**時間：** 3-6 個月

---

## 故障排除

### AI 代理缺乏程式碼庫理解

**症狀：**

- 建議與現有模式不一致
- 忽略可用組件
- 不引用現有程式碼

**解決方案：**

1. 使用深入掃描執行 `document-project`
2. 驗證 `docs/index.md` 存在
3. 檢查文件完整性
4. 如果需要，對特定區域執行深入探討

### 有文件但代理找不到

**症狀：**

- README.md、ARCHITECTURE.md 存在
- AI 代理詢問已經回答的問題
- 沒有 `docs/index.md` 檔案

**解決方案：**

- **快速修復：** 執行 `index-docs` 任務（2-5 分鐘）
- **全面：** 執行 `document-project` 工作流程（10-30 分鐘）

### 整合點不清楚

**症狀：**

- 不確定如何將新程式碼連接到現有
- 不確定要修改哪些檔案

**解決方案：**

1. 確保 `document-project` 捕獲了現有架構
2. 檢查 `story-context` - 應記錄整合點
3. 在 tech-spec/architecture 中 - 明確記錄：
   - 要修改哪些現有模組
   - 要與哪些 API/服務整合
   - 新舊程式碼之間的資料流
4. 查看架構文件以獲取整合指引

### 現有測試失敗

**症狀：**

- 回歸測試失敗
- 以前工作的功能被破壞

**解決方案：**

1. 根據現有模式審查更改
2. 驗證 API 合約未更改（除非有意版本化）
3. 執行 `test-review` 工作流程（TEA 代理）
4. 將回歸測試添加到 DoD
5. 考慮功能標誌以進行逐步推出

### 引入不一致的模式

**症狀：**

- 新程式碼風格與現有不匹配
- 不同的架構方法

**解決方案：**

1. 檢查慣例檢測（快速規格流程應檢測模式）
2. 審查文件 - 確保 `document-project` 捕獲了模式
3. 使用 `story-context` - 注入模式指引
4. 添加到程式碼審查檢查清單：模式遵守、慣例一致性
5. 執行回顧以儘早識別偏差

---

## 快速參考

### 按階段的命令

```bash
# 階段 0：文件（如果需要）
# Analyst 代理：
document-project        # 創建全面的文件（10-30 分鐘）
# 或為現有文件載入 index-docs 任務（2-5 分鐘）

# 階段 1：分析（可選）
# Analyst 代理：
brainstorm-project      # 探索解決方案
research                # 收集資料
product-brief           # 戰略規劃（僅 BMad 方法/企業）

# 階段 2：規劃（必需）
# PM 代理：
tech-spec               # 快速流程軌道
prd                     # BMad 方法/企業軌道

# 階段 3：解決方案（BMad 方法/企業）
# Architect 代理：
create-architecture          # 擴展架構
solutioning-gate-check       # 最終驗證

# 階段 4：實作（所有軌道）
# SM 代理：
sprint-planning              # 初始化追蹤
epic-tech-context            # 史詩上下文
create-story                 # 起草故事
story-context                # 故事上下文

# DEV 代理：
dev-story                    # 實作
code-review                  # 審查

# SM 代理：
retrospective                # 史詩之後
correct-course               # 如果有問題
```

### 關鍵檔案

**階段 0 輸出：**

- `docs/index.md` - **主 AI 入口點（必需）**
- `docs/project-overview.md`
- `docs/architecture.md`
- `docs/source-tree-analysis.md`

**階段 1-3 追蹤：**

- `docs/bmm-workflow-status.yaml` - 進度追蹤器

**階段 2 規劃：**

- `docs/tech-spec.md`（快速流程軌道）
- `docs/PRD.md`（BMad 方法/企業軌道）
- 史詩分解

**階段 3 架構：**

- `docs/architecture.md`（BMad 方法/企業軌道）

**階段 4 實作：**

- `docs/sprint-status.yaml` - **單一事實來源**
- `docs/epic-{n}-context.md`
- `docs/stories/{epic}-{story}-{title}.md`
- `docs/stories/{epic}-{story}-{title}-context.md`

### 決策流程圖

```mermaid
flowchart TD
    START([棕地專案])
    CHECK{有 docs/<br/>index.md？}

    START --> CHECK
    CHECK -->|否| DOC[document-project<br/>深入掃描]
    CHECK -->|是| TRACK{什麼軌道？}

    DOC --> TRACK

    TRACK -->|快速流程| TS[tech-spec]
    TRACK -->|BMad 方法| PRD[prd → architecture]
    TRACK -->|企業| PRD2[prd → arch + security/devops]

    TS --> IMPL[階段 4<br/>實作]
    PRD --> IMPL
    PRD2 --> IMPL

    style START fill:#f9f,stroke:#333,stroke-width:2px,color:#000
    style DOC fill:#ffb,stroke:#333,stroke-width:2px,color:#000
    style IMPL fill:#bfb,stroke:#333,stroke-width:2px,color:#000
```

---

## 預防提示

**在問題發生之前避免它們：**

1. ✅ **對於棕地始終執行 document-project** - 稍後節省上下文問題
2. ✅ **為複雜工作流程使用新聊天** - 防止幻覺
3. ✅ **在工作流程之前驗證檔案存在** - 檢查 PRD、史詩、故事存在
4. ✅ **首先閱讀代理選單** - 確認代理有工作流程
5. ✅ **如果不確定，從更簡單的軌道開始** - 易於升級（快速流程 → BMad 方法）
6. ✅ **保持狀態檔案更新** - 需要時手動更新
7. ✅ **在史詩之後執行回顧** - 儘早發現問題
8. ✅ **遵循階段順序** - 不要跳過必需的階段

---

## 相關文件

- **[規模自適應系統](./scale-adaptive-system.md)** - 理解軌道和複雜性
- **[快速規格流程](./quick-spec-flow.md)** - 快速流程的快速通道
- **[快速入門指南](./quick-start.md)** - 開始使用 BMM
- **[術語表](./glossary.md)** - 關鍵術語
- **[常見問題](./faq.md)** - 常見問題
- **[工作流程文件](./README.md#-workflow-guides)** - 完整的工作流程參考

---

## 支援和資源

**社群：**

- [Discord](https://discord.gg/gk8jAdXWmj) - #general-dev、#bugs-issues
- [GitHub Issues](https://github.com/bmad-code-org/BMAD-METHOD/issues)
- [YouTube 頻道](https://www.youtube.com/@BMadCode)

**文件：**

- [測試架構師指南](./test-architecture.md) - 全面的測試策略
- [BMM 模組 README](../README.md) - 完整的模組和工作流程參考

---

_棕地開發是關於理解和尊重現有的東西，同時深思熟慮地擴展它。_
