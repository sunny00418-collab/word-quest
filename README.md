# Word Quest — 專案整理

> 給小學四年級用的英文單字闖關遊戲，整個專案只有一個檔案（`index.html`），用瀏覽器打開就能玩，手機也能用。

## 1. 基本資料

| 項目 | 內容 |
|---|---|
| 位置 | `/Users/sunny/Documents/Projects/word-quest` |
| GitHub | https://github.com/sunny00418-collab/word-quest |
| 檔案 | `index.html`（約 106 KB，1,589 行）—— HTML + CSS + JavaScript 全部寫在一起 |
| 外部依賴 | 只有 Google Fonts（Press Start 2P、Nunito），不需要安裝任何套件或打包工具 |
| 對象 | 小學四年級（程式碼註解：Grade 4 vocabulary） |
| 單字來源 | F 老師 Set 1–6、C 老師 Week 1–8 |
| 存檔方式 | 瀏覽器 `localStorage`，key 是 `jerry_wordquest_v1` |

### Git 紀錄（3 筆，都是 2026-11-03）

| Commit | 說明 |
|---|---|
| `2dd74df` | Word Quest game（第一版，1,587 行） |
| `f1e746a` | 答對後 NEXT 鍵可以馬上按（自動跳下一題仍然是 3 秒） |
| `5b1f6c2` | 每份報告加上編號，重送時 Telegram 不會收到兩次 |

## 2. 遊戲流程

1. **輸入名字**（第一次打開）：名字會顯示在畫面上，也會寫進進度報告。
2. **準備檢查（Ready Check）**：要勾滿 3 項承諾，而且至少等 8 秒，開始鍵才能按。
   - 我已經認真看完所有提示字了
   - 每一題我都會看完再作答，不搶快
   - 我確定自己準備好了
3. **首頁**：看等級、XP、統計數字，選要練的單元，再選模式。

## 3. 遊戲模式

| 模式 | 說明 |
|---|---|
| ✨ **New Game**（一般練習） | 把選到的單元單字打亂，平均分成每回合約 20 題，一回合一回合闖 |
| 💪 **Mistake Gym**（錯題健身房） | 只考還沒「打敗」的錯題，錯越多次的越先出；一次最多 20 題，題型會刻意換成跟上次答錯時不同的 |
| 🎯 **Exam Prep**（考前複習） | 可以選考試範圍，把「曾經錯過」的字用**當初答錯的同一種題型**再考一次；同一個字不會連著出現 |
| 🏆 Trophies | 看獎盃收集進度 |
| 📖 Word Book | 單字本：每個字的星等，點一下會唸出來；最上面有「特別注意的變化形」 |

## 4. 題型與出題規則

| 題型 | 代碼 | 比例 | 說明 |
|---|---|---|---|
| 英翻中 | `EN_CN` | 25 | 看英文選中文 |
| 中翻英 | `CN_EN` | 20 | 看中文選英文 |
| 看定義選字 | `DEF` | 25 | 英文定義；可以看中文提示，但 XP 減半 |
| 例句填空 | `FILL` | 30 | 附中文翻譯；答案是過去式或複數時，錯誤選項也會用同一種變化形 |
| 變化形 | `INFL` | 約 10% | 考過去式或複數；穿插出題，不會連在一起 |

出題時避免混淆的設計：
- **錯誤選項**：先挑詞性相同的字；中文意思重疊的字不會同時出現（例如 profession / occupation、afraid of / frightened 等 12 組）。
- **變化形題的錯誤選項**：自動造出錯的拼法（例如 -ed、-d、重複字尾、-ies…），原形一定是其中一個選項；`funguses`、`griped` 這兩個是真的英文字，所以不拿來當錯誤選項。

## 5. 獎勵機制

**XP**
- 答對 +10（用了中文提示則 +5）；連對 5 題以上每題再 +5
- 答錯 +2（鼓勵繼續作答）
- 打敗一個錯題 +15
- 每回合結束 +20；滿分（5 題以上）再 +30

**等級**：升到第 2 級要 100 XP，之後每級多 40 XP。

| 等級 | 稱號 | 頭像 |
|---|---|---|
| 1 | Rookie | 🐣 |
| 3 | Word Explorer | 🦊 |
| 5 | Vocab Ranger | 🐺 |
| 8 | Word Knight | 🦅 |
| 12 | Vocab Hero | 🦁 |
| 16 | Word Wizard | 🐉 |
| 20 | Word Legend | 👑 |

**單字星等**：答對 +1 星、答錯 −1 星，3 星算「熟練」。

**錯題**：答錯就記進錯題本；之後要**連續答對 2 次**才算打敗（中間答錯會重新計算）。

**獎盃（16 個）**：完成 1／10／30 回合、滿分回合、連對 10／20 題、打敗 1／10／30 個錯題、熟練 10／50／全部單字、熟練一整個單元、在 3／7 天玩過、Exam Prep 拿到 90% 以上。

**特效**：Web Audio 做的 8-bit 音效、彩色紙花、連對時的 🔥 標示、升級／獎盃橫幅；用瀏覽器內建語音唸英文（en-US，語速 0.85）。

## 6. Telegram 進度報告

- 每回合結束會自動送出報告，首頁也有「📨 Send Progress Report」可以手動送。
- 報告內容：這回合的分數、答錯的字和題型、新拿到的獎盃、等級／XP／正確率、最近 5 回合、還在練習的錯題。
- **送出方式**：瀏覽器 → Google Apps Script 轉發程式（`word_quest_telegram_relay.gs`，**不在這個 repo 裡**）→ Telegram。Bot Token 放在 Apps Script 裡，網頁裡只有轉發網址 `RELAY_URL`。
- **送不出去時**：報告先放進 outbox（最多留 20 份），送成功才刪掉；下次打開遊戲（3 秒後）或下一回合會再送。每份報告有編號，轉發程式會擋掉重複的編號。
- 如果網頁本身是放在 Apps Script 上，會先用 `google.script.run` 送，失敗才改用 `fetch` POST。

## 7. 主要設定值（`index.html` 第 233–241 行）

| 常數 | 值 | 用途 |
|---|---|---|
| `RELAY_URL` | Apps Script 網址 | Telegram 轉發；留空就不送 |
| `STORE_KEY` | `jerry_wordquest_v1` | localStorage 的 key |
| `ROUND_SIZE` | 20 | 每回合大約幾題 |
| `TYPE_WEIGHTS` | 25 / 20 / 25 / 30 | 四種題型的比例 |
| `INFL_RATE` | 0.10 | 變化形題的比例 |
| `FIX_NEEDED` | 2 | 錯題要答對幾次才算打敗 |
| `OK_WAIT` | 3000 ms | 答對後幾毫秒自動跳下一題 |
| `READY_WAIT` | 8 秒 | 準備檢查最少要等幾秒 |

## 8. 程式結構

| 區塊 | 內容 |
|---|---|
| `<style>` | 深色霓虹像素風；手機版（520px 以下）會調整字體大小 |
| 7 個 `<section>` | ready、home、quiz、result、trophies、book、exam，用 `show(id)` 切換 |
| DATA | `vocabData`（單字）、`sentenceZH`（例句中文翻譯）、`inflectionData`（變化形）、`confusables`（容易混淆的字）、`fakeBlock` |
| 出題 | `makeQuestion`、`pickDistractors`、`fakeForms`、`buildQuestions`、`spreadSameWords` |
| 模式 | `newGame`、`startGym`、`startExam`、`beginRound` |
| 畫面 | `renderHome`、`renderReady`、`renderQuiz`、`renderResult`、`renderTrophies`、`renderBook`、`renderExam` |
| 狀態 | `S`（全部進度），用 `load()`／`save()` 讀寫 |
| Telegram | `buildReport`、`sendTelegram`、`flushOutbox`、`relayOnce` |

**加新單元**：在 `vocabData` 最後面加單字（要填 `teacher`、`unit`），在 `sentenceZH` 加翻譯，在 `inflectionData` 加變化形，首頁就會自動多一個單元。如果例句裡的字跟原形不一樣（例如 implanted），要另外填 `answer`。

## 9. 單字庫統計

- **共 115 個字**：F 老師 55 個（Set 1 有 5 個，Set 2–6 各 10 個），C 老師 60 個（6 個單元，各 10 個）
- **變化形資料 63 筆**：過去式 24 筆、複數 39 筆
- 每個字都有：詞性、中文、英文定義、定義中文、例句（有空格）、例句中文翻譯

## 10. 發現的小問題

- **`set off` 中文不一致**：單字庫寫「施放（煙火）、引爆」，單字本的「特別注意的變化形」卻寫「出發」。
- **`set off` 沒有變化形題**：單字本把它列為不規則過去式，但 `inflectionData` 裡沒有它，所以不會出這一題。
- **轉發程式不在 repo 裡**：`word_quest_telegram_relay.gs` 沒有一起放進來，Telegram 功能要靠外部的 Apps Script。
- **存檔只在單一瀏覽器**：進度存在 localStorage，換裝置或清除瀏覽器資料，進度就不見了。

## 附錄：完整單字表

#### F 老師 · Set 1

| 單字 | 詞性 | 中文 |
|---|---|---|
| pollution | n. | 污染 |
| species | n. | 物種 |
| endangered | adj. | 瀕臨絕種的 |
| extinct | adj. | 絕種的、滅絕的 |
| roam | v. | 漫遊、四處遊蕩 |

#### F 老師 · Set 2

| 單字 | 詞性 | 中文 |
|---|---|---|
| develop | v. | 發展、發育 |
| chemical | n. | 化學物質 |
| sensitive | adj. | 敏感的 |
| comeback | n. | 恢復、反敗為勝 |
| deformed | adj. | 畸形的、變形的 |
| fertilizer | n. | 肥料 |
| native | adj. | 原生的、本土的 |
| introduce | v. | 引進 |
| devour | v. | 狼吞虎嚥 |
| convince | v. | 說服 |

#### F 老師 · Set 3

| 單字 | 詞性 | 中文 |
|---|---|---|
| citizen | n. | 居民、公民 |
| migrate | v. | 遷徙 |
| restore | v. | 恢復、修復 |
| settle | v. | 定居 |
| depend on | phr. v. | 依賴、依靠 |
| propose | v. | 提議 |
| fossil fuel | n. | 化石燃料 |
| fungus | n. | 真菌 |
| release | v. | 釋放、放走 |
| attract | v. | 吸引 |

#### F 老師 · Set 4

| 單字 | 詞性 | 中文 |
|---|---|---|
| transmitter | n. | 發射器、發報器 |
| iconic | adj. | 具代表性的、經典的 |
| nocturnal | adj. | 夜行性的 |
| burrow | n. | 地洞 |
| victim | n. | 受害者 |
| aggressive | adj. | 具攻擊性的 |
| implant | v. | 植入 |
| humidity | n. | 濕度 |
| abandoned | adj. | 被遺棄的、廢棄的 |
| decent | adj. | 還不錯的、像樣的 |

#### F 老師 · Set 5

| 單字 | 詞性 | 中文 |
|---|---|---|
| volunteer | n. | 志工、義工 |
| biodiversity | n. | 生物多樣性 |
| urban | adj. | 都市的、城市的 |
| document | v. | 記錄 |
| sample | n. | 樣本 |
| displace | v. | 使移位、迫使離開 |
| boulder | n. | 巨石、大圓石 |
| grip | v. | 緊握、抓牢 |
| squirmy | adj. | 扭來扭去的、坐立不安的 |
| track | v. | 追蹤 |

#### F 老師 · Set 6

| 單字 | 詞性 | 中文 |
|---|---|---|
| analysis | n. | 分析 |
| regularly | adv. | 定期地、規律地 |
| genetic | adj. | 基因的、遺傳的 |
| diversity | n. | 多樣性 |
| venomous | adj. | 有毒的 |
| dazzling | adj. | 耀眼的、令人驚豔的 |
| fragile | adj. | 易碎的、脆弱的 |
| fragmented | adj. | 破碎的、片段的 |
| generation | n. | 世代、一代 |
| magnificent | adj. | 壯麗的 |

#### C 老師 · Week 1

| 單字 | 詞性 | 中文 |
|---|---|---|
| fan | n. | 粉絲、迷 |
| popular | adj. | 受歡迎的 |
| all over | phr. | 遍及、到處 |
| athlete | n. | 運動員 |
| hockey | n. | 曲棍球 |
| documentary | n. | 紀錄片 |
| talented | adj. | 有天賦的 |
| comedy | n. | 喜劇 |
| marriage | n. | 婚姻 |
| row | n. | 排、列 |

#### C 老師 · Week 2

| 單字 | 詞性 | 中文 |
|---|---|---|
| equality | n. | 平等 |
| stereotype | n. | 刻板印象 |
| bias | n. | 偏見 |
| profession | n. | 職業、專業 |
| feminine | adj. | 女性化的 |
| masculine | adj. | 男性化的 |
| assume | v. | 假定、以為 |
| underestimate | v. | 低估 |
| encounter | v. | 遭遇、遇到 |
| pursue | v. | 追求 |

#### C 老師 · Week 3-4

| 單字 | 詞性 | 中文 |
|---|---|---|
| afraid of | phr. | 害怕…… |
| frightened | adj. | 受驚嚇的 |
| patient | adj. | 有耐心的 |
| absent | adj. | 缺席的 |
| teenager | n. | 青少年 |
| co-worker | n. | 同事 |
| relaxed | adj. | 放鬆的 |
| interview | n. | 面試 |
| assistant | n. | 助理 |
| salesman | n. | 推銷員、業務員 |

#### C 老師 · Week 5

| 單字 | 詞性 | 中文 |
|---|---|---|
| photographer | n. | 攝影師 |
| public | adj. | 公共的、公開的 |
| striking | adj. | 引人注目的、醒目的 |
| occasion | n. | 場合、時刻 |
| unit | n. | 單元 |
| masterpiece | n. | 傑作 |
| environmentalist | n. | 環保人士 |
| especially | adv. | 特別、尤其 |
| underwater | adj. | 水下的、水中的 |
| pianist | n. | 鋼琴家 |

#### C 老師 · Week 6

| 單字 | 詞性 | 中文 |
|---|---|---|
| engineer | n. | 工程師 |
| attractive | adj. | 吸引人的、迷人的 |
| occupation | n. | 職業 |
| lawyer | n. | 律師 |
| fine | adj. | 精緻的、高級的 |
| capture | v. | 捕捉（畫面）、拍下 |
| regular | adj. | 規則的 |
| server | n. | 服務生 |
| college | n. | 大學 |
| sharp | adj. | 鋒利的、尖銳的 |

#### C 老師 · Week 7-8

| 單字 | 詞性 | 中文 |
|---|---|---|
| observe | v. | 慶祝（節日）、遵守 |
| frequently | adv. | 經常地、頻繁地 |
| serious | adj. | 嚴重的 |
| culture | n. | 文化 |
| last | v. | 持續 |
| prosperous | adj. | 繁榮的、興旺的 |
| parade | n. | 遊行 |
| set off | phr. v. | 施放（煙火）、引爆 |
| at the stroke of | phr. | 在……整點時 |
| tradition | n. | 傳統 |
