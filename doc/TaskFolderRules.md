# 任務資料夾規則

## 總則
- 所有任務資料夾統一放在 `tasks/` 目錄下
- 每個任務有獨立子資料夾（如 `tasks/T010/`、`tasks/T010-A/`）
- 每個任務資料夾內必須有 `Task.md` 作為任務定義

## Task.md 模板
每個任務必須包含以下區塊：
- 任務 ID 與標題
- 狀態（🔄 進行中 / ✅ 完成 / ⏳ 待處理）
- Priority（P0/P1/P2）
- 執行者（Owner）
- 目標描述
- 執行步驟（Step by Step）
- 驗收標準（每項前有 [ ]）
- 依賴關係
- 完成後的 Commit 格式

## 命名規則
- 資料夾名：`TXXX` 或 `TXXX-A/B/C`
- Commit message： `[TXXX] action: description`
- 檔案名：使用 PascalCase（如 `Task.md`、`TaskList.md`）

## 狀態標記
| 標記 | 意義 |
|------|------|
| 🔄 進行中 | 正在執行 |
| ✅ 完成 | 已完成 |
| ⏳ 待處理 | 等待執行 |
| ⏸️ 暫停 | 硬體 Pending |
| ❌ 失敗 | 執行失敗 |
