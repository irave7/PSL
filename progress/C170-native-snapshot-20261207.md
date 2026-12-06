# C170：研究狀態與同一存檔的整體組裝

2026-12-07。僅Mac開發與驗證，未操作iPhone／官方App，未建IPA／簽名或上傳TF。這是不可啟用的partial UD，整份世界、官方帳號解密匯入與0.1.0存檔驗收仍未完成。

## 本輪完成

原先分開的Main/Profile KV、研究階段、Box／隊伍／ribbon與48表structured組件，現在由同一組裝器讀取同一固定schema與hash的私有副本，統一清點及組裝。以原版serializer確認prf等根路徑與all容器型別；21個原版陣列欄位及已核對的NID字典接入partial UD。增量upd欄位不以全量資料偽造；尚未核對字典key的typed資料保留在旁，不猜key、不補空世界。

研究部分新增七個KV的精確key／wire映射。原版enum setter實跑5組有號Int32邊界，保留原版enum包裝至SQLite bind的路徑；boxing與Convert.ToInt32為明示primitive葉節點。原版Main.Convert內睡眠record字典轉換區塊實跑3組含空字典，原版row creator另3組，Sync含資料／缺省另2組。原始loop、key解析後store、status store、inline List.Add及wrapper發布執行，沒有宣稱跑完整Main.Convert或SQLite／Unity。

背包由兩條獨立轉換路徑逐項比較153筆RecordKey與全部欄位，相同才組裝；任意值或key衝突立即失敗，沒有後寫覆蓋。518隻伙伴及8隊原有面板／個體ID與食材／性格／技能不重抽，1,044筆ribbon保留。原本2筆沒有現行訪客父項的餵食資料與4筆已離盒伙伴ribbon另存，不錯配到新個體。9筆身份／裝置連結值排除，本機身份及UD版本仍未分配，native UserDataVersion只作獨立metadata。

## 可驗證的範圍

來源為停止中的獨立版開發cache，並非已解密的官方帳號。83表／6,376列中，55表／2,912列已由各組件清點對帳；此數字包含已明確排除身份欄位的來源列及重疊資料去重，不代表全部列都作為遊戲UD輸出，也不是遊戲完成百分比。另28表／3,464列仍逐表列為待接；已解碼typed資料也仍有部分字典未接入UD。現有15個根分區只屬部分組裝，缺失根欄位明列。

新研究及整合專項合計16項／30.888秒通過，無skip。涵蓋原版執行、缺省／空值、整數邊界、重複及重疊衝突、各組件列數、JSON往返、來源不變、不同schema／live sidecar拒絕，以及沒有創建world或改手機存檔。Project1,150份來源仍與C165相同，沿用backend1,977／iOS456完整證據及C164未簽名Host link；未重建未改App。

## 活動及月相要求

活動增益、好眠日與新月日是原版完整玩法範圍，已列入固定準則。先前38項活動日曆／研究報酬回歸證據沿用：時區、活動起訖、第一／第二場點數、同類增益取最大、薰香及已凍結研究快照。這不代表特殊訪客、保底、飽食度、UP權重、11／12隻獎勵差異及所有EX疊加已完成；這些缺口仍在events-good-sleep-new-moon-acceptance310.json。使用者指定的普通／EX異色最終率屬明確例外，不被活動表靜默覆寫。

## 下一步與發佈狀態

繼續完整sleep／wild／圖鑑／友情徽章、其餘字典根key與幫忙帳本的整體接入，再核對未結束研究及跨表一致性。完整world與Files／Unity原生啟用仍待；不可把本partial UD用於正式匯入。官方帳號8庫仍缺匹配解密材料，不猜公共system key、不消耗繼承碼、不改官方App。273項清單仍126部分完成／147待驗，0.1.0準備持續延後至存檔驗收。暫不需要連接iPhone。

GitHub只記錄整理後進度，不含私人存檔、健康、憑據或原版程式素材。
