# CORA Web SDK 整合指南

**版本**：v0.2.0 | **適用對象**：品牌站前端工程師

本指南說明如何在品牌站（news、supertaste、woman、health、cars 等）引入 CORA Web SDK，從安裝到常見場景一步到位。

---

## 目錄

1. [快速開始](#1-快速開始)
2. [初始化參數說明](#2-初始化參數說明)
3. [Identity API](#3-identity-api)
4. [Tracking API](#4-tracking-api)
5. [Cross-domain 跨子網域連結](#5-cross-domain-跨子網域連結)
6. [Consent / CIAM 自動登入串接](#6-consent--ciam-自動登入串接)
7. [常見問題與除錯](#7-常見問題與除錯)
8. [版本與相容性](#8-版本與相容性)

---

## 1. 快速開始

SDK 以全域 `window.CORA` 掛載，支援 CDN `<script>` 引入或 npm 安裝後 self-host。

### 方式 A：CDN `<script>` 引入（推薦一般品牌站）

```js
<!-- 放在 <head> 最後或 <body> 最後 -->
<script src="https://sdk.tvbs.com.tw/cora/cora.min.js"></script>
<script>
  CORA.init({
    brand: 'news',
    apiEndpoint: 'https://cora.tvbs.com.tw',
    writeKey: 'YOUR_WRITE_KEY',
  }).then(function (result) {
    console.log('cora_id:', result.cora_id, 'is_new:', result.is_new);
  });
</script>
```

### 方式 B：npm 安裝後 self-host

```js
// 目前 package 僅 dist/cora.min.js（IIFE），不提供 ESM named-export。
// 將 dist/cora.min.js 放入自有 CDN 或 public/static 目錄，再以 <script> 載入。
// 目前沒有發佈 npm 套件：在本 repo 執行 npm ci && npm run build 取得 dist/cora.min.js
```

### 第一個 track 呼叫

```js
CORA.init({
  brand: 'news',
  apiEndpoint: 'https://cora.tvbs.com.tw',
  writeKey: 'YOUR_WRITE_KEY',
}).then(function () {
  // init 成功後才呼叫 track
  CORA.track('button_click', { button_id: 'hero-cta' });
});
```

> **提示**：`CORA.track()` 在 `init()` 完成前呼叫也安全 —— SDK 會先將 event 放入 pre-init 佇列，`init` 成功後自動重送，不需要手動等待。

---

## 2. 初始化參數說明

`CORA.init(config)` 的 `config` 物件定義如下。

| 參數 | 必填 | 型別 | 預設值 | 說明 |
|------|------|------|--------|------|
| `brand` | 必填 | `string` | — | 品牌代碼，例如 `"news"`、`"supertaste"`。必須與後端 CORA 設定一致。 |
| `apiEndpoint` | 必填 | `string` | — | CORA 後端 API 的 base URL，不含尾端斜線，例如 `"https://cora.tvbs.com.tw"`。 |
| `writeKey` | 選填 | `string` | `""` | 品牌寫入金鑰（public write key），用於 `POST /api/v1/track` 及 `setUserAttributes` 的 `Authorization: Bearer` header。不填則 tracking 無 auth header（視後端設定是否拒絕）。 |
| `crossDomainAllowlist` | 選填 | `string[]` | 伺服器清單 | `_cora_link` 跨域裝飾允許清單。SDK 在使用者點擊連結到清單內的域名時自動附加 `_cora_link` query param。未傳時使用 `GET /identity` 回傳的 `cookie_domains`；同一頁尚未取得清單時不附加（見 §5.1）。 |
| `defaultTracking.pageViews` | 選填 | `boolean` | `true` | 是否自動捕捉 `page_view` 事件（含 SPA pushState / popstate / hashchange 觸發點）。設為 `false` 可關閉。 |
| `campaignRendererUrl` | 選填 | `string` | 自動推導 | 行銷活動顯示元件 `cora-campaigns.min.js` 的完整網址（`http(s)://` 開頭）。一般以 `<script src=".../cora.min.js">` 載入時不需設定，SDK 會從同一路徑推導；**透過 Google Tag Manager 等以程式碼注入 SDK 時必須設定**，否則頁面上的行銷活動不會顯示。 |

#### 範例：完整初始化

```js
CORA.init({
  brand: 'supertaste',
  apiEndpoint: 'https://cora.tvbs.com.tw',
  writeKey: 'wk_live_abc123',
  crossDomainAllowlist: ['tvbs.com.tw', 'tvbs.com', 'custom-partner.com'],
  defaultTracking: {
    pageViews: true,
  },
});
```

#### 關閉自動 page_view

```js
CORA.init({
  brand: 'news',
  apiEndpoint: 'https://cora.tvbs.com.tw',
  writeKey: 'wk_live_abc123',
  defaultTracking: {
    pageViews: false,  // 自行控制 page_view 時機
  },
});
```

> **注意**：`defaultTracking.pageViews` 的設定必須在 `init()` 時傳入，或在 `init()` 之前呼叫 `CORA.configure()` 套用。`init()` 完成後再修改無效，因為事件監聽器已在 init 時期綁定。

#### configure() 預先設定（init 前呼叫）

```js
// 在 init() 之前呼叫
CORA.configure({
  defaultTracking: { pageViews: false },
});

CORA.init({
  brand: 'news',
  apiEndpoint: 'https://cora.tvbs.com.tw',
  writeKey: 'wk_live_abc123',
});
```

---

## 3. Identity API

SDK 管理每個訪客的 `cora_id`（UUID v4）。以下說明如何取得 `cora_id`、監聽初始化完成，以及匿名化。

### 3.1 取得 cora_id（onReady）

`onReady()` 是取得 `cora_id` 的標準方式。init 完成前登錄的 callback 會在 init 成功後自動觸發；init 已完成時則同步觸發。

```js
const unsubscribe = CORA.onReady(function (visitor) {
  console.log('cora_id:', visitor.cora_id);  // UUID v4
  console.log('is_new:', visitor.is_new);    // true = 首次訪客
});

// 如果不再需要這個 callback，可以取消訂閱
unsubscribe();
```

> `onReady()` 是一次性觸發（one-shot）：每個 callback 只會被呼叫一次。`anonymize()` 之後不會再次觸發 `onReady`。

### 3.2 init() 返回的 Promise

```js
CORA.init({ brand: 'news', apiEndpoint: '...', writeKey: '...' })
  .then(function (result) {
    // result.cora_id — UUID v4；若 init 失敗（網路錯誤等）為空字串
    // result.is_new  — true = 首次訪客
    console.log(result.cora_id, result.is_new);
  })
  .catch(function (err) {
    // brand 或 apiEndpoint 缺少時會 reject
    console.error(err.message);
  });
```

### 3.3 collect()（主動送出識別資料）

當使用者登入後，將 PII 資料傳給 SDK 以建立或合併識別。支援的欄位：`email`、`phone`、`memberId`、`lineId`。

```js
// 使用者登入後呼叫
CORA.collect({
  email: 'user@example.com',
  memberId: 'M123456',
}).then(function (result) {
  console.log('cora_id:', result.cora_id);
  console.log('profile_switched:', result.profile_switched);
});
```

> 可以在 `init()` 完成前呼叫 `collect()`，SDK 會先佇列等 init 成功後自動執行。

### 3.4 anonymize()（清除識別 / 登出）

使用者登出時呼叫。SDK 會先等候 3 秒 grace 窗口將已佇列的 events 全速送出，然後向後端申請新的匿名 `cora_id`。

```js
// 使用者登出
CORA.anonymize().then(function (result) {
  console.log('新的匿名 cora_id:', result.cora_id);
});
```

### 3.5 reset()（測試用 / 完整清空）

清除 SDK 全部本地狀態（cookie、localStorage、session），通常僅測試環境使用。不會呼叫後端。

```js
CORA.reset();
```

---

## 4. Tracking API

SDK 提供手動 `track()`、自動 `page_view` 捕捉，以及 `setUserAttributes` / `setUserAttribute` 設定使用者屬性。

### 4.1 CORA.track(eventType, properties)

手動送出自訂事件。fire-and-forget，不返回 Promise，不會 throw。

```js
// 基本用法
CORA.track('video_play', {
  video_id: 'vid-001',
  duration_sec: 180,
});

// eventType 是必填的非空字串
// properties 是選填的 plain object（不接受 Array、Date 等型別）
CORA.track('article_read', {
  article_id: 'a-20260101',
  category: 'politics',
  scroll_depth_pct: 75,
});
```

**SDK 自動填入的欄位**（不需要也不應該自行帶入這些欄位）：

| 欄位 | 說明 |
|------|------|
| `cora_id` | 當前訪客 ID，flush 時取最新值 |
| `event_id` | 自動產生的 UUID v4 |
| `session_id` | 當前 session，flush 時取最新值 |
| `platform` | 固定為 `"web"` |
| `brand` | 來自 init 的 brand 值 |
| `timestamp` | 事件建立時的 ISO 8601 時間 |

> 如果 properties 中帶入 `cora_id`、`event_id`、`platform`、`brand`、`session_id`，SDK 會自動移除，以 SDK 管理的值取代。

### 4.2 自動 page_view 捕捉

預設開啟（`defaultTracking.pageViews: true`）。SDK 自動在以下 5 個時機送出 `page_view`：

1. 頁面初次載入（DOMContentLoaded 或 SDK 晚於 DOM load 時）
2. `history.pushState()` 呼叫後（SPA 路由切換）
3. `history.replaceState()` 呼叫後
4. `popstate` 事件（瀏覽器上一頁 / 下一頁）
5. `hashchange` 事件（hash 路由）

SDK 會自動去重：同一個 `pathname + search` 連續觸發時只送一次。

自動捕捉的 `page_view` properties：

| 欄位 | 說明 |
|------|------|
| `page_location` | `window.location.href` |
| `page_title` | `document.title` |
| `page_referrer` | 前一個路徑（SPA 內）或 `document.referrer`（初次進入） |
| `page_path` | `window.location.pathname` |

關閉自動捕捉、改為手動觸發：

```js
CORA.init({
  brand: 'news',
  apiEndpoint: 'https://cora.tvbs.com.tw',
  writeKey: 'wk_live_abc123',
  defaultTracking: { pageViews: false },
});

// 自行決定時機送出
CORA.track('page_view', {
  page_location: window.location.href,
  page_title: document.title,
  page_referrer: document.referrer,
  page_path: window.location.pathname,
});
```

### 4.3 內容維度自動採集 / setPageContext()

每一個事件（含自動 `page_view`）的 properties 會自動夾帶目前頁面的五個內容欄位，讓受眾區隔能做到「看過某分類 / 某標籤文章的人」。**整頁載入（含 SSR、MPA、瀏覽器重新整理）零設定**，SDK 直接讀站上既有的標準標記。

> ⚠️ **SPA 站（woman / health / supertaste 等 client-side routing）必須呼叫 `CORA.setPageContext()`**，否則**換頁後那一筆 `page_view` 不會有任何 content 欄位**。原因見下方「SPA 換頁」段——這不是例外情況，是所有主流框架的常態。

| 欄位 | 型別 | 取值順序 |
|------|------|---------|
| `content_url` | string | `<link rel="canonical">` → `og:url` |
| `content_id` | string | 上述網址的最後一段路徑 |
| `content_title` | string | JSON-LD `headline` → `og:title`（headline 優先，因為 `og:title` 常帶站名後綴或 SEO 標題）|
| `content_category` | string | `article:section` → JSON-LD 麵包屑末項 → `articleSection` |
| `content_tags` | string[] | `article:tag` → JSON-LD `keywords` → 該站自己的標籤區塊 |

取不到值的欄位不會出現在 properties（不會塞空字串）。`content_category` / `content_tags` 只在文章頁採集——判定條件是 `og:type=article` **且** 頁面層級 JSON-LD 的 `@type` 為 `Article` / `NewsArticle` / `BlogPosting`，所以列表頁、優惠頁不會被貼上錯誤分類。

事件另外會帶一個 `_content_source` 診斷欄位（如 `{"content_tags": 3}`），標示每個欄位取自第幾層來源（1 = 站方宣告、2 = 標準標記、3 = 分站標籤區塊），供後台統計覆蓋率、偵測站台改版。它不屬於事件字典契約。

**站方宣告（優先於上表）**：在 SDK script 之前宣告 `window.coraData`，即可覆蓋任一欄位。

```html
<script>
  window.coraData = {
    content_title: '插管、氣切哪個更痛苦？',
    content_url: 'https://health.tvbs.com.tw/medical/365307',
    content_category: '醫療焦點',
    content_id: '365307',
    content_tags: ['氣切', '插管'],
  };
</script>
<script async src="https://sdk.tvbs.com.tw/cora/cora.min.js"></script>
```

**SPA 換頁：站方必須呼叫 `setPageContext()`**

內容 context 是 **page 級**，SDK 在每次路由變更時清空。但**清空之後不會立刻讀到新頁的資料**——所有主流 router（Next.js / Vue Router / React Router）都是先呼叫 `history.pushState()`、之後才重新渲染 `<head>`，而 SDK 的自動 `page_view` 就在 pushState 當下送出。那個瞬間 DOM 裡的 metadata 還是上一篇。

SDK 的處理方式：**比對 `<head>` 裡的 `canonical` / `og:url` 與網址列路徑，兩者不一致就整批捨棄第 2、3 層的值**（寧可沒資料，也不要把上一篇的分類掛在這一篇的網址下）。因此在站方沒有宣告的情況下，SPA 換頁那筆 `page_view` 的 content 欄位會是空的；等 `<head>` 更新後，之後的事件才會恢復（結果不會被快取，所以會自動修復）。

站方宣告（第 1 層）**不受此限**——換頁後宣告的值立即生效。請在新路由渲染時呼叫一次：

```js
// 每次換頁呼叫一次（越早越好，最好與 router 的導頁動作同步）
// 上一頁設定的值已在路由變更時被清掉，不會殘留
CORA.setPageContext({
  content_title: article.title,
  content_url: article.canonicalUrl,
  content_category: article.category,
  content_id: String(article.id),
  content_tags: article.tags,
});
```

可只傳其中幾個欄位，其餘仍走自動採集。傳入不合法的值會被忽略，本方法不會 throw，也可在 `init()` 之前呼叫。

若站方無法改程式碼，替代做法是讓框架在**呼叫 `pushState` 之前**就更新 `<head>` 的 `canonical` 與 meta（多數 head 管理套件預設做不到），否則換頁事件就是沒有內容維度。

### 4.4 setUserAttributes / setUserAttribute（使用者屬性同步）

設定使用者屬性（非 PII 的業務屬性），送往 `POST /api/v1/profile/attributes`。fire-and-forget，不 throw。

**必須在 `onReady()` callback 之後呼叫**，SDK 未完成初始化時呼叫為 no-op（dev 模式下會印 warning）。

```js
CORA.onReady(function () {
  // 批次設定多個屬性
  CORA.setUserAttributes({
    city: 'Taipei',
    interests: ['news', 'travel'],
    age_group: '25-34',
  });

  // 設定單一屬性（等同於 setUserAttributes({ [key]: value })）
  CORA.setUserAttribute('last_login_platform', 'web');

  // 對陣列型屬性做附加（array_add，不覆寫既有值；單值會自動正規化為陣列）
  CORA.appendUserAttribute('s8_line_oa', 'HmHSeUCFQn');
});
```

> `setUserAttributes` 送出的 body schema 為 `{ source: "sdk_web", attributes: { ... } }`。後端透過 HttpOnly cookie 取得 `cora_id`，SDK 不在 payload 帶 cora_id。需要 `Authorization: Bearer <writeKey>` header，因此 `writeKey` 必須在 init 時填入。
>
> `appendUserAttribute(key, values)` 送出的 body schema 為 `{ source: "sdk_web", append: { [key]: [...] } }`，對應後端 `array_add` 語意（SPEC-009 §9.2）。`key` 必須已先在後台資料字典建立為「陣列」型屬性，否則整筆呼叫雖然仍會送出 request，但該 key 會被後端拒絕（`reject_reasons.<key> = "UNKNOWN"`，字典沒有該 key；或 `"TYPE_MISMATCH"`，key 存在但不是陣列型）。拒絕時 dev 模式會在 console 印出 `rejected` 與 `reject_reasons`，production 模式靜默。

### 4.5 flush()（手動觸發批次送出）

SDK 會在以下時機自動觸發 flush：

- **每 3 秒定時觸發一次**（若目前 online 且佇列非空）。這是唯一會送出「自動 `page_view`」事件的時機——自動 `page_view` 是透過內部 tracker 直接寫入佇列，並不會走下面的「呼叫 `track()` 後」立即觸發路徑。
- **`online` 事件**：網路從離線恢復連線時。
- **`pagehide` 事件**：分頁即將被關閉或背景化時。
- **呼叫公開 `track()` 之後**：若目前 online 且佇列非空，立即觸發一次 flush（不需要等下一個 3 秒定時點）。**僅適用於開發者手動呼叫 `CORA.track()`**，不適用於 SDK 內部自動送出的事件（如自動 `page_view`）。
- **手動呼叫 `CORA.flush()`**：

```js
CORA.flush();
```

**flush 的 retry 機制**：

- 5xx / 網路錯誤：指數退避重試（1s → 2s → 4s），最多 3 次
- 429 Rate Limit：依 `Retry-After` header 等待
- 4xx（非 429）：直接丟棄，不重試

**關閉分頁時的行為**：`pagehide` 觸發的 flush 走的是與其他時機相同的 fetch + retry 路徑，並非瀏覽器專用的 `navigator.sendBeacon()`——因為 `sendBeacon()` 送不了自訂 header，而目前送出仍需要帶 `Authorization: Bearer <writeKey>` 與 `X-Cora-Site: <brand>`。為了讓分頁關閉當下的請求盡量能送達，這次 fetch 會在 body 大小允許時（約 52KB 以下，瀏覽器對 `keepalive` 請求的硬限制是 64KB）帶上 `keepalive: true`，讓請求在分頁卸載後仍可能完成；超過門檻的批次則不帶 `keepalive`（避免瀏覽器直接拒絕整個請求）。因為有每 3 秒的定時 flush，實務上大多數情況下 `pagehide` 觸發時佇列裡只剩下最近幾秒內的少量事件，通常遠低於這個門檻。

### 4.6 行銷活動：宿主排除開關與預覽連結

行銷活動（卡片、彈窗、浮動燈箱、輪播燈箱等）由 SDK 自動依後台設定顯示，站方一般不需寫程式。以下兩項是站方可能用到的介面。

**宿主排除開關 `window.coraSuppress`**：頁面上有與 CORA 互斥的內容（例如同位置已有廣告）時，讓 CORA 不顯示對應組件。寫法同 dataLayer，與 SDK 載入先後無關：

```js
window.coraSuppress = window.coraSuppress || [];
window.coraSuppress.push('*');                            // 全部 CORA 行銷組件都不顯示
window.coraSuppress.push('side_lightbox');                // 只排除帶這個 key 的組件（浮動燈箱 / 輪播燈箱）
window.coraSuppress.push('inline_card', 'popup');         // 一次多個
```

- 只影響**尚未顯示**的組件；已顯示的不會收回（避免畫面閃動與版面位移）
- 可用的 key 只有以下三個加上 `'*'`，固定由樣板決定、後台無法修改：

  | key | 排除的組件 |
  |---|---|
  | `inline_card` | 內嵌卡片（含 Email 收集） |
  | `popup` | 彈窗 |
  | `side_lightbox` | 浮動燈箱 / 輪播燈箱 |
  | `'*'` | 全部組件（問卷目前只能用這個排除） |
- 若 `window.coraSuppress` 已被設成非陣列值，SDK 不會覆寫它，並忽略這個開關

**預覽連結**：行銷在後台產生的預覽連結，是在一般頁面網址後加上 `cora_preview=<token>`。開啟後，SDK 會把參數從網址移除，並在同一瀏覽器、同一網站維持預覽 24 小時，頁面頂端出現「CORA 預覽中」提示條與「退出預覽模式」按鈕。預覽期間只會顯示被預覽的活動，且不計入任何成效數字。站方不需要做任何設定。

**實景選位模式**：行銷在後台設定內嵌活動位置時，可按「實景選位」在新視窗開啟品牌頁面，網址會帶上 `cora_picker=<token>`。SDK 偵測到這個參數時：

- 把參數從網址移除（其餘參數與 `#` 錨點保留），並在頁面頂端顯示「CORA 選位模式」工具列，行銷直接在真實頁面上點選要插入活動的位置
- 該頁**不顯示任何活動、不送任何追蹤事件、不做身分識別**（`init()` 回傳空的 `cora_id`，`onReady` 不觸發）；選位期間頁面上的點擊會被攔截，連結不會跳走
- 另行載入與 `cora.min.js` 同目錄的 `cora-picker.min.js`（經由 `cora-campaigns.min.js` 載入）；以 tag manager 載入並設定了 `campaignRendererUrl` 的站台，請把 `cora-picker.min.js` 放在同一目錄
- 連結 30 分鐘內有效，過期時頁面頂端會提示「選位連結已失效，請回到 CORA 重新開啟」

站方不需要做任何設定。

### 4.7 網站旗標實驗：getVariant()

在 CORA 實驗中心建立「網站旗標」實驗並開始後，網站程式可以取得訪客分到的組別，自行決定顯示哪個版本：

```js
CORA.onReady(function () {
  var variant = CORA.getVariant('exp_1a2b3c4d5e6f'); // 實驗中心顯示的實驗 key
  if (variant === 'b') {
    showNewHeadline();
  } else {
    showOriginalHeadline(); // 對照組、null 都走原版
  }
});
```

- 同步回傳組別 key（字串）。分組在瀏覽器本機計算，同一位訪客永遠分到同一組，不需要等網路請求。
- `onReady` 之前（還沒有 `cora_id`）與未進入實驗流量的訪客回傳**對照組** key。
- 品牌設定中沒有這個實驗（尚未開始、已暫停或已結束，或第一次造訪時設定還沒載入）回傳 `null`，請一律當作原版處理。
- 分到組別時 SDK 自動送出 `$experiment_exposure` 事件，同一實驗每天最多一次；伺服器會重新計算組別，與宣稱不符的曝光不會計入報表。
- 實驗設定（含組別比例）公開在品牌設定中，請勿在組別內容放機密資訊。
- 組別的 payload 保留給後續版本，這一版 SDK 不提供讀取方式。

**首頁或第一次造訪就需要立即分組：請用 `getVariantAsync`。** 同步的 `getVariant` 只讀已載入的設定，第一次造訪的第一頁通常還拿不到，會回 `null`；`getVariantAsync` 會等這一頁的品牌設定與 `cora_id` 都就緒再回傳，所以第一頁也能分組：

```js
CORA.getVariantAsync('exp_1a2b3c4d5e6f', { timeoutMs: 1500 }).then(function (variant) {
  if (variant === 'b') showNewHeadline();
  else showOriginalHeadline();
});
```

- 可在 `init()` 之前呼叫；回傳值與 `getVariant` 相同，曝光一樣每天每個實驗只送一次。
- 逾時（預設 1500 ms，可用 `timeoutMs` 調整）或品牌設定載入失敗時回對照組，此時不送曝光；這台瀏覽器從未取得過該實驗設定時回 `null`。
- 不會 reject，也不會丟出例外。

---

## 5. Cross-domain 跨主網域連結

當使用者從一個品牌站點擊連結到**不同 registrable domain** 的另一個品牌站，SDK 自動在連結上附加 `_cora_link` query parameter，讓目標域可以延續同一個 `cora_id`。

> **身分怎麼保存**：後端以 HttpOnly cookie `cora_id` 保存身分，但非 `tvbs.com.tw` 網域的網站直接呼叫 CORA API 時瀏覽器會拒收這個 cookie。SDK 因此另存一份第一方 cookie `_cora_cid` 在網站自己的網域（`cookie_domains` 涵蓋目前主機時以該網域為 `Domain`，否則 host-only），下次載入時以 `X-Cora-Client-Id` 帶回，網站不需要設定 CNAME 或同網域 API。

> **跨子域 vs 跨主網域**：同 registrable domain 下的子域（例如 `news.tvbs.com.tw` ↔ `supertaste.tvbs.com.tw`），cookie 透過 `Domain=.tvbs.com.tw` 自動共享，**不需要 `_cora_link` 也能延續身份**。`_cora_link` 真正的價值是**跨 registrable domain**（例如 `tvbs.com.tw` ↔ `tvbs.com`，cookie domain 跨不過去）。

### 5.1 預設行為

SDK 不內建允許清單。未傳 `crossDomainAllowlist` 時，清單來自 `GET /identity` 回傳的 `cookie_domains`（env 設定 ∪ 與本站品牌同集團的品牌網域）；這個請求失敗、回應沒帶清單或清單為空時，任何連結都不裝飾，避免把 `cora_id` 帶到其他集團的網站。取得清單後，從清單內任一 registrable domain 點擊到清單內**其他 registrable domain** 時，SDK 會自動在連結上裝飾 `_cora_link`。以下範例假設伺服器清單含 `tvbs.com.tw` 與 `tvbs.com`：

```html
<!-- 原始連結（從 news.tvbs.com.tw 點出） -->
<a href="https://www.tvbs.com/article/123">前往 tvbs.com</a>

<!-- SDK 點擊時自動改為（使用者看不到） -->
<a href="https://www.tvbs.com/article/123?_cora_link=eyJjaWQiOiI...">前往 tvbs.com</a>

<!-- 同 registrable domain 的連結不裝飾（cookie 已共享） -->
<a href="https://supertaste.tvbs.com.tw/article/123">前往食尚玩家</a>
```

`_cora_link` 內容是 base64url 編碼的 JSON，包含：`cid`（cora_id）、`ts`（時間戳）、`d`（來源域）。TTL 為 120 秒，超過則目標端忽略。

> **注意**：上述允許清單為 SDK 端的「裝飾範圍」（決定哪些連結會被附加 `_cora_link`）；目標域 backend 另有獨立的 cookie-domain allowlist 驗證 `_cora_link.d` 欄位（SPEC-003 §4.4 驗證 3）。**最終是否被接受，以 backend cookie-domain allowlist 為準**。

### 5.2 自訂允許清單

```js
CORA.init({
  brand: 'news',
  apiEndpoint: 'https://cora.tvbs.com.tw',
  writeKey: 'wk_live_abc123',
  crossDomainAllowlist: [
    'tvbs.com.tw',
    'tvbs.com',
    'partner-site.com',   // 加入合作夥伴域名
  ],
});
```

### 5.3 目標域的接收流程（SDK + Backend 兩段式）

目標域不需要做任何特殊處理。SDK 與 backend 自動完成 reconcile：

1. **SDK 端**：`init()` 從 URL 讀取 `_cora_link`，驗證 TTL（120 秒）+ UUIDv4 + cookie 衝突檢查，採用傳入的 `cora_id` 寫入 SDK 記憶體
2. **SDK → Backend**：下一個 `GET /api/v1/identity` 額外帶 `X-Cora-Link` header（值 = 原始 base64url payload）
3. **Backend reconcile**（SPEC-003 §4.4）：解碼 + 四項驗證（TTL ≤ 120s / UUIDv4 / `d` 在 cookie domain allowlist / `cid` 在 visitors DB 存在）→ 採用 cid + Set-Cookie + 回 `source: "linked"`、`is_new: false`
4. **任一驗證失敗**：backend 靜默退回標準 cookie / ref / new 流程（不回 4xx），response source 為 `generated` / `recovered` 等

```js
// 目標域（supertaste.tvbs.com.tw）的 SDK 初始化
// 不需要做任何額外處理，SDK + backend 自動完成 X-Cora-Link reconcile
CORA.init({
  brand: 'supertaste',
  apiEndpoint: 'https://cora.tvbs.com.tw',
  writeKey: 'wk_live_xyz789',
}).then(function (result) {
  // 若 _cora_link 有效且 backend reconcile 成功，
  // result.cora_id 會與來源域相同，is_new = false
  console.log(result.cora_id, result.is_new, result.source);
});
```

> **注意 1**：若目標域瀏覽器已有 `cora_id` cookie 或 `_cora_cid` cookie（不論是否與連結相同），SDK 不會帶 `X-Cora-Link`（Step 1 會跳過採用），以保護使用者身份的連續性。
>
> **注意 2**：`X-Cora-Link` header 由 SDK 自動處理 — 整合方不需要手動設定或讀取。觀察 reconcile 是否成功可從 `result.source === 'linked'` 判斷，或在 DevTools Network 看 `/identity` request header。

---

## 6. Consent / CIAM 自動登入串接

`ciamWatcher` 是 SDK 內建的 CIAM 登入狀態偵測機制，在 `init()` 完成後自動執行一次（不輪詢）。

### 6.1 運作方式

SDK 在 `init()` 成功取得 `cora_id` 後，會讀取瀏覽器 Cookie 中的 `cora_uid` 欄位。若 `cora_uid` 不為空，代表使用者已透過 CIAM 系統登入，SDK 自動呼叫 `collect({ memberId: <cora_uid> })` 建立識別關聯。

這個行為是全自動的，**品牌站不需要寫任何程式碼**即可讓已登入使用者的 `cora_id` 與 `member_id` 自動連結。

前提條件：
- CIAM 系統必須在登入後於瀏覽器寫入名為 `cora_uid` 的 Cookie
- Cookie 的值為 `member_id`（字串）
- Cookie 必須在 `init()` 呼叫前即存在（`ciamWatcher` 只在 init 時執行一次）

### 6.2 手動觸發（當 CIAM 登入發生在 init 之後）

如果登入在 SDK init 完成後才發生（例如使用者在頁面上點擊登入按鈕），需手動呼叫 `collect()`：

```js
// CIAM 登入完成後的 callback
function onUserLoggedIn(memberData) {
  CORA.collect({
    memberId: memberData.memberId,
    email: memberData.email,        // 選填
  }).then(function (result) {
    console.log('識別合併完成, cora_id:', result.cora_id);
    console.log('profile_switched:', result.profile_switched);
  });
}
```

### 6.3 登出

使用者登出時，呼叫 `anonymize()` 清除識別關聯：

```js
function onUserLoggedOut() {
  CORA.anonymize().then(function (result) {
    console.log('已匿名化, 新 cora_id:', result.cora_id);
  });
}
```

---

## 7. 常見問題與除錯

### 7.1 Dev 模式 Console Warning

SDK 在非 production 環境（`NODE_ENV !== 'production'`）下會透過 `console.warn` 輸出除錯訊息。生產環境無任何 warn 輸出。

| Warning 訊息 | 原因 | 處理方式 |
|-------------|------|---------|
| `[CORA] track() eventType cannot be empty string` | `CORA.track('')` 呼叫 | 確保 eventType 不為空字串 |
| `[CORA] track() properties must be plain object, got Array` | properties 傳了 Array / Date / 非 object 型別 | 改傳 plain object `{}` |
| `[CORA] event dropped after 3 retries: <eventType> (event_id=...)` | 事件經 3 次 retry 後仍失敗（通常是後端持續 5xx）| 確認後端健康狀態 |
| `[CORA] offline queue full (<limit>), evicting oldest event` | 離線佇列滿了，最舊的 event 被丟棄 | 確認網路連線，或縮短事件送出頻率 |
| `[CORA] N events dropped on anonymize (grace window expired)` | `anonymize()` grace 窗口（3s）結束仍有未送出事件 | 正常行為；若需保留所有事件請手動呼叫 `flush()` 後再 `anonymize()` |
| `[CORA] event rejected by server (non-retryable): event_id=...` | 後端回 4xx（非 429），事件格式或驗證問題 | 確認 writeKey 正確、事件 payload 格式符合後端規範 |
| `[CORA] setUserAttributes called before SDK ready` | `setUserAttributes()` 在 `init()` 完成前呼叫 | 改在 `onReady()` callback 內呼叫 |

### 7.2 HTTP 狀態碼與 SDK 行為

| HTTP 狀態 | 場景 | SDK 行為 |
|-----------|------|---------|
| 200 | `/identity` 成功 | 取得 cora_id，init 完成 |
| 204 | `/identity` 快速路徑（SDK 已知 ID） | 沿用現有 cora_id，init 完成 |
| 401 | `writeKey` 無效或缺少 | track / setUserAttributes 請求被拒，dev 模式印 warning |
| 410 `IDENTITY_BRAND_DISABLED` | 品牌被停用 | SDK 停止所有 tracking，清除佇列，persist 狀態到 localStorage，後續頁面重載也不再呼叫 API |
| 429 | Rate limit | 依 `Retry-After` header 等待後重試 |
| 5xx | 後端錯誤 | 指數退避重試最多 3 次 |

### 7.3 請求 Header 說明

| Header | 欄位 | 說明 |
|--------|------|------|
| `X-Cora-Site` | `<brand>` | SDK 自動帶入，對應 init 的 `brand` 參數。後端用於路由到正確品牌設定。 |
| `Authorization` | `Bearer <writeKey>` | tracking 和 profile attributes 端點需要。init 時的 `writeKey` 參數。 |
| `X-Cora-Ref` | localStorage 管理的 cora_ref | SDK 內部管理，跨頁追蹤用，不需要手動設定。 |

### 7.4 品牌停用（410）的持久化

若後端返回 `410 IDENTITY_BRAND_DISABLED`，SDK 會在 `localStorage` 寫入 `_cora_brand_disabled = '1'`，後續頁面重載也不再向後端發請求。若需恢復測試，可：

```js
// 手動清除（測試用）
localStorage.removeItem('_cora_brand_disabled');
CORA.reset();
// 之後可再呼叫 CORA.init()
```

### 7.5 App WebView 整合

SDK 不再讀取 App 注入的全域變數，`init()` 也不會為 App 等待。App 將改由 WebView 開啟的網址帶身分參數，payload 與驗證規則待 SPEC-003 決定（SPEC-002 §2.3）；在此之前，App WebView 內的網頁視為一般網頁訪客，取得自己的 `cora_id`。品牌站不需要手動處理此流程。

---

## 8. 版本與相容性

### 版本對照

| SDK 版本 | 功能 | 對應 SPEC |
|----------|------|----------|
| v0.1.0 | identity 解析、collect、anonymize、ciamWatcher、coraRef | SPEC-002、SPEC-003 |
| v0.2.0 | Phase 2a tracking：session、track、flush、page_view 自動捕捉、cross-domain `_cora_link`、setUserAttributes、onReady strict (a) semantics | SPEC-005、SPEC-009 |

### Phase 2b（尚未實作）

以下 `defaultTracking` 子項目目前**不支援**，傳入不會報錯但無效：
- `clicks`
- `scrolls`
- `formInteractions`
- `sessions`

這些功能規劃在 Phase 2b 實作，請參考 SPEC-009 §2.1.3 的說明。

### SemVer 政策

SDK 遵循 [Semantic Versioning](https://semver.org/spec/v2.0.0.html)：
- **Minor 升版**：新增功能，向後相容
- **Major 升版**：破壞性 API 變更（目前 v0.x 期間 minor 升版可能含 breaking change）
- **Patch 升版**：bug fix，行為不變

### 瀏覽器相容性

SDK 目標為 ES2017（async/await 原生支援），使用 `fetch` API。支援所有現代瀏覽器（Chrome 66+、Firefox 60+、Safari 11.1+、Edge 79+）。IE 不支援。
