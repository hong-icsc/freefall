# Freefall 錯誤與任務狀態對照

## 任務狀態

| `state` | 意思 | 怎麼做 |
|---|---|---|
| `queued` | 還沒開始 | 繼續查 |
| `active` | 進行中 | 繼續查 |
| `done` | 已結束 | 讀 `notes`、核對畫面。`notes` 若是問題，轉問使用者，再用完整的新指令交辦 |
| `stopped` | 被停止、失敗、逾時或未能確認完成 | 告訴使用者 `notes` 的內容，問要不要重來 |

## 錯誤訊息

| 訊息包含 | 原因 | 告訴使用者 |
|---|---|---|
| `busy, stop the active task first` | 前一個任務還在跑 | 問要等它做完，還是先停止 |
| `no screen frame` | 沒有收到畫面 | 請確認 Mac 已喚醒、Freefall App 已開啟，且有螢幕錄製權限 |
| `waiting for a fresh frame` | 停止後還沒收到新畫面 | 等幾秒再試一次 |
| `mode unavailable on this client` | 目前不支援這個模式，常見原因是 App 沒有連上 | 請開啟 Freefall App；或改用 dry-run 模擬 |
| `drive requires explicit app consent` | 使用者沒有允許 Drive 模式 | 改用 `background`；要用 Drive 需在 App 的 Settings 開啟 |
| `The Demo model is scripted` | Freefall 還在用 Demo 模型 | 請在 App 選擇真正的模型 |
| `denied` | 安全檢查擋下，或沒有人在 Mac 上確認 | 說明哪個動作被擋；不要換寫法繞過 |
| `unknown task` | 任務編號不存在 | 呼叫 `freefall_tasks` 重新找編號 |
| 連線失敗、401、421 | connector 或通道設定問題 | 請管理者檢查 Freefall 是否執行、token 是否一致、`--allow-host` 是否為通道的網域 |

## 確認視窗

寄出、刪除、付款、輸入帳密會在 Mac 上跳出確認，最多等 10 秒，沒有人按「Now」就視為拒絕。
對話中的同意**不能**代替這個確認。請使用者先坐到 Mac 前，再重新交辦。
