# 參考站拆解：airuru.com.tw／platform.inshow.shop（2026-12-01）

拆解範圍：使用者指定「架站架構與主機平台」，所以只拆技術棧、主機、CDN、DNS、前後端分工；版型與配色不在這次範圍。
取證方式：Claude in Chrome 開頁面看畫面與 DOM；`curl` 讀回應標頭與原始碼；`nslookup` 查 DNS；`ipinfo.io` 查 IP 所屬機房。
凡是沒有直接證據的項目都標「推測」。

## 1. airuru.com.tw（含 /quickedit/）

### 1.1 證據與結論

| 項目 | 結論 | 證據 |
|---|---|---|
| 主機平台 | **Firebase Hosting**（Google） | `https://airuru.com.tw/__/firebase/init.json` 回傳專案設定（projectId `airuru`、authDomain `airuru.firebaseapp.com`、storageBucket `airuru.firebasestorage.app`）；回應標頭 `Vary: x-fh-requested-host` |
| 邊緣網路／CDN | Fastly 節點（新加坡） | A 記錄 199.36.158.100，ipinfo 顯示 AS54113 Fastly；標頭 `X-Served-By: cache-sin-…-SIN` |
| DNS | GoDaddy | NS：ns29／ns30.domaincontrol.com |
| /quickedit/ | **手寫靜態 HTML 落地頁**（44 KB 單檔、無框架） | 原始碼沒有任何框架痕跡；影片 `v/*.mp4`、圖片 `img/*.jpg` 都放在同一個主機上；字型用 Google Fonts |
| 網站其他部分（首頁、/quickedit/plans、/checkout、/admin…） | **Vite＋React＋react-router 單頁應用** | 首頁只載入 `/assets/index-DQPvvXPm.js`（1.25 MB）與一個 CSS；任何不存在的路徑都回同一份 7.8 KB 的殼（Hosting 的單頁改寫規則） |
| 後端 | **沒有自己的伺服器，用 Firebase 服務**：Auth（密碼、Email 連結、第三方登入、自訂權杖、手機號碼）、Firestore（即時監聽）、Storage，另有 Messaging、Remote Config、Performance | JS 包內含 `@firebase/auth`、`@firebase/firestore`、`@firebase/storage` 等套件與 `identitytoolkit`、`firestore.googleapis.com`、`onSnapshot`、`signInWithCustomToken` |
| 金流 | 藍新（主）、綠界 | JS 包內 `newebpay` 出現 47 次、`ecpay` 11 次 |
| LINE | LINE 登入與群發 | 相對路徑 `/line-auth`、`/lineBroadcast`；`signInWithCustomToken` |
| 伺服器端程式 | Cloud Functions 或 Cloud Run，由 Hosting 改寫規則轉過去（**推測**） | JS 包裡只有相對路徑 `/checkout`、`/line-auth`、`/lineBroadcast`、`/v1/token`，沒有寫死任何後端網域 |
| 追蹤 | GA4（G-T0JMEW0KPT）、Meta Pixel | 原始碼 |
| 快取策略 | HTML 一律不快取（`no-cache, no-store`），靜態資源檔名帶雜湊 | 標頭 |

### 1.2 單頁應用的路由（從 JS 包讀出）

`/`、`/cart`、`/checkout`、`/course/:courseId`、`/claim/:token`、`/line-auth`、`/go`、`/lp1`〜`/lp4`（各有 `-weekend` 版）、`/bc`、`/data-deletion`，以及後台 `/admin/*`：accounts、analytics、api-settings、audit-log、checkin、course-notify、courses、dashboard、line-notify、messages、orders、pages、pending-allowance、profit、refunds、revenue、scan、signin-export、sources。

### 1.3 這種架構的特性

- 不用管主機：靜態檔在邊緣節點，資料庫、登入、檔案都是 Google 代管。
- 落地頁是純靜態檔，廣告流量再大也不會拖到後台。
- 代價是整套綁在 Firebase：資料在 Firestore（文件型資料庫），商業邏輯分散在前端與雲端函式，日後要搬離很費工。

## 2. platform.inshow.shop（Airuru inShow）

### 2.1 證據與結論

| 項目 | 結論 | 證據 |
|---|---|---|
| 主機 | **單台 AWS EC2，東京（ap-northeast-1）** | A 記錄 54.168.197.203；ipinfo：`ec2-54-168-197-203.ap-northeast-1.compute.amazonaws.com`，AS16509 Amazon，Tokyo |
| DNS | Cloudflare（只做 DNS，沒有經過 Cloudflare 代理） | NS：dora／thomas.ns.cloudflare.com；`platform.inshow.shop` 與 `inshow.shop` 直接解析到 AWS 的 IP。`www.inshow.shop` 則解析到 Cloudflare 的 IP（有代理） |
| 前台 | **Next.js App Router，自己架（不是 Vercel）** | 標頭 `X-Powered-By: Next.js`、`X-Nextjs-Cache: HIT`、`X-Nextjs-Prerender: 1`、`Vary: rsc, next-router-state-tree…`；HTML 內 `self.__next_f`、`/_next/static/chunks/app/layout-*.js`；沒有任何 `x-vercel-*` 標頭 |
| 後端 API | **NestJS，同網域的 `/api/*`** | 404 回 `{"message":"Cannot GET /api","error":"Not Found","statusCode":404}`、401 回 `{"message":"Authentication required","error":"Unauthorized","statusCode":401}`（NestJS 內建例外格式）；一整組 helmet 安全標頭只出現在 `/api/*` |
| 登入方式 | Cookie 工作階段 | `/api` 回應帶 `Access-Control-Allow-Credentials: true`；前端程式用 `NEXT_PUBLIC_API_BASE_URL`，未設時走同網域 |
| 自架平台 | **同一台機器上用萬用網域 `*.fikahost.app` 掛多個服務**（自架的小型部署平台） | `airuru-inshow.fikahost.app` 解析到同一個 IP、回同一個網站；`/api` 的 CORS 允許來源正是 `https://airuru-inshow.fikahost.app`；前端預設的落地頁網址是 `https://inshow-page.fikahost.app`；`fikahost.app` 的 DNS 也在同一組 Cloudflare 名稱伺服器 |
| 反向代理 | Caddy（**推測**） | 所有回應都有 `Alt-Svc: h3=":443"; ma=2592000`，沒有 `Server` 標頭；`/api` 回應這個標頭出現兩次，表示經過兩層代理（**推測**：平台入口一層、服務自己一層） |
| 是哪一套部署平台 | 無法判定 | 沒有找到 Coolify、Dokploy、CapRover 之類的指紋 |
| 資料庫 | 讀不到（**推測**：關聯式資料庫，因為有點數帳本、訂閱、分潤這類需要交易的功能） | — |
| 落地頁 | 另一個獨立服務（`inshow-page.fikahost.app`） | 前端程式的預設值 |

### 2.2 API 模組（從前端 JS 讀出的路徑）

- 帳號：`/api/auth/login|logout|register|me|forgot-password|complete-password-change`、`/api/auth/me/byok`、`/api/auth/me/kie`、`/api/api-keys`
- 點數：`/api/credits/me`、`/api/credits/ledger`、`/api/redeem`、`/api/redeem/history`、`/api/membership/benefits`
- 付款：`/api/payments/availability|checkout|charges|subscription|portal`
- 分潤：`/api/affiliate/summary|performance|payouts`、`/api/public/affiliate/click`
- 生成工具：`/api/tools/models|routing|quote|jobs|assist`、`/api/video-jobs`、`/api/video-jobs/quote`、`/api/script-bots/run|pricing`、`/api/script-runs`、`/api/generations`
- 素材庫：`/api/assets`、`/api/library/characters|prompts`、`/api/templates`、`/api/drive/connect|disconnect|status`
- 後台：`/api/admin/users|templates|redeem-codes|membership-tiers|generations|costs|costs/providers|billing/orders|billing/charges|billing/subscriptions|payment-settings|affiliate/payouts|business-policy|email-config|google-oauth-config|notifications|model-config(/kie|/tfd|/routing)`

前台頁面：`/dashboard`、`/studio`（`/studio/tools/*`、`/studio/templates`、`/studio/vibe`）、`/video`、`/scripts`、`/works`、`/characters`、`/prompts`、`/voices`、`/storage`、`/credits`、`/credits/ledger`、`/redeem`、`/affiliate`、`/api-keys`、`/byok`、`/account`、`/system/*`。

### 2.3 這種架構的特性

- 一台機器跑全部：前台、API、落地頁，各自一個服務，用子網域分開。
- 前台與 API 同網域，Cookie 登入不必處理跨網域。
- 資料與程式都在自己手上，功能不受平台限制（長時間任務、排程、檔案都能做）。
- 代價是要自己顧主機：備份、更新、機器壞掉時的復原都要自己安排；單台機器壞了全部服務一起停。

## 3. 四維分類（web-architecture-classifier）

| 維度 | airuru.com.tw | platform.inshow.shop | SiteKit（現況） |
|---|---|---|---|
| 系統分類 | 自建系統（React 單頁應用＋Firebase 代管後端） | 自建系統（Next.js＋NestJS） | 自建系統（Next 15＋NestJS 相容核心＋Prisma） |
| 表現形式 | 一頁式落地頁（/quickedit/）＋網頁應用（商城、課程、後台） | 網頁應用（登入後的工作台） | 完整多頁網站＋一頁式銷售頁＋後台工作站 |
| 互動形式 | 落地頁：互動式頁面（影片、對比）；應用：動態表單與即時資料 | 互動式應用（生成任務、報價、點數） | 互動式頁面＋後台應用 |
| 前後端架構 | 前端直接連代管資料庫（Firestore），少量雲端函式 | 有資料庫的動態系統，前台與 API 分成兩個服務、同網域 | 有資料庫的動態系統；單體殼（一個程序）或 Workers 殼（兩個 Worker） |

結論：**SiteKit 的技術組成與 inShow 幾乎相同**（Next.js 前台＋NestJS API＋同網域 `/api`＋Cookie 工作階段），所以 inShow 的主機做法可以直接套用。airuru.com.tw 的做法（落地頁靜態化放邊緣）可以當成廣告流量大時的加掛選項。
