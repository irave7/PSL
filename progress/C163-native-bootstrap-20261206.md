# C163：存檔啟動攔截與延後Unity接入

2026-12-06。本輪只在Mac進行只讀原版程式核對、隔離程序與編譯。手機仍以C139r1為最後記錄，未操作官方App／帳號／iPhone，未建新IPA、簽名或上傳TF。完整原版游玩與原版存檔匯入仍未完成。

## 本輪修正

1. 原本pre-main本機服務／快取準備失敗後，constructor仍會返回並繼續原版main。現在準備失敗即終止該次程序，不執行之後的遊戲啟動；原子世代與原進度保留，修正條件後可再次啟動。正常舊世界也須通過本機服務就緒檢查。
2. 原版3.10.0主程式的dyld依賴不包含UnityFramework，需支援延後載入。舊程式卻要求pre-main時就完成Unity hook。現在先註冊callback、驗證本次runtime回覆路徑，之後在Unity映像載入時安裝；映像已預載的情況也相容。與[Apple的dyld API契約](https://raw.githubusercontent.com/apple-oss-distributions/dyld/main/include/mach-o/dyld.h)一致，另用真正Mac dlopen及dylib constructor核對callback順序。延後映像契約或指標寫入失敗時停止，不讓未攔截的映像繼續初始化。
3. 原先以domain_get是否回傳null判斷冷啟動，但原版該getter會在null時建立並保存domain，查詢本身有副作用。現在核對原版指令簽名後，只讀singleton與Runtime初始化計數；兩者均未啟動才允許準備快取。未知映像、讀取失敗、已初始化或背景執行均拒絕，不呼叫domain_get。

## 證據與界線

實際執行完整production bootstrap constructor與path元件，使用明示的bundle、dyld、embedded runtime及IL2CPP外部葉節點。獨立程序驗證準備／註冊／runtime／路由失敗後main不執行、原生fixture保留與可重試；驗證延後／預載註冊、當次路徑、重複callback與錯誤映像拒絕。另真正載入Mac測試dylib，證明callback早於其constructor。這不是完整Unity/iPhone初始化實測。

直接執行原版domain getter的null／既有兩分支，觀察到null分支的配置呼叫及singleton寫入；配置、名稱及write-barrier是明示葉節點，沒有宣稱執行真實配置器。另執行原版Init計數片段0／1／2三組。舊有只模擬getter回傳值的測試已替換，避免再次把有副作用的API誤當唯讀檢查。

聚焦19項（3.705秒）、完整iOS Mac447項（138.563秒）通過，無skip。14份最新Host已完成iPhone ARM64未簽名編譯與連結；未安裝。1146份來源pin前後一致。全部388份服務來源與C162一致，沿用其1961項完整通過證據，不重跑未改後端。既有SQLite ResourceWarning仍存在，未隱藏。

## 未完成與交付

匯入按鈕與生產快取旗標維持停用；真正Files操作、Unity類別初始化／例外與完整身份切換仍待iPhone驗收。原版DB匹配解密、83表完整轉換、全新開始、Parallel滿級範本、EX完整研究及月相隱藏規則仍未完成。清單273項維持126部分完成、147待驗，不將Mac通過當作整個遊戲完成。存檔與原生驗收通過前，不準備0.1.0發佈簽名／建項／內部TF上傳。

目前不需連iPhone。公開僅整理後進度，不含個人存檔、健康、憑據、原版程式／指令／素材或IPA。
