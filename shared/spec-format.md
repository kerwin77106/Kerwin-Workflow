# Spec 共用格式（make-spec 與 just-do-it 的交接格式）

本檔是 `just-do-it-spec.md` 格式、歸檔規則、版控歸屬的**唯一正本**。
`/make-spec`（出口 A）與 `/just-do-it`（路徑 B／C 自產 spec）都照這裡寫，不要在指令檔裡另抄一份。

兩支指令直接以絕對路徑讀取本檔：`C:\Users\User\Desktop\Kerwin\crazyproject\Kerwin-Workflow\shared\spec-format.md`。repo 搬家時，要同步修改兩支指令裡的這個路徑。

---

## 1. just-do-it-spec.md 範本

寫在執行指令時的當前目錄。這個格式必須命中 /just-do-it 的「路徑 A：完整 Spec」判定（每個 chunk 有具體檔案路徑＋驗收條件）。

```markdown
# [任務名稱] — Just Do It Spec

**來源任務**：leave-revoke（英數小寫加連字號；/make-spec 寫進 INTERFACES.md「來源任務」欄的值必須和這裡相同，/just-do-it 自動回寫台帳靠它篩出本任務的項目）

## 目標
（一句話）

## 背景
（為什麼做、現況）

## 技術範圍
- 技術棧：
- 主要影響模組/檔案：

## 介面契約（鎖定，不可偏離）

### 既有介面（不可破壞）
| 類型 | 識別名 | 定義 | 備註 |
|------|--------|------|------|
| METHOD_SIGNATURE | LeaveService.apply(LeaveRequest):LeaveResponse | 既有請假申請入口 | 3 處呼叫端 |

### 本次新增／變更
| 類型 | 識別名 | 定義 | 狀態 |
|------|--------|------|------|
| METHOD_SIGNATURE | LeaveService.revoke(Long leaveId):void | 銷假 | 新增 |
| METHOD_SIGNATURE | LeaveService.apply(LeaveRequest, boolean urgent):LeaveResponse | 加急件參數 | ★變更：需同步修改 3 處呼叫端 |

### DTO 欄位定義
**LeaveRequest**
| 欄位 | 型別 | 可空 | 說明 |
|------|------|------|------|
| employeeId | Long | 否 | 員工 ID |

★ 所有 chunk 必須嚴格使用上表命名，不可自行發明類別名／方法名／欄位名。
★ 「既有介面（不可破壞）」區的簽名一律不准修改（標注★變更者除外）。
★ 若實作中發現契約有誤或不足 → 停止並回報，不要自行改名。

## Task Chunks

### Chunk 1: [名稱]
**目的**：
**需要新增/修改的檔案**：
- `src/main/java/.../LeaveService.java`（修改）— 說明
- `src/main/java/.../LeaveRevokeRequest.java`（新增）— 說明
**本 chunk 涉及的契約**：
- METHOD_SIGNATURE: LeaveService.revoke(Long leaveId):void
**必讀資料**：
- `src/main/java/.../LeaveService.java`（全檔）
- `docs/gap-analysis.md` 第 120–180 行（銷假段落）
**驗收條件**：
- [ ] 條件 1
**測試指令**：`./gradlew test --tests "*LeaveServiceTest"`
**相依**：無（可並行）/ Chunk N 完成後才開始

---

## 集中驗收（主線統一執行，chunk 不做）
- 起本機伺服器 → 登入 → 截圖：請假列表頁、銷假對話框
- 比對設計稿：`design/leave-page.js`

（沒有需要起伺服器、截圖、E2E 的驗收時，整節省略。）

## 整合驗收條件
- [ ] 契約比對：契約表每個識別名都出現在實作中且拼寫一致
- [ ] 「既有介面」區未被修改（標注★變更者除外，且其呼叫端已同步）
- [ ] 測試通過
- [ ] 不破壞現有功能
```

### 範本補充規則

- **契約類型**：OOP 後端 `ENTITY_CLASS`、`REPOSITORY_CLASS`、`SERVICE_INTERFACE`、`METHOD_SIGNATURE`、`DTO_CLASS`、`API_ENDPOINT`；函式導向 `MODULE_INTERFACE`、`FUNCTION_SIGNATURE`、`DATA_MODEL`；前端／全端 `PAGE_ROUTE`、`COMPONENT`、`I18N_NAMESPACE`、`I18N_KEY`、`STORE_SLICE`、`CONSTANT`。不夠用可延伸，沿用同一命名風格。
- **沒有跨 chunk 介面**：「介面契約」一節仍要保留，寫「無跨 chunk 介面」並說明原因（just-do-it 自產 spec 的小任務常見）。沒有既有介面或 DTO 時，對應小節可省略。
- **檔案清單的（新增）／（修改）標記必填**：/make-spec 步驟 5 靠它檢查路徑——標「修改」的檔案必須存在，標「新增」的檔案其父目錄必須存在。
- **必讀資料**（省 token 的關鍵）：只列本 chunk 真正需要讀的檔案，大檔要寫行號範圍。chunk agent 只讀這裡列的資料，不讀整份 spec、不讀整份參考文件。
  - 原因：agent 每次工具呼叫都會連同已讀內容一起計費，開頭讀進一份大文件，後面上百次呼叫都要帶著它（實測：12 個並行 agent 各自重讀 1186 行附錄與 5 萬字元設計稿，單一 agent 約 50 萬 tokens）。
  - 參考文件超過約 300 行、且各 chunk 只用到其中一部分時，由主線在施工前依 chunk 拆成小檔，放在 `.just-do-it/refs/chunk-{N}-*.md`，再把小檔路徑填進這一欄。
  - 介面契約與本 chunk 的規格會直接貼進 agent 的 prompt，不用列在這裡。
- **測試指令**：寫明本 chunk 要跑的那一條指令，只涵蓋本 chunk 新增或修改的測試，不寫完整測試指令。沒有可跑的測試時寫「無（由主線統一驗收）」。
- **集中驗收**：起伺服器、灌測試資料、登入、截圖、E2E、比對設計稿這類昂貴的驗收，一律寫在「集中驗收」一節，由主線在所有 chunk 完成後統一做一次，**不放進任何 chunk 的驗收條件**。需要共用腳本（例如起伺服器＋灌資料＋批次截圖）時，把寫腳本列成一個獨立 chunk。
- **`--tdd` 測試案例**：使用 `--tdd` 時，每個 chunk 在「驗收條件」後加這一節。spec 沒有時由 /just-do-it 在施工前補上（見 just-do-it.md 的 `--tdd` 模式）：

  ```markdown
  **測試案例**（--tdd）：
  - 測試檔：`path/to/XxxTest.java`（列入本 chunk 的檔案清單，參與檔案互斥檢查）
  - 案例：`test_空email應被拒絕` — 對應驗收條件 1
  - 預期紅燈原因：尚未實作 email 檢查，斷言失敗
  ```

  每條驗收條件至少對應一個測試案例；無法自動測試的 chunk（純樣式、設定檔、文件、需要真實外部服務）標 **`TDD 豁免：<原因>`**。

## 2. Chunk 切分硬規則

- **檔案互斥**：同一批次並行的 chunks，檔案清單必須互斥。兩個 chunk 要動同一檔案 → 合併成一個 chunk，或標相依錯開批次（並行編輯同一檔案，第二個 agent 的 Edit 會直接失敗）。
- **檔案清單完整明列**：每個 chunk 都要列出完整檔案清單，這是 /just-do-it 排批做互斥檢查的依據，不可省略。
- **單一職責**：每個 chunk 只做一件清楚定義的事。
- **最小化相依**：盡量讓 chunks 可以並行；有相依的標清楚。
- **每個 chunk 都有明確的驗收條件**，方便後續 Review。
- **每個 chunk 都有「必讀資料」與「測試指令」**，缺了 agent 就會自己去讀整份文件、自己判斷測試範圍。

## 3. 歸檔規則

歸檔位置：`docs/specs/_archive/just-do-it-spec-{YYYY-MM-DD}-{slug}.md`（目錄不存在就建立；不進版控）。

- **寫新 spec 前**：當前目錄已有 `just-do-it-spec.md`（上一輪的施工單）→ 先歸檔再寫新檔，不可無聲覆寫。
- **完工後**：任務完工就是施工單的生命終點，把 `just-do-it-spec.md` 歸檔。「完工」指 /just-do-it 報告沒有「需要人工處理」的項目；還有待處理項目時保留施工單，重跑才能走路徑 A。長期要留的內容不靠這份 spec：介面與已知落差寫進 `INTERFACES.md`、之後要做或待決定的事寫進 `TODO.md`、決策與踩坑交給 `/kb-capture`、改了什麼寫在 commit message。
- `INTERFACES.md`／`TODO.md` 不要引用施工單路徑（例如「施工規格見 `docs/specs/...`」），歸檔後就會失效。
- `.just-do-it/` 的 report 檔用完即棄，完工時提示使用者可刪除。

## 4. 版控歸屬

首次遇到未設定的專案時一併處理，並告知使用者。

- **進版控**（長存知識資產）：`CONTEXT.md`、`INTERFACES.md`、`docs/specs/` 底下的設計文件與需求規格。
  - 需求規格完工、待辦都轉進 `TODO.md` 後，就從 `docs/specs/` 移除（git 歷史仍在）。
  - 設計文件完工後，把檔頭狀態改成「已實作」。
- **加入 `.gitignore`**（單次任務的施工單與暫存物）：`just-do-it-spec.md`、`.just-do-it/`、`docs/specs/_archive/`。
