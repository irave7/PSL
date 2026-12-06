# C171：睡姿、野生統計與睡眠主紀錄接入

2026-12-07。僅Mac開發與驗證，未操作iPhone／官方App，未建IPA／簽名或上傳TF。完整世界、原版帳號解密與0.1.0存檔驗收仍未完成。

## 本輪完成

新增六張來源表共2,496列，由固定原版Create(DataRow)逐列執行，包含原版nested constructors及setters，補上先前單純field-flow無法取得的組合欄位：993筆睡姿圖鑑的普通／異色及三種性別獨立標記；249種野生寶可夢的九種異色研究／收服／進化統計、幻獸技能清單及技能狀態；965筆睡姿紀錄與257筆體型統計；8筆UI最近查看時間；24筆睡眠主紀錄及其活動MSP欄位。睡眠預設照片索引是原生專用欄位，另行保留，不混入wire或丟棄。

睡姿索引執行原版MakeRecordKey，未自行猜複合key。普通與異色標記不合併；NULL、零、空陣列與64位時間各自保留。幻獸技能清單額外核對NULL／空字串／非空CSV，沿原版setter與parser控制分支讀取；不把空清單改成未設定。

將全部249種轉換後的睡姿／體型資料重新交給原版UserWildPokemonData.Convert逐種執行，965筆睡姿及257筆體型的六類數量／徽章欄位與native來源一致。Find／Select所使用的原版callbacks在另一個隔離CPU實際執行；原始key解析、parent注入、合併／新增及六類欄位stores執行。UI原版Convert也核對字串key與大於2^53及正負邊界Int64，不經浮點。

明示外部葉節點仍包括metadata、配置、GC、已核對typed DataRow helpers、根據原版metadata取得的enum reflection、Nullable boxing／String.Format及generic collections／Parse／String.Split／Select／ToArray／已初始化Array.Empty context。沒有宣稱完整.NET／Unity／SQLite執行。最初非空清單及圖鑑反射分支遇到未供應的runtime／generic context，已補上明示葉節點；這是Mac測試環境的缺口，不是App崩潰。

## 統一存檔與驗證

在C170同一不可變來源上，新增wild／fpokedex／uinicontimes三個原版根分區。83表／6,376列中，現已清點61表／5,408列，另22表／968列逐表明列待接；這是來源資料覆蓋，包含已排除身份資料與保留metadata，不是遊戲完成百分比。所有既有伙伴面板、隊伍、背包與原進度保持原值。

24筆睡眠parent已完整讀出並保留，但訪客、幫忙伙伴、轉換時間線、薰香／活動加成等子關聯仍未全部接齊。因此尚未把sleep根分區接入或啟用，不用NULL或空陣列掩蓋缺漏。完整幫忙帳本、友情徽章及剩餘資料也仍待接。沒有創建world或改手機存檔。

新專項13項／46.741秒全部通過、無skip，涵蓋原版creator／nested branches、索引、完整來源249種類正向roundtrip、64位邊界、重複資料拒絕、孤立子列另存、統一snapshot計數，以及hash／schema／live sidecar保護。Project1,150份來源及C167至C170work pins不變，沿用backend1,977／iOS456、C16944與C17016專項證據，不重建或重跑未改App。

來源仍是停止中的獨立版開發cache，並非已解密的官方帳號。原版8庫仍缺匹配帳號key；不猜公共system key、不用繼承碼、不改或啟動官方App。cache無法保留部分原始wire字典文字key或flatten前NULL容器形式，只在明確核對後重建native語義等價，不冒稱逐位元組還原原始JSON。

## 後續與發佈

繼續睡眠子表與活動快照／研究一致性、友情徽章、幫忙帳本及尚未組裝字典，再完成身份／版本分配與Files／Unity真啟用。活動增益、好眠日、新月日及EX疊加仍按固定原版驗收，既有38項活動數值證據不等於整體月相玩法已完成。273項仍126部分完成／147待驗，0.1.0繼續等存檔驗收，暫不需要iPhone。

公開僅含整理後進度，沒有私人存檔、健康、憑據或原版程式素材。
