# Sub-Agent 任務模板

## 下發任務前的 Checkbox（Commander 填寫）
- [ ] 任務目標已明確描述
- [ ] 已提供目標檔案的絕對路徑
- [ ] 已說明此任務與其他任務的依賴關係
- [ ] 已說明完成後的驗收標準

## Agent 執行中的 Checkbox（Agent 填寫）
- [ ] 已先執行 `Get-ChildItem -Recurse` 確認目標目錄結構
- [ ] 已確認目標檔案存在
- [ ] 每完成一個小步驟就 commit
- [ ] 每次修改後執行 `dotnet build --configuration Debug` 驗證 0 errors

## Agent 完成後的 Checkbox（Agent 填寫）
- [ ] 已執行 build 驗證
- [ ] 已列出所有修改的檔案和行數
- [ ] 已填寫「我確認完成的事項」
- [ ] 已填寫「我無法確認的事項」

## 接管條件
| 失敗次數 | 動作 |
|----------|------|
| 1 次 | 允許重試，提供更具體指引 |
| 2 次 | 強制更換執行者 |
| 3 次 | Commander 親自介入 |

## 口頭禪（各角色）
- GIRORO：「了解。立刻執行。」
- TAMAMA：「收到！立即行動。」
- DORORO：「開始審計。」
- KURURU：「Ku~Ku~... 數據從不撒謊。」
