# Changelog

All notable changes to CORA Web SDK are recorded here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `POST /t/s` 新增四個未曝光原因：`unsupported_template`（這版 SDK 不支援該模組 / 樣板）、`render_failed`（渲染元件包下載失敗或畫面產生失敗；原本報 `display_rule_not_met`）、`already_on_page`（頁面上已有同一活動）、`selector_wait_abandoned`（內嵌活動等待插入點時離開頁面；切到背景不算）。這些情況原本不回報，報表全部落入「尚未完成判定」（SPEC-010 v1.0.82 §12.2）
- **行為變更**：`display_rule_not_met` 拆成細項（SPEC-010 v1.0.83 §12.2）：顯示時機沒到依類型報 `scroll_not_reached` / `time_not_reached` / `exit_intent_not_fired`；渲染元件包或素材還在載入時離開報 `load_abandoned`；同位置被更高優先序取代報 `priority_lost`、同優先序輪替沒抽中報 `rotation_lost`。`display_rule_not_met` 只剩未知顯示時機類型與「頻率上限暫擋後位置被較低優先序佔走」兩種情況

### Fixed
- Email 收集的訂閱（`POST /api/v1/identity/opt-in`）改帶 `X-Cora-Site` 與 init 設定的 `writeKey`，讓後端能判定同意屬於哪個品牌的企業；同集團有多個企業時，未帶品牌的訂閱會被拒絕（SPEC-003 §8.1）。未設定 `writeKey` 時只帶 `X-Cora-Site`，後端改以網頁來源網域判定
- 內嵌活動還在等待插入位置（最多 10 秒）時訪客就離開本頁，不再回報 `selector_not_found`，改報 `selector_wait_abandoned`（見上方 Added）；等滿 10 秒仍找不到才回報 `selector_not_found`
- 舊版 `url_pattern` glob 比對改為線性掃描，多個 `*` 夾重複字元時不再發生災難性回溯而卡住訪客主執行緒；比對語意不變

### Changed
- **行為變更**：SDK 把 `cora_id` 另存在頁面自己網域的第一方 cookie `_cora_cid`（`Path=/`、`Max-Age=63072000`、`SameSite=Lax`，https 加 `Secure`；`Domain` 取 `GET /identity` 回傳的 `cookie_domains` 中涵蓋目前主機的最長一筆，都不符或尚未取得時為 host-only）。初始化時若記憶體沒有 `cora_id`，先讀回 `_cora_cid` 的合法 UUID，第一個 `GET /identity` 就帶 `X-Cora-Client-Id`；取得新身分（`GET /identity` 200、`profile_switched`、採用 `_cora_link`、`anonymize()` 完成）時同步更新；`anonymize()`、`reset()` 與品牌停用時立即刪除。非 `tvbs.com.tw` 網域的網站（瀏覽器拒收 API 的 HttpOnly `cora_id` cookie）因此不必設 CNAME 也能跨頁維持同一個訪客；`tvbs.com.tw` 網域仍以 HttpOnly cookie 為準。cookie 被封鎖時靜默退回只存在記憶體。頁面已有合法 `_cora_cid`（或 `cora_id` cookie）時不使用 `_cora_link`：cid 相同不需要、不同則拒絕；沒有已存身分時才送 `X-Cora-Link`，該請求不帶 `X-Cora-Client-Id`，連結的 cid 只放記憶體，以伺服器 200 回的 `cora_id` 為準才寫入 `_cora_cid`；請求失敗或非 200/204 時連記憶體也不保留。`anonymize()` 以換成暫時 ID 前的 `cora_id` 送 `X-Cora-Client-Id`，讓後端找到要作廢的身分。`POST /identity/collect`、`/identity/opt-in`、`/identity/anonymize` 與 `POST /profile/attributes` 也帶 `X-Cora-Client-Id`（`cora_temp_*` 與非 UUID 不送）。`Domain` 是公共後綴（如 `github.io`）被瀏覽器拒收時，改寫 host-only
- **行為變更**：內嵌卡片「大圖卡」`card-hero`、「圖左文右」`card-side`、「首屏精簡」`card-compact` 沒填按鈕文字、`cta_action` 不是 `dismiss` 且有可用的點擊網址時，不畫按鈕，改把標題渲染成帶底線的連結並讓整張卡片可點，追蹤與轉換同按鈕（原本只有 `card-text`）；`card-compact` 沒有按鈕時不再保留按鈕欄空位。`card-side` 沒有按鈕時，標題與內文整塊在圖片高度內上下置中（原本貼齊上方）；有按鈕時版面不變。`card-hero` / `card-side` / `card-text` 的內文一律照換行顯示（`white-space: pre-line`）。兩者都是渲染層變更，**不用重新存檔，SDK 發版後立即對已上線活動生效**：有網址沒按鈕文字的活動點擊數與 `cta_click` 會開始增加，內文含換行的卡片可能變高（SPEC-010 §4.2.2 v1.0.78）。Email 收集、彈出視窗樣板與橫幅類不變
- **行為變更**：移除內建跨網域預設清單 `["tvbs.com.tw"]`（`DEFAULT_CROSS_DOMAIN_ALLOWLIST`）。未傳 `crossDomainAllowlist` 時只採用 `GET /identity` 回傳的 `cookie_domains`；同一頁尚未取得清單（請求失敗、回應沒帶欄位或回空陣列）時，任何連結都不附加 `_cora_link`，避免把 `cora_id` 帶到其他集團的網站（SPEC-002 v0.9.6 §4.2）。伺服器回空陣列時不再沿用先前的清單。需要固定清單的網站請明確傳入 `crossDomainAllowlist`
- Bundle 體積預算放寬為原本的 2 倍（gzip warning／hard limit）：`cora.min.js` 26／28 KB、`cora-campaigns.min.js` 18／20 KB、`cora-picker.min.js` 14／16 KB（SPEC-002 §8.2）

### Removed
- 移除 `window.__CORA_APP_ID__` 與 init 的 2 秒等待（SPEC-002 v0.8.2）

### Added
- 裝置類型新增電視：智慧電視瀏覽器（Tizen、webOS、Android TV、Fire TV 等 UA）改判為 `tv`，先於視窗寬度判斷；設了裝置條件但未勾「電視」的活動不再於這些瀏覽器顯示
- 內嵌行銷卡片 7 個樣板支援寬度／高度填滿（SPEC-010 §4.2.10）：`width_mode: fill` 時寬度 100%、不套 `max_width`、上下外距 0、不置中；`height_mode: fill` 只在插入方式為取代內容（`insert: fill`）時生效（其他插入方式視同跟著內容）：宿主元素與卡片高度 100% 插入容器、上下外距 0、超出隱藏，`card-compact` 不套最小高度，文字類依 `valign` 定位（沒有 `valign` 的樣板靠上），橫幅類圖片 `object-fit: cover` 置中；容器沒有固定高度時橫幅照 `image_ratio` 比例；網頁未宣告 doctype（quirks mode）時不支援高度填滿，一律跟著內容。沒有這兩個 token、值為預設或不認得的值時輸出與先前完全相同；Email 收集與問卷不套用
- 內嵌卡片新增「純文字輪播」`card-text-carousel`，並擴充「純文字」`card-text`（SPEC-010 §4.2.9）：輪播一次一則、往左滑且最後一則無縫接回第一則、不畫圓點與箭頭、懸停與分頁隱藏時暫停、減少動態時只保留觸控滑動，每則整塊是連結、文字照換行、高度取最高那則；兩者可放一張貼齊左或右緣的圖片（不隨輪播移動）、`show_frame` 可關閉外框；`card-text` 的 `title_format` / `body_format` 套用整段文字格式。沒有 `*_format` 的舊活動照舊 token 呈現，畫面不變
- 問卷渲染器（SPEC-010 §4.3.9.4）：一題一屏、五種題型、必答題作答後才能送出、按鈕文字依 `is_final` 切換、頂部圖片、`survey-default` 樣式 tokens、感謝畫面與完成後前往網址（另開分頁於點擊當下開啟）；題目來源可替換，另附後台預覽用的本機模擬器 `campaign-survey-sim.js`
- 問卷接上線上流程：先呼叫 `/survey/open` 拿到題目才插入並計曝光、逐題呼叫 `/survey/answer`（`keepalive`）、送 `survey_displayed`，未完成就關閉時送 `survey_abandoned`（`reason: dismissed`）；`409 ENG_SURVEY_COMPLETED` 視為完成；預覽連結不開問卷，改在預覽橫幅提示「問卷請在編輯器內預覽」
- 內嵌卡片新增「橫幅」`card-banner` 與「輪播橫幅」`card-banner-carousel`：整張圖可點、`image_ratio` 原圖 / 4:1 / 16:9 / 1:1（輪播不接受原圖，預設 4:1），輪播沿用既有自動輪播、懸停暫停與滑動；首張圖載入完成才插入並計曝光（SPEC-010 §4.2.8）
- `CORA.getVariant(key)`：網站旗標實驗（SPEC-021 §5.6）。組別由品牌 manifest 的 `experiments` 在本機計算（與後端共用 §3.4 test vector），`onReady` 前與未進入實驗流量時回對照組、實驗不在 manifest 時回 `null`；分到組別時經 `/track` 送 `$experiment_exposure`，同一實驗每個 UTC 日一次。最近一次的 manifest 實驗設定存於 `_cora_flags`，換頁後在 manifest 回來前即可回答
- `CORA.getVariantAsync(key, { timeoutMs })`：等本頁 manifest 與 `cora_id` 就緒才回傳，讓第一次造訪的第一頁也能分組；逾時（預設 1500 ms）或 manifest 失敗回對照組，實驗不在 manifest 回 `null`，不會 reject。manifest 的 variant `payload` 保留給後續版本，SDK 暫不提供讀取
- 活動 `placements[].when` 與 `page_rules[].when` 支援後端產生的 `url.regex`（比對完整網址，優先於 `url_pattern`）；regex 無法編譯時視為不命中（fail-closed），品牌 manifest 閘門同步套用
- 活動生命週期上限（eligible 回應的 `lifecycle_cap`，沒有時取 frequency_caps 的 unit=campaign 列）改由 SDK 在本機（`_cora_camp_{id}_lifetime`）同步累計並擋下，補強 Backend 非同步計數在寫入積壓時的落差（SPEC-010 §6.2）
- `CORA.appendUserAttribute(key, values)`：對陣列型使用者屬性做 `array_add`（不覆寫既有值），單值自動正規化為陣列並送 `POST /api/v1/profile/attributes` body `{ source: "sdk_web", append: { [key]: [...] } }`（SPEC-002 §12 / SPEC-009 §9.2）；200 回應含非空 `rejected` 時 dev 模式 console.warn 印出 `rejected` 與 `reject_reasons`，production 靜默——既有 `setUserAttributes` 的三處 `console.warn` 也一併補上此 dev-mode gate
- 行銷活動顯示層重做（SPEC-010 v1.0）：單一編排、全面 Shadow DOM、樣式以型別化 tokens（`--cora-*` CSS 變數）注入；顯示元件拆成獨立的 `cora-campaigns.min.js`，只在本頁符合任一活動頁面規則時才載入；新增 `init({ campaignRendererUrl })`（以 GTM 等程式碼注入 SDK 時必填）
- 浮動燈箱、輪播燈箱樣板；inline 以 CSS 選擇器 `placements[]` 定位
- 活動排除頁面 `content.page_excludes`（SPEC-010 §4.5.1）：執行後端產生的 `regex` 比對本頁網址，任一命中即不顯示並回報 `context_not_met`；regex 無法執行時視為命中（fail-closed）；inline 與浮層共用，預覽模式略過
- 活動連結開啟方式 `content.link_target`（SPEC-010 §4.1）：`_self` 在目前分頁開啟，未設定或 `_blank` 維持另開分頁；套用於按鈕、圖片彈窗、浮動燈箱與輪播燈箱每一張
- 宿主排除開關 `window.coraSuppress`（INTEGRATION.md §4.6）
- 活動預覽連結 `cora_preview=<token>`：同瀏覽器同網站維持 24 小時、頁面頂端提示條與「退出預覽模式」，預覽流量不計入成效
- 曝光 / 點擊改走統一追蹤服務網址（SPEC-019），未曝光原因每頁彙總一筆 beacon
- 每 3 秒定時 flush（`FLUSH_INTERVAL_MS`，對標 PostHog `request-queue.ts` `DEFAULT_FLUSH_INTERVAL_MS`）：修正自動 `page_view` 因繞過公開 `track()` wrapper 而不觸發送出、只能堆在離線佇列等下次回訪的問題（issue #1312）
- `fetch` 條件式帶 `keepalive`（body < ~52KB 時，對標 PostHog `request.ts` `KEEP_ALIVE_THRESHOLD`）：讓 `pagehide` 觸發的最後一次送出較不易被瀏覽器直接取消（issue #1312）
- 內容維度自動採集：每個事件的 properties 自動夾帶 `content_url` / `content_id` / `content_title` / `content_category` / `content_tags`，來源三層（`window.coraData` → Open Graph / JSON-LD 標準標記 → 分站標籤區塊），page 級生命週期（路由變更即清空）；另帶 `_content_source` 診斷欄位標示各欄位取自第幾層
- SPA 防呆：`<head>` 的 canonical/og:url 與網址列路徑不一致時，捨棄第 2、3 層的值且不快取（router 先 pushState、後更新 head，此時 DOM 仍是上一篇）。**SPA 站需呼叫 `CORA.setPageContext()` 才會有內容欄位**，詳見 INTEGRATION.md §4.3
- `CORA.setPageContext({...})` 公開 API — SPA 換頁時由站方宣告當前頁內容（每個路由呼叫一次）
- `event-dictionary/events/page_view/1-1-0.json`：新增選填 `content_tags` / `content_title` / `content_url`（SPEC-005 §7.2 Revision，1-0-0 保留）
- `X-Cora-Link` header on `GET /api/v1/identity` when SDK Step 1 adopts `_cora_link.cid` — enables backend cross-domain reconcile (SPEC-002 §3.11 + SPEC-003 §4.4, issue #475 Phase 3)
- `_pendingCoraLink` consume-once internal state (cleared on `_resolveIdentity` finally + `reset()`)

### Changed
- 內部模組格式統一為 ESM（7 檔），移除 session.js 內聯 generateUUIDv4 重複實作；bundle 13054 → 12286 bytes gzip，公開 API 無變更

### Fixed
- Cross-domain `_cora_link` adoption now actually persists across registrable domains: previously SDK wrote `cid` to memory but it was overwritten by backend's new ID (PRD-002 / SPEC-002 §4 spec drift, ratified 2026-05-10)
- 連結裝飾只在跨 registrable domain 時發生：同主網域（含跨子域）的連結不再附加 `_cora_link`。原行為讓站內每次點擊都產生唯一 query param，CDN cache key 含全部參數時等同全數回源；同主網域 cookie 本就以 `Domain=.tvbs.com.tw` 共享，裝飾不帶來識別能力（PR #1458）
- 活動機會不再有未回報的結果：SPA 換頁時仍留在畫面上的彈窗／燈箱，新頁面第一次查詢即列入 `known_campaign_ids`（不再計新機會），後端仍回傳時不重新渲染、不消耗頻率、不佔位置，改以新回應的 token 在 `/t/s` 回報 `carried_over: 1`；內嵌活動沒有任何插入規則符合本頁時回報 `context_not_met`（原本靜默結束）；切到背景時不再把仍在等待事件條件的活動標為 `context_not_met`，留到離開頁面才判斷（issue #2429）（SPEC-010 §4.4 / §4.5 / §4.10）
- 浮層 / 燈箱活動改為逐活動比對自己的 `page_rules`：原本只經過品牌層 manifest 聯集，只要同品牌另一個活動命中本頁（或有活動未設頁面條件），浮層就會出現在未指定的頁面。未命中時不顯示、不搶位置、回報 `context_not_met`；預覽模式照舊略過（SPEC-010 §4.5 / §4.10）

## [0.2.0] - 2026-04-29
### Added
- Phase 2a tracking modules: session, track, flush, page-view auto-capture
- anonymize grace flush window (SPEC-009 §5.2)
- Cross-domain _cora_link decoration
- onReady() strict (a) semantics with token-based unsubscribe
- brand-disabled 410 tombstone (SPEC-003 §11.2)

## [0.1.0] - 2026-04-03
### Added
- Initial release: identity resolution (GET /identity), collect (POST /collect), anonymize
- CiamWatcher: auto-collect member_id from cora_uid cookie
- CoraRef: localStorage-based cross-page ref management
