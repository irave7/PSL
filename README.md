# PSL

PSLocal standalone project progress. Full gameplay has not been accepted.

- [C69 frozen research bonuses, native rounding/capture correction and three-process save proof](progress/ios-research-events-C69-20261205.md)
- [C68 event-aware incense equipment/travel, original ARM64 contract and independent cold proof (Mac only)](progress/ios-event-incense-C68-20261205.md)
- [C67 incense equipment, research consumption/effects and three-process save proof; C66 count correction](progress/ios-incense-C67-20261205.md)
- [C66 three incense slots and travel/refund compatibility (Mac only)](progress/ios-incense-slots-C66-20261205.md)
- [C65 finite Good Camp: shop, helping clock, enlarged pot, extra research visitor and cold proof (Mac only)](progress/ios-good-camp-C65-20261205.md)
- [C64 premium point shop, local permission option and purchase-to-seed-use cold proof (Mac only)](progress/ios-premium-shop-C64-20261205.md)
- [C63 Box energy projection and capacity expansion: Mac verified, phone C62 unchanged](progress/ios-energy-capacity-C63-20261205.md)
- [C62 helper whistle, durable pending box, partial collection and mixed skill receipts](progress/ios-whistle-C62-20261205.md)
- [C61 foreground listener recovery, native camp resume and paired cold-save proof](progress/ios-background-listener-C61-20261205.md)
- [C60 ingredient-ticket purchase/use, native cold storage and title-only background observation](progress/ios-ingredient-ticket-C60-20261205.md)
- [C59 requested resources, 49,999 diamonds and native cold storage proof](progress/ios-resource-preset-C59-20261205.md)
- [Resource-limit interpretation correction](progress/ios-resource-limits-correction-C59-20261205.md)
- [C56 selector revision, background diagnosis and resource ceilings (native revision pending)](progress/ios-manual-selection-background-C56-20261205.md)
- [Current platform status](progress/latest.json)
- [iOS detailed gameplay ledger](progress/ios-gameplay-acceptance.md)
- [C53 native weekly claims, diamond pack, empty social and cold save proof](progress/ios-core-claims-shop-social-C53-20261205.md)
- [C49 pending manual research, Mac-only cold proof (included; native flow pending)](progress/ios-pending-manual-C49-20261205.md)
- [C48 Disguise settlement and cold bank (included; native animation pending)](progress/ios-disguise-C48-20261205.md)
- [C47 Bad Dreams, pending-bank boot repair and native cold regression](progress/ios-bad-dreams-C47-20261205.md)
- [C46 Stockpile bank, settlement and native cold regression](progress/ios-stockpile-C46-20261205.md)
- [C45 Moonlight settlement and native cold regression](progress/ios-moonlight-C45-20261205.md)
- [C44 fusion settlement, native berry queue and cold regression](progress/ios-fusion-C44-20261205.md)
- [C43 durable berry discovery and native repeat/cold proof](progress/ios-berry-history-C43-20261205.md)
- [C42 typed berry skills, migration and native Healing Wave pickup](progress/ios-typed-berry-C42-20261205.md)
- [C40 compound clock repair and native natural skill](progress/ios-compound-clock-C40-20261205.md)
- [C39 Healing Wave settlement and pending native activation](progress/ios-healing-wave-C39-20261205.md)
- [C38 durable sound-volume graphs and native regression](progress/ios-sound-graph-C38-20261205.md)
- [C37 daily gift: local settlement and pending native claim](progress/ios-daily-gift-C37-20261205.md)
- [C36 native item use and cold restart](progress/ios-power-items-C36-20261205.md)

Only sanitized progress is published here. No private saves, photos, device identifiers, original executable files or disassembly are included.

### iOS C74–C75（2026-12-05）

已更新獨立 iPhone 版本至 C75，保留目前513隻伙伴。C74午睡放鬆券已由使用者確認可用；C75補上寄放／領回、取消強制大暴擊，修正普通餵食 nullable 標記，並核對提示勾選的持久保存。後端1382項／iOS109項通過；原版標題與營地已進入，寄放／領回的完整真機畫面及午睡島拾取仍待驗收。完整遊戲尚未完成。

詳見 [C74 午睡島入口與贈券](progress/ios-nid-premium-C74-20261205.md)、[C75 寄放與餵食／提示設定](progress/ios-gameplay-C75-20261205.md) 和 [詳細驗收清單](progress/ios-gameplay-acceptance.md)。僅同步去識別化進度，沒有上傳存檔、素材、媒體或安裝包。

### iOS C76 Mac 開發與 C75 露營券再核查（2026-12-05）

使用者已確認 C75 嗡蝠可正常寄放午睡島。手機保持 C75，沒有安裝新版本。C76 加入靈感種子／性格薄荷的本機選擇、預覽、兩階段交易與模型更新；保留原本主技能。1403 項後端／113 項 iOS 檢查通過，原版選擇畫面、修改圖示與商店入口仍待接入。已用同一 C75 簽名包和 513 伙伴存檔副本再次驗證露營券：鍋量 118→177、實作 119 份料理、首次研究 7+1 饑餓訪客及獨立冷重啟／重試通過。這不代表完整真機遊玩已驗收。

詳見 [C76 編輯交易與露營券核查](progress/ios-editor-camp-C76-20261205.md) 和 [詳細驗收清單](progress/ios-gameplay-acceptance.md)。只發布去識別化進度。

### iOS C77 不限購商店與對接更正（2026-12-05）

僅Mac開發，手機仍C75。新增各100鑽石、無每日／每月／總次數限購的靈感種子與性格薄荷商品定義及原版商店私有資料。1412後端／115iOS與513伙伴副本購買→實際使用→獨立冷重啟通過。原版選擇畫面與名稱文案仍待接入，未開放手機。已用原版函式確認種子類型34及食材請求槽2／3／4，更正未啟用C76原型的推定；沒有影響手機道具。原版鑽石方案列表與本地入帳亦列為下一步，復原購買入口保留。

詳見 [C77 不限購商店與更正](progress/ios-editor-shop-C77-20261205.md)。完整遊戲未驗收，僅發布去識別化進度。

### iOS C78 本地鑽石方案交易（2026-12-05）

手機仍C75，未安裝新IPA。新增六種原版鑽石方案的本地入帳，分開保留付費與贈送欄位、意圖去重、冷重啟和防溢位。1420後端／119iOS與513伙伴副本逐一購買六方案→使用道具→獨立冷重啟通過。只讀手機PSLocal Master確認六商品存在，未停止或改動遊戲。商品列表、原版確認／結果及本地購買按鈕橋接仍待；復原購買入口保留。

詳見 [C78 本地鑽石入帳與原版UI待辦](progress/ios-local-diamonds-C78-20261205.md)。完整遊戲未驗收。

### iOS C79 原版鑽石購買候選介面（2026-12-05）

C79修訂2已簽名，手機仍C75。接入原版六商品卡、確認／結果、取消與原生餘額刷新，保留復原購買，僅本地入帳。128項iOS及17項後端針對檢查通過；實際簽名程序在513伙伴副本完成六方案購買、150鑽消費、獨立冷重啟與舊請求重送，伙伴／隊伍／午睡島保留。原版iPhone顯示及點擊仍待驗收，未安裝候選包。靈感種子／薄荷選擇UI仍待，本候選不啟用其商品，也未混入午睡島領回WIP。

詳見 [C79 候選介面與驗證界線](progress/ios-native-diamonds-C79-20261205.md) 及 [詳細驗收清單](progress/ios-gameplay-acceptance.md)。完整遊戲未驗收；僅發布去識別化進度。
