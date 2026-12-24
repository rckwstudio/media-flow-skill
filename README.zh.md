# Media Flow Skill 媒體流技能

By rckwstudio。

[English](README.md)

發佈不再散亂，每週一個平穩節奏：agent 負責準備，您負責批准，每個結果均與您自己過去的帖文比較，不與陌生人的截圖比較。

Media Flow Skill 是一項免費 agent skill，供擁有真實帳號但時間不足的創作者、店舖、教練及小品牌使用。本技能完整覆蓋七個平台的每週節奏，附 Threads、YouTube、TikTok、Instagram、X、Facebook、小紅書七份完整 playbook。本技能負責準備與檢查，永遠不會代您發佈。

## 功能

- 一份帳號 context，只需填寫一次：定位、受眾、內容支柱、禁忌、官方支援路線及具名批准人。空白欄位會向您查詢，不會猜測。
- Routing 路由：context 與批准閘門永遠載入，每項工作再加入所需章節，包括規劃、寫作、留言、平台 playbook 或覆盤。
- Hook 與 payoff 檢查：開頭作出甚麼承諾，正文便須兌現甚麼承諾。
- Comment writer：讚賞、問題、公平批評、自身錯誤、挑釁與 spam 的分流，加上三個自我測試，不合格的模板式草稿會自行 reject。
- 七份完整 playbook，Threads、YouTube、TikTok、Instagram、X、Facebook、小紅書各一份，每份包括主要訊號、製作、分享、回覆、限制、量度、reject 規則、工作例子、決策樹、門檻、模板及反例。
- 每週覆盤，與自己同齡帖文的中位數比較，並按每個平台自身的時鐘判斷。
- 帳號持有人批准硬閘門：發佈、付費推廣、危機回覆、更正及置頂，永遠等待帳號持有人就該一項、該一次明確批准。沉默並非批准。

## 覆蓋範圍，事先說明

本技能覆蓋七個平台：Threads、YouTube、TikTok、Instagram、X、Facebook、小紅書。Facebook 演算法未經證實、未取得官方頁面，其 playbook 內已明確說明。上述七個平台以外的平台不在覆蓋範圍內。

## 證據，不列連結清單

主要主張均附證據等級，包括官方、官方但未量度、人工方法、未經證實、basis-limited 或起始假設，並附核證日期，讓您知道哪些可信、哪些需要在自己的帳號測試。本技能以一頁說明等級，不含外部來源連結、不列來源標題清單，因為未取得轉載授權。標明為起始假設的門檻是首次測試目標，並非基準；本文件不保證流量、完播、訂單或銷量。

## 使用方法

1. 與 agent 一同按 `SKILL.md` 第 2 節填寫帳號 context，另存為您自己的檔案，例如 `media-flow-context.md`，不要把帳號規則寫入 `SKILL.md` 本身：服務對象、永遠不提及的事項、實際營運的一至三個平台，以及批准人。
2. 請 agent 安排一週工作：例如「使用 media-flow-skill 為我安排本週 Threads 帖文，並整理我尚未回覆的留言」。
3. 每份草稿逐份批准、修改或丟棄。草稿可以一併呈交，批准永遠不作批量處理。每次發佈之前，須就該一次發佈再次逐次批准，批准草稿不等於批准發佈。
4. 星期五與 agent 檢視早期訊號，到達 verdict checkpoint 才判斷 format 去留，Threads、TikTok、Instagram、X、Facebook 為 7 日，YouTube 與小紅書為 30 至 90 日。

每個發佈決定均由帳號持有人作出。未獲批准的方向，不要公開發佈。

## 安裝

```bash
npx skills add rckwstudio/media-flow-skill
```

或將 `SKILL.md` 複製到您 agent 的 skills 資料夾，例如 `~/.claude/skills/media-flow-skill/SKILL.md`，再重新啟動 agent。其他 agent 使用各自的 skills 資料夾，請將檔案放到 agent 載入技能的位置。

## 安全設計

技能檔案本身是純文字，內部沒有 script、沒有下載、沒有網絡呼叫、不索取憑證。`npx skills add` 安裝路徑有所不同，該工具本身會下載並執行程式以取得檔案。如希望完全沒有安裝時執行，請先逐行閱讀 `SKILL.md`，再手動複製到 skills 資料夾。信任之前逐行閱讀，正是重點所在。

By rckwstudio。

## 版權

Copyright (c) 2026 rckwstudio，版權所有。本技能可免費原樣使用；未經許可，不得轉售、再散佈或散佈改作版本。詳見 [COPYRIGHT](COPYRIGHT)。
