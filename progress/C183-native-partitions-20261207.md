# C183：原版逐列寫入與實際 SQLite 讀回

2026-12-07，Mac-only。本輪新增分析與驗證工具；產品程式仍為C181的1156個來源pins，未建立IPA、操作手機或準備TF。

## 實際完成的鏈路

C177固定權威回應中的八個partition，分別在同一個graph CPU／heap跑原版巢狀Deserialize／建構、SyncDatabaseProcessor對應分支、生成的SyncIfNotNull／SetData逐列迴圈及GetKeyValues。來源是獨立版的固定回應，不是已解密的原版帳號八庫。

道具153列、寶可夢友情247列、料理81列、收藏119列、購買次數4列、點數兌換5列、睡眠小知識64列、最佳能量9列，共 **8類／682列** 寫到真正的私有SQLite。SQL schema精確匹配固定原生server庫；新庫只重建schema，沒有複製舊庫的玩家列。每次同步後，另外82張表及rowid保持。

SQLite連線關閉並重新開啟後，又執行682次原版生成的CreateData建構與欄位讀取，經已宣告的typed DataRow helper讀回；所有已知欄位與原版建構後輸入完全一致。原版從字典注入的RecordKey也核對來源key，沒有替它猜一個JSON別名。每個partition使用自己的CPU；不是聲稱八類與整份UserDataBase在一次原生交易內完成。

## 兩個重要語義

點數兌換表沒有SQLite PRIMARY KEY，原版依ShopItemId／TableId的邏輯識別欄位，先查詢，再更新既有列或新增。轉接層依此處理；同一增量重送不增加列或改動rowid，沒有虛構ON CONFLICT限制。

道具partition的原版建構式會把空的raw all字典轉成null native All，因此空all不會觸發ResetTable；若同時有upd，仍會處理upd。只有非空native All優先清表並覆寫。這確認冷啟動必須先準備乾淨的新快取副本，不能依賴空的全量回應清掉上一位玩家的資料；沒有修改原版建構式來掩蓋此行為。既有cache世代準備邏輯保留此清空前提，實機完整切換仍待驗。

## 測試與範圍

專項 **11項／15.176秒** 終態通過、無skip。除八類完整讀回，還驗了增量只改指定欄位、缺席／null／空集合、同時all與upd的優先順序、不同表隔離、複合識別欄位重送、Unicode與單引號、signed Int64精度，以及道具第二列模擬磁碟寫入失敗時連同清表及第一列一起回退；新的同步物件重試成功。實際八類核驗約1.894秒。

generic資料庫初始化／singleton／ResetTable／SetRow、參數化SQLite driver、整數ToString及typed DataRow helper仍是明示葉節點，沒有執行原版generic SQL字串建構或完整原生資料庫初始化／migration。vtable槽位與每次資料庫generic MethodInfo均以原始metadata核對。C182的token／resolver／容器界線也保持，不能代稱完整byte parser、Unity或Files介面已驗。

所有來源檔保持。spexchgs來源仍只有upd而沒有all基線；本輪只忠實保存已知五列，不冒稱找回完整歷史。其餘partition、Main／profile KV、巢狀關聯、整份frame原子同步、完整cache／identity及冷啟動仍待。原版帳號匹配解密、新開始與Parallel可選完整範本也未完成。

產品1156pins完全未變，故沿用C181後端2005項／203.545秒與iOS Mac458項／143.501秒完整回歸，不宣稱本輪重跑。273項仍126部分完成／147待驗，正式匯入、cache生產與0.1.0發布旗標保持false。

## 活動與後續

活動增益／好眠日／新月日及EX原版特性仍是完整驗收範圍；本輪未改活動規則，特殊訪客／保底／吃飽／UP與報酬門檻等原有缺口沒有因此變成完成。普通／EX友情徽章異色率保留使用者指定的例外，既有研究快照不重抽。

下一步把已接通的typed寫入延伸到剩餘關聯表與整份同步，再形成可驗的cache／identity候選，屆時才需要手機。GitHub僅同步本說明與整理後進度，沒有原始存檔、帳號、健康、媒體、原版程式或素材。
