# Kerwin-Workflow — 專案規範

## 專案定位

Kerwin 的個人 Claude Code 工作流工具箱。核心流水線：

```
跟 Claude 討論 → /make-spec（規格精煉）→ /just-do-it（並行施工＋驗收全過時自動回寫台帳）
                                                  └ 自動回寫被跳過時 → /make-spec --close
```

取代已淘汰的 team-workflow plugin（Claude-Agent-Team repo，2026-07-29 uninstall）。
設計沿革與決策記錄見 README.md。

## Source of Truth 規範（重要）

- **本 repo 是正本**，安裝方式是**捷徑（symlink）**，改 repo 立即生效，不會漂移：

| 安裝位置 | 指向 repo |
|---------|----------|
| `~/.claude/commands/just-do-it.md` | `commands/just-do-it.md` |
| `~/.claude/commands/make-spec.md` | `commands/make-spec.md` |

- `shared/spec-format.md` 不另外安裝：兩支指令直接用絕對路徑讀 repo 裡的檔案。**repo 搬家時要同步改兩支指令裡的路徑**（搜尋 `shared\spec-format.md`）。
- **不要再用 `Copy-Item` 複製安裝**：複製到捷徑上可能把捷徑換成一般檔案，又回到兩份會漂移的狀態（team-workflow 時代踩過的坑）。
- 新機器或捷徑遺失時，以**系統管理員身分**開 PowerShell 重建（PowerShell 5.1 建捷徑需要管理員權限）：

```powershell
$repo = "C:\Users\User\Desktop\Kerwin\crazyproject\Kerwin-Workflow"
New-Item -ItemType SymbolicLink -Force -Path "$env:USERPROFILE\.claude\commands\just-do-it.md" -Target "$repo\commands\just-do-it.md"
New-Item -ItemType SymbolicLink -Force -Path "$env:USERPROFILE\.claude\commands\make-spec.md" -Target "$repo\commands\make-spec.md"
```

## 檔案格式

- 換行一律 CRLF（Windows 標準）
- 編碼 UTF-8
- 指令檔 frontmatter 必含 `name` 與 `description`（description 內含觸發關鍵字）

## 知識資產檔案（本 repo 不存放，只定義格式）

| 檔案 | 實際位置 | 說明 |
|------|---------|------|
| `CONTEXT.md` | 各專案根目錄 | 術語字典，格式定義在 make-spec.md |
| `INTERFACES.md` | 各專案根目錄 | 介面台帳，格式定義在 make-spec.md |
| `spec-lessons.md` | `~/.claude/` | 跨專案教訓庫。**不放本 repo**：若未來改回 plugin 發佈，cache 更新會覆蓋掉累積內容 |

## 修改原則

- 兩支指令是上下游關係：make-spec 的輸出格式必須持續命中 just-do-it Phase 1 的「路徑 A」判定（有檔案路徑＋驗收條件）。**改任一支時先確認交接格式沒破**。
- **spec 範本、chunk 切分規則、歸檔規則、版控歸屬只寫在 `shared/spec-format.md`**，兩支指令只引用它。不要在指令檔裡再抄一份（曾經兩份各自演變，造成 `--tdd` 測試案例在 make-spec 產的 spec 裡缺漏）。
- just-do-it.md 的 subagent prompt 段落除非實測證明 subagent 不守契約，否則不動。
  - 2026-12-20 依實測用量改過一次：一個 12 批並行的任務，單一 agent 約 50 萬 tokens、125～160 次工具呼叫，主因是重讀整份 spec 與大文件、各自起伺服器截圖、測試重跑。因此 prompt 改成只貼「介面契約＋本 chunk」、只讀「必讀資料」、測試指令最多跑 2 次、不做昂貴驗收。
