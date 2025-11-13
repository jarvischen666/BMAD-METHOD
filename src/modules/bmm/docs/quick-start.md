# BMad Method V6 快速入門指南

開始使用 BMad Method v6 進行您的新綠地項目。本指南引導您通過 AI 驅動的工作流程從頭開始構建軟體。

## TL;DR - 快速路徑

1. **安裝**: `npx bmad-method@alpha install`
2. **初始化**: 加載分析師代理 → 執行 "workflow-init"
3. **計劃**: 加載 PM 代理 → 執行 "prd"（或用於小項目的 "tech-spec"）
4. **架構**: 加載架構師代理 → 執行 "create-architecture"（僅 10+ 故事）
5. **構建**: 加載 SM 代理 → 為每個故事執行工作流程 → 加載 DEV 代理 → 實現
6. **始終使用新聊天** 為每個工作流程使用新聊天以避免幻覺

---

## 什麼是 BMad Method？

BMad Method (BMM) 幫助您通過與專門 AI 代理的引導工作流程構建軟體。該過程遵循四個階段：

1. **階段 1: 分析**（可選）- 頭腦風暴、研究、產品簡報
2. **階段 2: 計劃**（必需）- 建立您的需求（技術規格或 PRD）
3. **階段 3: 解決方案**（取決於軌道）- 為 BMad Method 和企業軌道設計架構
4. **階段 4: 實現**（必需）- 按 Epic 逐個故事構建您的軟體

## 安裝

```bash
# 將 v6 Alpha 安裝到您的項目
npx bmad-method@alpha install
```

互動式安裝程式將引導您完成設置，並創建一個 `{bmad_folder}/` 文件夾，其中包含所有代理和工作流程。

---

## 開始使用

### 步驟 1: 初始化您的工作流程

1. **在您的 IDE 中加載分析師代理** - 查看 [docs/ide-info](https://github.com/bmad-code-org/BMAD-METHOD/tree/main/docs/ide-info) 中的 IDE 特定說明以了解如何激活代理：
   - [Claude Code](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/ide-info/claude-code.md)
   - [VS Code/Cursor/Windsurf](https://github.com/bmad-code-org/BMAD-METHOD/tree/main/docs/ide-info) - 檢查您的 IDE 文件夾
   - 也支持其他 IDE
2. **等待代理的菜單** 出現
3. **告訴代理**: "Run workflow-init" 或輸入 "\*workflow-init" 或選擇菜單項目編號

#### workflow-init 期間發生什麼？

工作流程是 V6 中的互動過程，取代了之前版本的任務和模板。工作流程有許多類型，您甚至可以使用 BMad Builder 模塊創建自己的工作流程。對於 BMad Method，您將與專家設計的工作流程互動，旨在與您協作以從您和 LLM 中獲得最佳結果。

在 workflow-init 期間，您將描述：

- 您的項目及其目標
- 是否存在現有程式碼庫或這是一個新項目
- 一般大小和複雜度（您可以稍後調整這個）

#### 計劃軌道

根據您的描述，工作流程將建議一個軌道，您可以從以下選項中選擇：

**三個計劃軌道：**

- **快速流程** - 快速實現（僅技術規格）- 錯誤修復、簡單功能、清晰範圍（通常 1-15 個故事）
- **BMad Method** - 完整計劃（PRD + 架構 + UX）- 產品、平台、複雜功能（通常 10-50+ 個故事）
- **企業方法** - 擴展計劃（BMad Method + 安全性/DevOps/測試）- 企業需求、合規性、多租戶（通常 30+ 個故事）

**注意**：故事計數是指導，而不是定義。軌道根據計劃需求選擇，而不是故事數學。

#### 創建什麼？

確認您的軌道後，`bmm-workflow-status.yaml` 文件將在您的項目文檔文件夾中創建（假設默認安裝位置）。此文件跟蹤您通過所有階段的進度。

**重要注意：**

- 每個軌道都有通過各階段的不同路徑
- 當您工作時，故事計數仍然可以根據整體複雜度改變
- 對於本指南，我們將假設一個 BMad Method 軌道項目
- 此工作流程將引導您完成階段 1（可選）、階段 2（必需）和階段 3（BMad Method 和企業軌道必需）

### 步驟 2: 完成階段 1-3

workflow-init 完成後，您將完成計劃階段。**重要：為每個工作流程使用新聊天以避免上下文限制。**

#### 檢查您的狀態

如果您不確定下一步該做什麼：

1. 在新聊天中加載任何代理
2. 要求 "workflow-status"
3. 代理將告訴您下一個建議或必需的工作流程

**示例回應：**

```
階段 1（分析）完全可選。所有工作流程都是可選的或建議的：
  - brainstorm-project - 可選
  - research - 可選
  - product-brief - 建議（但非必需）

下一個真正必需的步驟是：
  - PRD（產品需求文檔）在階段 2 - 計劃
  - 代理: pm
  - 命令: prd
```

#### 如何在階段 1-3 中運行工作流程

當代理告訴您運行工作流程（如 `prd`）時：

1. **啟動新聊天** 與指定的代理（例如 PM）- 查看 [docs/ide-info](https://github.com/bmad-code-org/BMAD-METHOD/tree/main/docs/ide-info) 以獲取您的 IDE 的特定說明
2. **等待菜單** 出現
3. **告訴代理** 使用以下任一格式運行它：
   - 輸入速記: `*prd`
   - 自然說出: "Let's create a new PRD"
   - 為 "create-prd" 選擇菜單編號

V6 中的代理對模糊菜單匹配非常擅長！

#### 快速參考：代理 → 文檔映射

對於 v4 用戶或那些想跳過 workflow-status 指導的人：

- **分析師** → 頭腦風暴、產品簡報
- **PM** → PRD（BMad Method/企業軌道）或技術規格（快速流程軌道）
- **UX 設計師** → UX 設計文檔（如果是 UI 重型）
- **架構師** → 架構（BMad Method/企業軌道）

#### 階段 2: 計劃 - 創建 PRD

**對於 BMad Method 和企業軌道：**

1. 在新聊天中加載 **PM 代理**
2. 告訴它運行 PRD 工作流程
3. 完成後，您將有：
   - **PRD.md** - 您的產品需求文檔
   - Epic 細分

**對於快速流程軌道：**

- 改用 **tech-spec** 代替 PRD（不需要架構）

#### 階段 2（可選）: UX 設計

如果您的項目有用戶界面：

1. 在新聊天中加載 **UX 設計師代理**
2. 告訴它運行 UX 設計工作流程
3. 完成後，運行驗證以確保 Epics 文件保持更新

#### 階段 3: 架構

**對於 BMad Method 和企業軌道：**

1. 在新聊天中加載 **架構師代理**
2. 告訴它運行 create-architecture 工作流程
3. 完成後，運行驗證以確保 Epics 文件保持更新

#### 階段 3: 解決方案門控檢查（強烈建議）

一旦架構完成：

1. 在新聊天中加載 **架構師代理**
2. 告訴它運行 "solutioning-gate-check"
3. 這驗證了所有計劃文檔的連貫性（PRD、UX、架構、Epics）
4. 這在 v4 中被稱為 "PO Master Checklist"

**為什麼運行這個？** 它確保在您開始構建之前所有計劃資產都正確對齊。

#### 上下文管理提示

- **使用 200k+ 上下文模型** 以獲得最佳結果（Claude Sonnet 4.5、GPT-4 等）
- **每個工作流程使用新聊天** - 頭腦風暴、簡報、研究和 PRD 生成都是上下文密集的
- **不需要文檔分片** - 與 v4 不同，您無需分割文檔
- **Web Bundles 即將推出** - 將幫助為具有有限計畫的用戶節省 LLM 令牌

### 步驟 3: 開始構建（階段 4 - 實現）

計劃和架構完成後，您將移至階段 4。**重要：以下每個工作流程都應在新聊天中運行以避免上下文限制和幻覺。**

#### 3.1 初始化衝刺計劃

1. **啟動新聊天** 與 **SM（Scrum Master）代理**
2. 等待菜單出現
3. 告訴代理："Run sprint-planning"
4. 這將創建您的 `sprint-status.yaml` 文件，該文件跟蹤所有 epics 和故事

#### 3.2 創建 Epic 上下文（可選但建議）

1. **啟動新聊天** 與 **SM 代理**
2. 等待菜單
3. 告訴代理："Run epic-tech-context"
4. 這為當前 epic 創建技術上下文，然後再起草故事

#### 3.3 起草您的第一個故事

1. **啟動新聊天** 與 **SM 代理**
2. 等待菜單
3. 告訴代理："Run create-story"
4. 這從 epic 起草故事文件

#### 3.4 添加故事上下文（可選但建議）

1. **啟動新聊天** 與 **SM 代理**
2. 等待菜單
3. 告訴代理："Run story-context"
4. 這為故事創建實現特定的技術上下文

#### 3.5 實現故事

1. **啟動新聊天** 與 **DEV 代理**
2. 等待菜單
3. 告訴代理："Run dev-story"
4. DEV 代理將實現故事並更新衝刺狀態

#### 3.6 檢查代碼（可選但建議）

1. **啟動新聊天** 與 **DEV 代理**
2. 等待菜單
3. 告訴代理："Run code-review"
4. DEV 代理執行質量驗證（這在 v4 中被稱為 QA）

### 步驟 4: 繼續進行

對於每個後續故事，使用 **新聊天** 重複以下週期進行每個工作流程：

1. **新聊天** → SM 代理 → "Run create-story"
2. **新聊天** → SM 代理 → "Run story-context"
3. **新聊天** → DEV 代理 → "Run dev-story"
4. **新聊天** → DEV 代理 → "Run code-review"（可選但建議）

完成 epic 中的所有故事後：

1. **啟動新聊天** 與 **SM 代理**
2. 告訴代理："Run retrospective"

**為什麼使用新聊天？** 上下文密集的工作流程如果您在同一聊天中繼續發送命令可能會導致幻覺。開始新聊天可確保代理對每個工作流程具有最大的上下文容量。

---

## 理解代理

每個代理是一個專門的 AI 角色：

- **分析師** - 初始化工作流程並跟蹤進度
- **PM** - 建立需求和規格
- **UX 設計師** - 如果您的項目有前端 - 此設計師將幫助生成工件、提出模擬更新，並與您一起設計出色的外觀和感覺，您可以指導它。
- **架構師** - 設計系統架構
- **SM（Scrum Master）** - 管理衝刺並建立故事
- **DEV** - 實現代碼並檢查工作

## 工作流程如何工作

1. **加載代理** - 在您的 IDE 中打開代理文件以激活它
2. **等待菜單** - 代理將呈現其可用的工作流程
3. **告訴代理要運行什麼** - 說 "Run [workflow-name]"
4. **遵循提示** - 代理在每一步指導您

代理創建文檔，提出問題，並在整個過程中幫助您做出決定。

## 項目跟蹤文件

BMad 創建兩個文件來跟蹤您的進度：

**1. bmm-workflow-status.yaml**

- 顯示您所在的階段以及下一步是什麼
- 由 workflow-init 創建
- 當您通過階段時自動更新

**2. sprint-status.yaml**（僅限階段 4）

- 在實現期間跟蹤所有您的 epics 和故事
- 對於 SM 和 DEV 代理了解接下來要處理的內容至關重要
- 由 sprint-planning 工作流程創建
- 當故事進展時自動更新

**您無需手動編輯這些** - 代理在您工作時更新它們。

---

## 完整流程可視化

```mermaid
flowchart LR
    subgraph P1["階段 1（可選）<br/>分析"]
        direction TB
        A1[頭腦風暴]
        A2[研究]
        A3[簡報]
        A4[分析師]
        A1 ~~~ A2 ~~~ A3 ~~~ A4
    end

    subgraph P2["階段 2（必需）<br/>計劃"]
        direction TB
        B1[快速流程:<br/>技術規格]
        B2[Method/企業:<br/>PRD]
        B3[UX 可選]
        B4[PM, UX]
        B1 ~~~ B2 ~~~ B3 ~~~ B4
    end

    subgraph P3["階段 3（軌道相關）<br/>解決方案"]
        direction TB
        C1[Method/企業:<br/>架構]
        C2[門控檢查]
        C3[架構師]
        C1 ~~~ C2 ~~~ C3
    end

    subgraph P4["階段 4（必需）<br/>實現"]
        direction TB
        D1[每個 Epic:<br/>epic 上下文]
        D2[每個故事:<br/>建立故事]
        D3[故事上下文]
        D4[開發故事]
        D5[代碼檢查]
        D6[SM, DEV]
        D1 ~~~ D2 ~~~ D3 ~~~ D4 ~~~ D5 ~~~ D6
    end

    P1 --> P2
    P2 --> P3
    P3 --> P4

    style P1 fill:#bbf,stroke:#333,stroke-width:2px,color:#000
    style P2 fill:#bfb,stroke:#333,stroke-width:2px,color:#000
    style P3 fill:#ffb,stroke:#333,stroke-width:2px,color:#000
    style P4 fill:#fbf,stroke:#333,stroke-width:2px,color:#000
```

## 常見問題

**Q: 我總是需要架構嗎？**
A: 僅適用於 BMad Method 和企業軌道。快速流程項目直接從技術規格跳到實現。

**Q: 我以後可以改變我的計劃嗎？**
A: 是的！SM 代理有一個 "correct-course" 工作流程用於處理範圍變化。

**Q: 如果我想先進行頭腦風暴怎麼辦？**
A: 在運行 workflow-init 之前加載分析師代理並告訴它 "Run brainstorm-project"。

**Q: 為什麼我需要為每個工作流程使用新聊天？**
A: 上下文密集的工作流程如果連續運行可能會導致幻覺。新聊天可確保最大的上下文容量。

**Q: 我可以跳過 workflow-init 和 workflow-status 嗎？**
A: 是的，一旦您學習了流程。使用步驟 2 中的快速參考直接進入您需要的工作流程。

## 獲取幫助

- **在工作流程期間**: 代理用問題和解釋指導您
- **社區**: [Discord](https://discord.gg/gk8jAdXWmj) - #general-dev, #bugs-issues
- **完整指南**: [BMM Workflow Documentation](./README.md#-workflow-guides)
- **YouTube 教程**: [BMad Code Channel](https://www.youtube.com/@BMadCode)

---

## 關鍵要點

✅ **始終使用新聊天** - 為每個工作流程在新聊天中加載代理以避免上下文問題
✅ **讓 workflow-status 指導您** - 加載任何代理並在不確定下一步是什麼時要求狀態
✅ **軌道很重要** - 快速流程使用技術規格，BMad Method/企業需要 PRD 和架構
✅ **跟蹤是自動的** - 狀態文件自動更新，無需手動編輯
✅ **代理很靈活** - 使用菜單編號、快速鍵（\*prd）或自然語言

**準備開始構建？** 安裝 BMad，加載分析師，運行 workflow-init，讓代理指導您！
