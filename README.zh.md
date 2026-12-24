# Media Flow Skill 媒體流技能

By rckwstudio。

[English](README.md)

發帖唔再散亂，一星期一個平穩節奏：agent 準備，你批准，每個結果都同你自己過去嘅帖比較，唔同陌生人嘅截圖比較。

Media Flow Skill 係一個免費 agent skill，俾有真帳號但時間唔夠嘅創作者、店舖、教練同小品牌用。呢個Free 完整覆蓋七個平台嘅每週節奏，附 Threads、YouTube、TikTok、Instagram、X、Facebook、小紅書七份完整 playbook sample。佢負責準備同檢查，永遠唔會代你發佈。

## 它做甚麼

- 一份帳號 context，填一次就夠：定位、受眾、內容支柱、禁忌、官方支援路線、同具名批准人。空白欄位會問你，不會猜測。
- Routing 路由：context 同批准閘門永遠載入，每項工作再加需要嗰節，規劃、寫作、留言、平台 playbook 或者覆盤。
- Hook 同 payoff 檢查：開頭承諾乜，正文就要兌現乜。
- 精簡版 comment writer：讚賞、問題、公平批評、自己錯誤、挑釁同 spam 嘅分流，加上三個自我測試，唔合格嘅模板式草稿自己 reject。
- 七份完整 playbook sample，Threads、YouTube、TikTok、Instagram、X、Facebook、小紅書各一份，每份有主要訊號、製作、分享、回覆、限制、量度、reject 規則、工作例子、決策樹、門檻、模板同反例。
- 每週覆盤，同自己同齡帖嘅中位數比較，跟每個平台自己嘅時鐘判斷。
- 帳號持有人批准硬閘門：發佈、付費推廣、危機回覆、更正同置頂，永遠等帳號持有人就該一項、嗰一次明確批准。沉默唔係批准。

## Sample 封頂，講明先

六份 sample playbook 係Pro core tier 嘅完整深度；Facebook 演算法未證實、未取得官方頁，包內講明。佢哋係封頂示範，唔係承諾每個平台同等深度：Pro 26 份 playbook 分 core-supported、supporting、optional-or-caution 三層，包內寫明。

## 證據，唔列連結清單

主要講法有證據等級，官方、官方但未量度、人手方法、未證實、basis-limited 或者起始假設，連核證日期，你知邊啲可信、邊啲要喺自己帳號試。Free 一頁講清等級，不含外部來源連結、不列來源標題清單，因為未取得授權轉載。標明起始假設嘅門檻係第一次測試目標，唔係基準；呢度冇任何嘢保證流量、完播、訂單或者銷量。

## 如何使用

1. 同 agent 一齊按 `SKILL.md` 第 2 節填帳號 context，另存一份自己嘅檔案，例如 `media-flow-context.md`，不要把帳號規則寫入 `SKILL.md` 本身：服務邊個、乜嘢永遠唔講、實際行邊一至三個平台、邊個批准。
2. 叫佢排一星期：例如「用 media-flow-skill 幫我排今個星期 Threads 帖，同整理我欠嘅回覆」。
3. 每份草稿逐份批准、修改或者丟棄。草稿可以一齊呈交，批准永遠不批量。每次發佈之前，就該一次發佈再逐次批准，批准草稿不等於批准發佈。
4. 星期五同 agent 睇早期訊號，去到 verdict checkpoint 先判斷 format 去留，Threads、TikTok、Instagram、X、Facebook 7 日，YouTube 同小紅書 30 至 90 日。

帳號持有人做每個發佈決定。未批准嘅方向，不要公開發佈。

## Free vs Pro

| 範圍 | Free（呢個 repo） | Pro（media-flow-pro） |
|---|---|---|
| 帳號 context 同 routing | 有 | 有，模板更完整 |
| Hook 同 payoff | 有 | 核心模組入面有 |
| Comment writer | 精簡版：分流、三個測試、DM 同 injection 安全 | 完整版：例子庫、平台回覆矩陣、voice 校準、十六項 QA |
| 平台 playbook | 7 份完整 sample：Threads、YouTube、TikTok、Instagram、X、Facebook、小紅書 | 其餘 19 份 playbook（合共 26 份分三層，唔係同等深度） |
| 覆盤 | 精簡每週覆盤，同自己中位數比較 | 量度狀態機、judged sets、retry 上限、覆盤記錄、reuse ledger |
| 剪片同跨平台改作 | 冇 | 有完整流程 |
| 變現同危機模組 | 只有批准閘門同安全紅線 | 完整模組連 authority tiers |
| Shadow mode | 每份草稿逐份等批准 | 逐 draft kind 計畢業，只改呈交節奏同批量大小；逐項批准永遠不放寬 |

Pro 上架時經銷售頁提供，價錢、退款條款同更新承諾以該頁為準，本 repo 不預先承諾。Free 同 Pro 都唔保證流量、完播、訂單或者銷量。

## 安裝

```bash
npx skills add rckwstudio/media-flow-skill
```

或者將 `SKILL.md` 複製到你 agent 嘅 skills 資料夾，例如 `~/.claude/skills/media-flow-skill/SKILL.md`，再重新啟動 agent。其他 agent 用各自嘅 skills 資料夾，將檔案放到 agent 載入技能嘅位置。

## 安全設計

技能檔案本身係純文字，內裡冇 script、冇下載、冇網絡呼叫、唔索取憑證。`npx skills add` 安裝路徑唔同，該工具本身會下載並執行程式以取得檔案。如果你希望完全冇安裝時執行，先逐行讀完 `SKILL.md`，再手動複製到 skills 資料夾。信任之前逐行讀完，呢個正係重點。

By rckwstudio。

## 版權

Copyright (c) 2026 rckwstudio，版權所有。可免費原樣使用；未經許可，不得轉售、再散佈或散佈改作版本。詳見 [COPYRIGHT](COPYRIGHT)。
