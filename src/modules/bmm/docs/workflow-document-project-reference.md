# 文件項目工作流程 - 技術參考

**模塊：** BMM (BMAD 方法模塊)
**類型：** 動作工作流程 (文檔生成器)

---

## 目的

通過掃描代碼庫、架構和模式來分析和文檔化棕地項目，為 AI 輔助開發創建全面的參考文檔。生成主索引和多個根據項目結構和類型定製的文檔文件。

**v1.2.0 新增：** 具有掃描級別、可恢復性和邊寫邊寫模式的上下文安全架構，防止上下文耗盡。

---

## 主要功能

- **多項目類型支持**：支持網頁、後端、移動、CLI、遊戲、嵌入式、數據、基礎設施、庫、桌面和擴展項目
- **多部分檢測**：自動檢測和文檔化具有單獨客户端/服務器或多個服務的項目
- **三個掃描級別**（v1.2.0 新增）：快速 (2-5 分鐘)、深度 (10-30 分鐘)、詳盡 (30-120 分鐘)
- **可恢復性**（v1.2.0 新增）：中斷和恢復工作流程而不丟失進度
- **邊寫邊寫**（v1.2.0 新增）：文檔立即寫入以防止上下文耗盡
- **智能批處理**（v1.2.0 新增）：基於子文件夾的深度/詳盡掃描處理
- **數據驅動分析**：使用基於 CSV 的項目類型檢測和文檔需求
- **全面掃描**：分析 API、數據模型、UI 組件、配置、安全模式等
- **架構匹配**：將項目與解決方案註冊表中的 170+ 架構模板匹配
- **棕地 PRD 就緒**：生成專門為 AI 代理規劃新功能設計的文檔

---

## 調用方式

```bash
workflow document-project
```

或從 BMAD CLI：

```bash
/bmad:bmm:workflows:document-project
```

---

## 掃描級別 (v1.2.0 新增)

選擇適合您需求的掃描深度：

### 1. 快速掃描 (默認)

**持續時間：** 2-5 分鐘
**功能：** 基於模式的分析，不讀取源文件
**讀取：** 配置文件、包清單、目錄結構、README
**適用場景：**

- 需要快速的項目概覽
- 初步了解項目結構
- 計劃更深層次分析前的後續步驟

**不讀取：** 源代碼文件 (*.js, *.ts, *.py, *.go 等)

### 2. 深度掃描

**持續時間：** 10-30 分鐘
**功能：** 根據項目類型讀取關鍵目錄中的文件
**讀取：** 文檔需求定義的關鍵路徑中的文件
**適用場景：**

- 為棕地 PRD 創建全面文檔
- 需要對關鍵領域進行詳細分析
- 需要在深度和速度之間取得平衡

**示例：** 對於網頁應用，讀取 controllers/、models/、components/，但不讀取每個實用程序文件

### 3. 詳盡掃描

**持續時間：** 30-120 分鐘
**功能：** 讀取項目中的所有源文件
**讀取：** 每個源文件（排除 node_modules、dist、build、.git）
**適用場景：**

- 需要完整的項目分析
- 遷移規劃需要充分的理解
- 整個代碼庫的詳細審計
- 深入的技術債務評估

**注意：** 深度挖掘模式始終使用詳盡掃描（無選擇）

---

## 可恢復性 (v1.2.0 新增)

工作流程可以中斷並恢復而不丟失進度：

- **狀態跟蹤：** 進度保存在 `project-scan-report.json` 中
- **自動檢測：** 工作流程檢測不完整的運行 (<24 小時前)
- **恢復提示：** 選擇恢復或重新開始
- **逐步恢復：** 從中斷的確切步驟恢復
- **存檔：** 舊狀態文件自動存檔

**示例恢復流程：**

```
> workflow document-project

I found an in-progress workflow state from 2025-10-11 14:32:15.

Current Progress:
- Mode: initial_scan
- Scan Level: deep
- Completed Steps: 5/12
- Last Step: step_5

Would you like to:
1. Resume from where we left off - Continue from step 6
2. Start fresh - Archive old state and begin new scan
3. Cancel - Exit without changes

Your choice [1/2/3]:
```

---

## 功能說明

### 分步過程

1. **檢測項目結構** - 識別項目是單部分還是多部分 (客戶端/服務器等)
2. **分類項目類型** - 與 12 種項目類型匹配 (網頁、後端、移動等)
3. **發現文檔** - 查找現有的 README、CONTRIBUTING、ARCHITECTURE 文件
4. **分析技術棧** - 解析包文件、識別框架、版本、依賴關係
5. **條件掃描** - 根據項目類型需求執行目標分析：
   - API 路由和端點
   - 數據庫模型和模式
   - 狀態管理模式
   - UI 組件庫
   - 配置和安全
   - CI/CD 和部署配置
6. **生成源代碼樹** - 創建帶有關鍵路徑的註釋目錄結構
7. **提取開發說明** - 文檔化設置、構建、運行和測試命令
8. **創建架構文檔** - 使用匹配的模板生成詳細架構
9. **構建主索引** - 創建全面的 index.md 作為主要 AI 檢索源
10. **驗證輸出** - 運行 140+ 點檢查表確保完整性

### 輸出文件

**單部分項目：**

- `index.md` - 主索引
- `project-overview.md` - 執行摘要
- `architecture.md` - 詳細架構
- `source-tree-analysis.md` - 註釋目錄樹
- `component-inventory.md` - 組件目錄 (如適用)
- `development-guide.md` - 本地開發說明
- `api-contracts.md` - API 文檔 (如適用)
- `data-models.md` - 數據庫模式 (如適用)
- `deployment-guide.md` - 部署過程 (可選)
- `contribution-guide.md` - 貢獻指南 (可選)
- `project-scan-report.json` - 可恢復性狀態文件 (v1.2.0 新增)

**多部分項目 (如客戶端 + 服務器)：**

- `index.md` - 帶有部分導航的主索引
- `project-overview.md` - 多部分摘要
- `architecture-{part_id}.md` - 各部分架構文檔
- `source-tree-analysis.md` - 完整樹及部分註釋
- `component-inventory-{part_id}.md` - 各部分組件
- `development-guide-{part_id}.md` - 各部分開發指南
- `integration-architecture.md` - 部分如何通信
- `project-parts.json` - 機器可讀元數據
- `project-scan-report.json` - 可恢復性狀態文件 (v1.2.0 新增)
- 各部分的其他條件文件 (API、數據模型等)

---

## 數據文件

工作流程使用單個綜合 CSV 文件：

**documentation-requirements.csv** - 完整項目分析指南

- 位置：`/{bmad_folder}/bmm/workflows/document-project/documentation-requirements.csv`
- 12 種項目類型 (網頁、移動、後端、cli、庫、桌面、遊戲、數據、擴展、基礎設施、嵌入式)
- 24 列組合：
  - **檢測列**：`project_type_id`、`key_file_patterns` (從代碼庫識別項目類型)
  - **需求列**：`requires_api_scan`、`requires_data_models`、`requires_ui_components` 等
  - **模式列**：`critical_directories`、`test_file_patterns`、`config_patterns` 等
- 自包含：所有項目檢測和掃描需求在一個文件中
- 架構模式從技術棧推斷 (無需外部註冊表)

---

## 使用案例

### 主要使用案例：棕地 PRD 創建

運行此工作流程後，將生成的 `index.md` 用作棕地 PRD 工作流程的輸入：

```
用戶："我想添加一個新的儀表板功能"
PRD 工作流程：加載 docs/index.md
→ 理解現有架構
→ 識別可重用組件
→ 規劃與現有 API 的集成
→ 創建具有上下文的 PRD 及史詩和故事
```

### 其他使用案例

- **新開發人員入職** - 全面的項目文檔
- **架構審查** - 結構化現有系統分析
- **技術債務評估** - 識別模式和反模式
- **遷移規劃** - 重構前了解當前狀態

---

## 需求

### 推薦輸入 (可選)

- 項目根目錄 (默認為當前目錄)
- README.md 或類似文檔 (如果存在則自動發現)
- 用戶對關鍵領域的指導 (工作流程將詢問)

### 使用的工具

- 文件系統掃描 (Glob、Read、Grep)
- 代碼分析
- Git 存儲庫分析 (可選)

---

## 配置

### 默認輸出位置

文件保存到：`{output_folder}` (來自 config.yaml)

默認：項目根目錄中的 `/docs/` 文件夾

### 自定義

- 修改 `documentation-requirements.csv` 調整項目類型的掃描模式
- 將新的項目類型添加到 `project-types.csv`
- 將新的架構模板添加到 `registry.csv`

---

## 示例：多部分網頁應用

**輸入：**

```
my-app/
├── client/     # React 前端
├── server/     # Express 後端
└── README.md
```

**檢測結果：**

- 存儲庫類型：Monorepo
- 部分 1：client (web/React)
- 部分 2：server (backend/Express)

**輸出 (10+ 個文件)：**

```
docs/
├── index.md
├── project-overview.md
├── architecture-client.md
├── architecture-server.md
├── source-tree-analysis.md
├── component-inventory-client.md
├── development-guide-client.md
├── development-guide-server.md
├── api-contracts-server.md
├── data-models-server.md
├── integration-architecture.md
└── project-parts.json
```

---

## 示例：簡單 CLI 工具

**輸入：**

```
hello-cli/
├── main.go
├── go.mod
└── README.md
```

**檢測結果：**

- 存儲庫類型：Monolith
- 部分 1：main (cli/Go)

**輸出 (4 個文件)：**

```
docs/
├── index.md
├── project-overview.md
├── architecture.md
└── source-tree-analysis.md
```

---

## 深度挖掘模式

### 什麼是深度挖掘模式？

當您在已有文檔的項目上運行工作流程時，您將看到一個選擇：

1. **重新掃描整個項目** - 使用最新更改更新所有文檔
2. **深度挖掘特定區域** - 為特定功能/模塊/文件夾生成詳盡文檔
3. **取消** - 保留現有文檔

深度挖掘模式執行**詳細的逐文件分析**特定區域，完整地讀取每個文件並文檔化：

- 所有導出及其完整簽名
- 所有導入和依賴關係
- 依賴圖和數據流
- 代碼模式和實現
- 測試覆蓋和策略
- 集成點
- 重用機會

### 何時使用深度挖掘模式

- **實現功能前** - 深度挖掘您將修改的區域
- **架構審查期間** - 深度挖掘複雜模塊
- **代碼理解** - 深度挖掘代碼庫的陌生部分
- **創建 PRD 時** - 深度挖掘受新功能影響的區域

### 深度挖掘過程

1. 工作流程檢測現有 `index.md`
2. 提供深度挖掘選項
3. 根據項目結構建議區域：
   - API 路由組
   - 功能模塊
   - UI 組件區域
   - 服務/業務邏輯
4. 選擇區域或指定自定義路徑
5. 工作流程讀取該區域中的每個文件
6. 生成 `deep-dive-{area-name}.md` 及詳細分析
7. 使用深度挖掘文檔鏈接更新 `index.md`
8. 提供進行另一個深度挖掘或完成的選項

### 深度挖掘輸出示例

**docs/deep-dive-dashboard-feature.md：**

- 完整文件清單 (47 個文件分析)
- 每個導出及其簽名
- 依賴圖
- 數據流分析
- 集成點
- 測試覆蓋
- 相關代碼引用
- 實現指導
- 詳細文檔化的 ~3,000 LOC

### 漸進深度挖掘

您可以隨著時間推移深度挖掘多個區域：

- 首次運行：掃描整個項目 → 生成 index.md
- 第二次運行：深度挖掘儀表板功能
- 第三次運行：深度挖掘 API 層
- 第四次運行：深度挖掘身份驗證系統

所有深度挖掘文檔都從主索引鏈接。

---

## 驗證

工作流程包括涵蓋以下內容的綜合 160+ 點檢查表：

- 項目檢測準確性
- 技術棧完整性
- 代碼庫掃描徹底性
- 架構文檔質量
- 多部分處理 (如適用)
- 棕地 PRD 準備就緒
- 深度挖掘完整性 (如適用)

---

## 完成後的後續步驟

1. **審查** `docs/index.md` - 您的主文檔索引
2. **驗證** - 檢查生成的文檔準確性
3. **用於 PRD** - 將棕地 PRD 工作流程指向 index.md
4. **維護** - 當架構發生重大變化時重新運行工作流程

---

## 文件結構

```
document-project/
├── workflow.yaml                    # 工作流程配置
├── instructions.md                  # 逐步工作流程邏輯
├── checklist.md                     # 驗證標準
├── documentation-requirements.csv   # 項目類型掃描模式
├── templates/                       # 輸出模板
│   ├── index-template.md
│   ├── project-overview-template.md
│   └── source-tree-template.md
└── README.md                        # 本文件
```

---

## 故障排除

**問題：項目類型未正確檢測**

- 解決方案：工作流程將要求確認；手動選擇正確類型

**問題：缺少關鍵信息**

- 解決方案：在提示時提供額外上下文；重新運行特定分析步驟

**問題：多部分檢測遺漏了一部分**

- 解決方案：當要求確認部分時，指定缺失部分及其路徑

**問題：架構模板不匹配**

- 解決方案：檢查 registry.csv；可能需要添加新模板或調整匹配標準

---

## v1.2.0 中的架構改進

### 上下文安全設計

工作流程現在使用邊寫邊寫架構：

- 文檔立即寫入磁盤 (不在內存中積累)
- 詳細的發現在寫入後清除 (只保留摘要)
- 狀態跟蹤支持從任何步驟恢復
- 批處理策略防止大型項目的上下文耗盡

### 批處理策略

對於深度/詳盡掃描：

- 一次處理一個子文件夾
- 讀取文件 → 提取信息 → 寫輸出 → 驗證 → 清除上下文
- 主要關注是文件大小 (不是數量)
- 在狀態文件中跟蹤批次以實現可恢復性

### 狀態文件格式

優化的 JSON (無漂亮打印)：

```json
{
  "workflow_version": "1.2.0",
  "timestamps": {...},
  "mode": "initial_scan",
  "scan_level": "deep",
  "completed_steps": [...],
  "current_step": "step_6",
  "findings": {"summary": "only"},
  "outputs_generated": [...],
  "resume_instructions": "..."
}
```

---

**相關文檔：**

- [棕地開發指南](./brownfield-guide.md)
- [實現工作流程](./workflows-implementation.md)
- [規模自適應系統](./scale-adaptive-system.md)
