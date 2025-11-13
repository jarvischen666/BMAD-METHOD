# BMM 實現工作流 (第 4 階段)

**閱讀時間:** ~8 分鐘

## 概述

第 4 階段 (實現) 工作流使用**故事中心工作流**管理迭代衝刺式開發週期，其中每個故事都從建立到完成都會經歷定義的生命週期。

**關鍵原則:** 一次一個故事，在開始下一個故事之前將其完整推進整個生命週期。

---

## 第 4 階段工作流生命週期

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#fff','primaryTextColor':'#000','primaryBorderColor':'#000','lineColor':'#000','fontSize':'16px','fontFamily':'arial'}}}%%
graph TB
    subgraph Setup["<b>衝刺設置 - 運行一次</b>"]
        direction TB
        SprintPlanning["<b>SM: sprint-planning</b><br/>初始化衝刺狀態文件"]
    end

    subgraph EpicCycle["<b>史詩週期 - 每個史詩重複</b>"]
        direction TB
        EpicContext["<b>SM: epic-tech-context</b><br/>生成史詩技術指導"]
        ValidateEpic["<b>SM: validate-epic-tech-context</b><br/>(可選驗證)"]

        EpicContext -.->|可選| ValidateEpic
        ValidateEpic -.-> StoryLoopStart
        EpicContext --> StoryLoopStart[開始故事循環]
    end

    subgraph StoryLoop["<b>故事生命週期 - 每個故事重複</b>"]
        direction TB

        CreateStory["<b>SM: create-story</b><br/>從隊列建立下一個故事"]
        ValidateStory["<b>SM: validate-create-story</b><br/>(可選驗證)"]
        StoryContext["<b>SM: story-context</b><br/>組合動態上下文"]
        StoryReady["<b>SM: story-ready-for-dev</b><br/>標記為準備就緒，無需上下文"]
        ValidateContext["<b>SM: validate-story-context</b><br/>(可選驗證)"]
        DevStory["<b>DEV: develop-story</b><br/>通過測試實現"]
        CodeReview["<b>DEV: code-review</b><br/>資深開發人員審查"]
        StoryDone["<b>DEV: story-done</b><br/>標記完成，推進隊列"]

        CreateStory -.->|可選| ValidateStory
        ValidateStory -.-> StoryContext
        CreateStory --> StoryContext
        CreateStory -.->|替代方案| StoryReady
        StoryContext -.->|可選| ValidateContext
        ValidateContext -.-> DevStory
        StoryContext --> DevStory
        StoryReady -.-> DevStory
        DevStory --> CodeReview
        CodeReview -.->|需要修復| DevStory
        CodeReview --> StoryDone
        StoryDone -.->|下一個故事| CreateStory
    end

    subgraph EpicClose["<b>史詩完成</b>"]
        direction TB
        Retrospective["<b>SM: epic-retrospective</b><br/>史詩後經驗教訓"]
    end

    subgraph Support["<b>支持工作流</b>"]
        direction TB
        CorrectCourse["<b>SM: correct-course</b><br/>處理衝刺中期的變更"]
        WorkflowStatus["<b>任何代理: workflow-status</b><br/>檢查下一步是什麼"]
    end

    Setup --> EpicCycle
    EpicCycle --> StoryLoop
    StoryLoop --> EpicClose
    EpicClose -.->|下一個史詩| EpicCycle
    StoryLoop -.->|如果出現問題| CorrectCourse
    StoryLoop -.->|隨時| WorkflowStatus
    EpicCycle -.->|隨時| WorkflowStatus

    style Setup fill:#e3f2fd,stroke:#1565c0,stroke-width:3px,color:#000
    style EpicCycle fill:#c5e1a5,stroke:#33691e,stroke-width:3px,color:#000
    style StoryLoop fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style EpicClose fill:#ffcc80,stroke:#e65100,stroke-width:3px,color:#000
    style Support fill:#fff3e0,stroke:#e65100,stroke-width:3px,color:#000

    style SprintPlanning fill:#90caf9,stroke:#0d47a1,stroke-width:2px,color:#000
    style EpicContext fill:#aed581,stroke:#1b5e20,stroke-width:2px,color:#000
    style ValidateEpic fill:#c5e1a5,stroke:#33691e,stroke-width:1px,color:#000
    style CreateStory fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style ValidateStory fill:#e1bee7,stroke:#6a1b9a,stroke-width:1px,color:#000
    style StoryContext fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style StoryReady fill:#ce93d8,stroke:#4a148c,stroke-width:2px,color:#000
    style ValidateContext fill:#e1bee7,stroke:#6a1b9a,stroke-width:1px,color:#000
    style DevStory fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px,color:#000
    style CodeReview fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px,color:#000
    style StoryDone fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px,color:#000
    style Retrospective fill:#ffb74d,stroke:#e65100,stroke-width:2px,color:#000
```

---

## 快速參考

| 工作流                         | 代理 | 時間                             | 目的                                       |
| ------------------------------ | ---- | -------------------------------- | ------------------------------------------ |
| **sprint-planning**            | SM   | 第 4 階段開始時運行一次          | 初始化衝刺追蹤文件                         |
| **epic-tech-context**          | SM   | 每個史詩                         | 生成史詩特定的技術指導                     |
| **validate-epic-tech-context** | SM   | 在 epic-tech-context 後可選     | 針對檢查清單驗證技術規格                   |
| **create-story**               | SM   | 每個故事                         | 從史詩積壓中建立下一個故事                 |
| **validate-create-story**      | SM   | 在 create-story 後可選          | 獨立驗證故事草稿                           |
| **story-context**              | SM   | 每個故事可選                     | 組合動態故事上下文 XML                     |
| **validate-story-context**     | SM   | 在 story-context 後可選         | 針對檢查清單驗證故事上下文                 |
| **story-ready-for-dev**        | SM   | 每個故事可選                     | 標記故事準備就緒，無需生成上下文           |
| **develop-story**              | DEV  | 每個故事                         | 通過測試實現故事                           |
| **code-review**                | DEV  | 每個故事                         | 資深開發人員品質審查                       |
| **story-done**                 | DEV  | 每個故事                         | 標記完成並推進隊列                         |
| **epic-retrospective**         | SM   | 史詩完成後                       | 回顧經驗教訓並提取見解                     |
| **correct-course**             | SM   | 當問題出現時                     | 處理重大的衝刺中期變更                     |
| **workflow-status**            | Any  | 隨時                             | 檢查「我現在應該做什麼?」                  |

---

## 代理角色

### SM (Scrum Master) - 主要實現編排者

**工作流:** sprint-planning, epic-tech-context, validate-epic-tech-context, create-story, validate-create-story, story-context, validate-story-context, story-ready-for-dev, epic-retrospective, correct-course

**責任:**

- 初始化和維護衝刺追蹤
- 生成技術上下文 (史詩和故事級別)
- 用可選驗證編排故事生命週期
- 標記故事為開發準備就緒
- 處理路線更正
- 促進回顧

### DEV (開發人員) - 實現和品質

**工作流:** develop-story, code-review, story-done

**責任:**

- 通過測試實現故事
- 執行資深開發人員代碼審查
- 標記故事完成並推進隊列
- 確保品質和符合標準

---

## 故事生命週期狀態

故事在衝刺狀態文件中經過這些狀態:

1. **待做** - 故事已識別但未開始
2. **進行中** - 故事正在實現 (create-story → story-context → dev-story)
3. **等待審查** - 實現完成，等待代碼審查
4. **完成** - 已接受並完成

---

## 典型衝刺流程

### 衝刺 0 (規劃階段)

- 完成第 1-3 階段 (分析、規劃、解決方案)
- PRD/GDD + 架構 + 史詩準備就緒

### 衝刺 1+ (實現階段)

**第 4 階段開始:**

1. SM 運行 `sprint-planning` (運行一次)

**每個史詩:**

1. SM 運行 `epic-tech-context`
2. SM 可選運行 `validate-epic-tech-context`

**每個故事 (重複直到史詩完成):**

1. SM 運行 `create-story`
2. SM 可選運行 `validate-create-story`
3. SM 運行 `story-context` 或 `story-ready-for-dev` (選擇一個)
4. SM 可選運行 `validate-story-context` (如果使用了 story-context)
5. DEV 運行 `develop-story`
6. DEV 運行 `code-review`
7. 如果代碼審查通過: DEV 運行 `story-done`
8. 如果代碼審查發現問題: DEV 在 `develop-story` 中修復，然後回到代碼審查

**史詩完成後:**

- SM 運行 `epic-retrospective`
- 移至下一個史詩 (從 `epic-tech-context` 重新開始)

**根據需要:**

- 隨時運行 `workflow-status` 以檢查進度
- 如果需要重大變更，運行 `correct-course`

---

## 關鍵原則

### 一次一個故事

完成每個故事的完整生命週期後再開始下一個。這可以防止上下文切換並確保品質。

### 史詩級別的技術上下文

使用 `epic-tech-context` 為每個史詩 (不是每個故事) 生成詳細的技術指導。這在沒有前期過度規劃的情況下提供及時的架構。

### 故事上下文 (可選)

使用 `story-context` 為每個故事組合聚焦的上下文 XML，從 PRD、架構、史詩上下文和代碼庫文檔中提取。或者，使用 `story-ready-for-dev` 將故事標記為準備就緒，無需生成上下文 XML。

### 品質門控

每個故事在標記為完成前都要經過 `code-review`。沒有例外。

### 連續追蹤

`sprint-status.yaml` 文件是所有實現進度的唯一可信來源。

---

## 常見模式

### 第 0-1 級 (快速流程)

```
技術規格 (PM)
  → sprint-planning (SM)
  → 故事循環 (SM/DEV)
```

### 第 2-4 級 (BMad 方法 / 企業級)

```
PRD + 架構 (PM/架構師)
  → solutioning-gate-check (架構師)
  → sprint-planning (SM, 運行一次)
  → [每個史詩]:
      epic-tech-context (SM)
      → 故事循環 (SM/DEV)
      → epic-retrospective (SM)
  → [下一個史詩]
```

---

## 相關文檔

- [第 2 階段: 規劃工作流](./workflows-planning.md)
- [第 3 階段: 解決方案工作流](./workflows-solutioning.md)
- [快速規格流程](./quick-spec-flow.md) - 第 0-1 級快速通道
- [規模自適應系統](./scale-adaptive-system.md) - 理解項目級別

---

## 故障排除

**問: 我應該接下來運行哪個工作流?**
答: 運行 `workflow-status` - 它讀取衝刺狀態文件並告訴你確切要做什麼。

**問: 故事在實現中期需要重大變更?**
答: 運行 `correct-course` 以分析影響並適當地路由。

**問: 我需要為每個故事運行 epic-tech-context 嗎?**
答: 不! 每個史詩運行一次，不是每個故事。使用 `story-context` 或 `story-ready-for-dev` 為每個故事代替。

**問: 我必須為每個故事使用 story-context 嗎?**
答: 不，這是可選的。你可以使用 `story-ready-for-dev` 將故事標記為準備就緒，無需生成上下文 XML。

**問: 我可以並行處理多個故事嗎?**
答: 不推薦。完成一個故事的完整生命週期後再開始下一個。防止上下文切換並確保品質。

**問: 代碼審查發現問題怎麼辦?**
答: DEV 運行 `develop-story` 進行修復，重新運行測試，然後再次運行 `code-review` 直到通過。

**問: 我何時運行驗證?**
答: 驗證是可選的品質門控。當你想在進行之前對史詩技術規格、故事草稿或故事上下文進行獨立審查時，使用它們。

---

_第 4 階段實現 - 一次一個故事，做得正確。_
