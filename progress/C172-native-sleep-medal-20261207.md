# C172：睡眠子關聯與友情徽章整合

2026-12-07。僅Mac開發與驗證，沒有操作iPhone或官方App，沒有建IPA／簽名或上傳TF。完整世界、官方帳號解密及0.1.0存檔驗收仍未完成。

## 本輪完成

新增10張來源表共583列，逐列執行原版row creators，包含177筆睡眠時間線、24筆收服伙伴、84筆訪客、27筆伙伴加成快照、24筆活動加成與247種友情徽章；無效時段、副技能加成、活動兌換及聲量等目前來源為空的表，也補上相應非空測例。只選取真正DataRow overload，不把其他CreateData操作當成row reader。

24次睡眠研究的raw子關聯已接到同一partial UD：時間線、伙伴、訪客、26筆餵食、無效時段、薰香及三類buff／活動道具。訪客的原版餵食key與父睡眠／identifier逐一核對，重複或owner衝突拒絕，不讓後寫資料覆蓋。來源沒有孤立歷史子列；原先另外保留的現行研究孤立列及離盒ribbon歷史沒有刪除或改配。

原版時間線每段保存增量分鐘，必須逐段累加；原177筆已經原版ParseTransitionData回算一致。無效時段parser保留64位測量ID，但其時段時間採原版32位運算後再擴成64位儲存，已用邊界例核對該行為。性別、無效類型及UInt32 SleepState的原版row getter包含TryParse及Enum.IsDefined，現在實際執行其缺省／空值／非法成員分支；enum reflection與成員集合來自固定原版metadata，沒有按整數寬度直接假定所有值都有效。

全部84筆訪客及26筆餵食、各筆伙伴／buff資料都已經原版raw callbacks正向轉換，比對native欄位與完整父key一致。睡眠預設照片索引仍作native-only欄位保留。來源中的64位伙伴ID、nullable值、字串與陣列不經浮點，不重抽既有個體面板。

友情徽章沿用原版三個rank key、取得日期及圖示已讀key。247種由原版UserFriendMedalData.Convert逐種回算，三階取得時間、nullable已讀標記與稀有副技能開關全部一致。沒有把全頭像特權轉成全徽章或改寫這些時間／開關。

## 範圍與驗證

來源仍為停止中的獨立版開發cache，並非已解密的官方帳號。83表／6,376列中，現在71表／5,991列已由組件清點，另12表／385列待接；這是來源覆蓋，含排除身份列及保留metadata，不是遊戲完成百分比。sleep與medal原版根分區已接入不可啟用的partial UD，並保留全部原生旁資料及來源計數。

新專項15項／41.060秒通過、無skip，包含來源正向比對、空表的非空例、原版enum分支、整數邊界、重複／owner錯誤、來源與父snapshot pin一致、schema與live sidecar拒絕、JSON往返及整體組裝。Project1,150份來源與C167至C171工具pins不變，沿用backend1,977／iOS456及前輪回歸證據，不重跑未改App。

metadata、配置、GC、typed DataRow IO、canonical TryParse、CLR enum reflection／boxing／IsDefined／unboxing、String.Format與泛型集合操作為明示外部葉節點。原版row、callback、parser中的欄位讀寫、key生成、增量累加及分支執行；沒有宣稱完整CLR／Unity／SQLite或整個UserSleepData.Convert已執行。cache也不能提供所有原始wire字典文字與flatten前容器presence，只在已核對範圍重建native語義等價。

## 下一步

繼續完整SleepData.Convert的活動／日期／照片等整體流程、媒體附檔、幫忙pickup帳本、社群資料及剩餘原版根字典與Main非KV。活動增益、好眠日、新月日與EX完整玩法仍依固定要求核驗；已有38項日曆／數值證據不等於整個月相活動完成。

官方8庫仍缺匹配帳號key，不猜公共system key、不用繼承碼、不啟動或修改官方App。Files／Unity原生啟用、身份與版本分配、完整Parallel範本、新開始及0.1.0仍待。273項清單仍126部分完成／147待驗，暫不需要iPhone。

GitHub僅公開整理後進度，不含私人存檔、健康、憑據或原版程式素材。
