# AI to Agent｜VAE 視覺代理工程（Visual Agent Engineering）

用八張知識圖卡，從「請了數位員工，為什麼最後還是我做？」出發，練習交接、分工、執行與驗收。

![數位員工問題清單](<assets/cards/01-數位員工問題清單.png>)

[⓪ 從這裡開始](https://github.com/draiagent/ai-to-agent-100) → [學方法](https://github.com/draiagent/ai-to-agent-vae) → [設計流程](https://github.com/draiagent/ai-to-agent-vae-framework) → [看實作](https://github.com/draiagent/ai-to-agent-life-game) → [核對五天實測](https://github.com/draiagent/ai-to-agent-life-game/blob/8e90e4db1dd577d7a8bc778086fa8d28636d4790/docs/H-MVP-實測紀錄.md)

## 從一項重複工作開始

資料用舊稿、溝通看不懂、報告還是錯。適合企業主、行政與行銷團隊挑一項交付物明確的工作試做，例如每週營運報告。先確認資料來源與授權人，再用已確認且可供練習的資料執行。

1. 依序閱讀下方八張圖卡。
2. 用 [VAE 方法指南](docs/method.md) 畫出交接流程、寫下分工及操作邊界。
3. 照 [週報實作範例](examples/weekly-report.md) 交付草稿和來源對照表，再依條件驗收。

這是方法論與教材專案，直接閱讀 Markdown 和 PNG 即可。週報範例使用虛構資料。

## 八張知識圖卡

- [01-數位員工問題清單](<assets/cards/01-數位員工問題清單.png>)
- [02-第一性原理：交付前三問](<assets/cards/02-第一性原理：交付前三問.png>)
- [03-玩偶解說費曼學習法](<assets/cards/03-玩偶解說費曼學習法.png>)
- [04-VAE：人與 Agent 的分工](<assets/cards/04-VAE：人與 Agent 的分工.png>)
- [05-VAD｜把交接畫清楚](<assets/cards/05-VAD｜把交接畫清楚.png>)
- [06-貓頭鷹的邊界提問](<assets/cards/06-貓頭鷹的邊界提問.png>)
- [07-VAC任務圖卡：問題解決八步驟](<assets/cards/07-VAC任務圖卡：問題解決八步驟.png>)
- [08-回到痛點，驗收改善](<assets/cards/08-回到痛點，驗收改善.png>)

## 怎麼知道 Agent 真的幫上忙？

以人生遊戲 AI 教練為例。使用者擔心上次活動人少，這次又會重演。教練選對了第 1 章，卻要他確認「這次人數會不會一樣」。活動還沒開始，他怎麼知道？

使用者反問「為何要一樣？」團隊回到技能定義，把行動改為查證兩次活動的差異。隔天重測，教練引導使用者查證宣傳管道。把它寫成一句能直接問的話，例如「這次比上次多在哪些社群發布活動消息？」

| 驗收層次 | 五天實測看到什麼 | 換成週報怎麼驗收 |
|---|---|---|
| 判斷是否正確 | 15/15 選對章，含追問後選章 | 是否選對部門和週期？ |
| 任務是否做到位 | 13/15 完全符合技能規格 | 每個差異數字能否追溯到來源？ |
| 使用者有沒有採取行動 | 受測者表示願意做，完成率待追蹤 | 主管是否依週報指派下一步？ |

[五天實測原始紀錄](https://github.com/draiagent/ai-to-agent-life-game/blob/8e90e4db1dd577d7a8bc778086fa8d28636d4790/docs/H-MVP-實測紀錄.md)來自單一帳號。教學時，請學員各帶一句測試集以外的真實困擾，再問「哪個條件一改，Agent 就應該換個做法？」

AI 判讀語意，程式檢查規則，人決定成果是否有用。把失敗案例留下來，修正後用原題和另一種說法各測一次。

![回到痛點，驗收改善](<assets/cards/08-回到痛點，驗收改善.png>)

## VAE 系列專案

| Repository | 核心定位 | 解決問題 |
|---|---|---|
| [ai-to-agent-vae](https://github.com/draiagent/ai-to-agent-vae) | VAE 核心方法論 | 如何設計 Agent 工程？ |
| [ai-to-agent-vae-framework](https://github.com/draiagent/ai-to-agent-vae-framework) | VAE 通用工程框架 | 如何建立完整工程架構？ |
| [ai-to-agent-vae-hybrid](https://github.com/draiagent/ai-to-agent-vae-hybrid) | VAE 混合式協作工程 | 如何實現雲地互補與資源配置？ |
| [ai-to-agent-osd](https://github.com/draiagent/ai-to-agent-osd) | 多 Agent 協作決策模型 | 如何選擇協作模式？ |
| [ai-to-agent-re-agent](https://github.com/draiagent/ai-to-agent-re-agent) | 工作流程拆解與重組 | 如何優化現有工作流程？ |
| [ai-to-agent-output-review](https://github.com/draiagent/ai-to-agent-output-review) | 獨立驗收與品質管理 | 如何確保交付成果符合需求？ |
| [ai-to-agent-vae-playbook](https://github.com/draiagent/ai-to-agent-vae-playbook) | VAE 專案啟動手冊 | 如何啟動專案，並把經驗留給下次？ |
| [ai-to-agent-van](https://github.com/draiagent/ai-to-agent-van) | Agent 公司治理網路 | 一人公司如何用一支手機交辦、追蹤並驗收各部門的工作？ |

## 版本與發布

教材初版為 **v0.1.0**。請見 [版本紀錄](CHANGELOG.md)、[貢獻指南](CONTRIBUTING.md)與[發布設定](docs/github-release.md)。後續可由實作回饋補充其他交接案例。

本專案保留所有權利，詳見 [LICENSE](LICENSE)；Logo 與人物肖像不開放再利用。

AI Coach 益力康陳董 x CGM Coach 血糖教練 | 2026 AI to Agent | 2027 AI to AGI Agent
