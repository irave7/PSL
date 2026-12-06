# C184：主資料、玩家資料與關聯表的本機同步

2026-12-07，Mac 驗證。產品程式保持 C181 的 1,156 個來源雜湊；本輪沒有建立 IPA 或操作手機。

原版 typed Deserialize、建構子與 Main/Profile 同步程式已接上測試用 SQLite。這份固定副本寫入 104 列：玩家資料 21、主資料 59、研究進度 5，以及技能、睡眠結果、恢復時間等 19 列。每個 root 有自己的交易；Main 同一交易涵蓋 10 個寫入表。

關閉重開 SQLite 後，77 個原版 scalar getter 與 19 次原版 row creator 讀回通過；另有 8 個陣列／enum getter 尚未執行。根節點 79 個可映射 KV 值另與原版建構後的來源逐一比較，版本 metadata 另行核對。不可把這些結果稱為完整原生世界或全部 104 列原版 getter 驗收。

12 項專項測試通過（29.316 秒），涵蓋稀疏更新、Unicode／引號、精確 Int64、null／空陣列，以及 Main 後段關聯寫入失敗時，連同前段重置與更新全部回退。另用非空合成資料測過 HF 活動父列與日期子列、MSP 進度和 EX 效果儲存。獨立 parent row creator 的子字典仍是 null；原版完整關聯 loader 尚未驗收。

原版 generated 同步與讀寫欄位程式有執行；SQLiteBase、generic SQL 操作、runtime 容器與 enum 轉換仍是明示的 Mac 測試轉接層，沒有宣稱執行原版 SQLite 實作或 IL2CPP runtime generic context。

活動增益、好眠日及新月日仍須核對日期／時區、研究快照、同類增益取值、薰香與 EX 疊加，以及額外訪客、保底、首次點心等完整效果。這次的儲存測試不能代替活動實玩驗收；使用者指定的普通／EX 異色最終率保持既定例外。

驗收表仍為 273 項：126 部分完成、147 待驗證，狀態未升級。完整 backend 2,005 與 iOS Mac 458 測試沿用 C181 且來源雜湊未變，本輪沒有重跑。整份原生 cache、同一整份 frame 的原子同步、Files／Unity 冷啟動、原版加密存檔轉換、真機驗收及 TestFlight 仍待完成。匯入與正式發佈開關保持關閉。
