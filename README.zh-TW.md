[English](README.md) | 繁體中文

# PartsRadarTW

台灣電腦零組件價格追蹤平台，是 C6Yelan 獨立完成設計、實作與部署的全端專案。它是非官方的價格查詢工具，整理原價屋（CoolPC）公開列出的商品資料，將價格歷史存入 PostgreSQL，並透過 Next.js 網站、小型公開 API 與 Discord bot 提供查詢。

專案網站： https://partsradar.net/


## 概覽

- 依關鍵字、分類、品牌、價格與商品狀態搜尋及篩選商品。
- 顯示目前價格、近 30 天漲跌，以及 7／30／90 天或全部已記錄的價格歷史。
- 每項商品連回原價屋原始頁面。
- 不需帳號即可在瀏覽器建立配單、調整數量、列印或匯出 Excel。
- Discord bot：價格報告、個人每日報告、目標價提醒，以及由伺服器管理者設定的公開價格變動報告。

配單只保存在目前瀏覽器。網站沒有會員帳號，也不提供下單、自動購買、相容性檢查或跨店比價。

## 專案重點

本專案把第三方公開列表轉成可查詢的資料集：定時收集、寫入前驗證、PostgreSQL 中只追加的價格歷史、有上限的公開 API、Discord 通知，以及單一主機部署。

## 系統架構

PartsRadarTW 是 pnpm TypeScript monorepo。網站、crawler／Discord／維運程序與資料庫套件共用資料庫 contract，但各自維持獨立 runtime。沒有 queue 或 event bus，程序透過 PostgreSQL 與具名 volume 協調（見 [docs/architecture.md](docs/architecture.md)）。

```mermaid
flowchart LR
  CoolPC[原價屋公開頁面] --> Crawler[Crawler daemon]
  Crawler --> Snapshots[(Raw snapshot volume)]
  Crawler --> Database[(PostgreSQL)]
  CoolPC --> ImageJobs[圖片快取作業]
  Database --> ImageJobs
  ImageJobs --> Images[(商品圖片 volume)]
  Database --> Web[Next.js 網站與 API]
  Images --> Web
  Web --> Browser[瀏覽器]
  Database --> Bot[Discord bot]
  Bot --> DiscordAPI[Discord API]
```

| 路徑 | 責任 |
| --- | --- |
| `apps/web` | Next.js／React UI、公開 API、商品圖片提供、瀏覽器端配單。 |
| `apps/crawler` | 原價屋 fetch 與 parser、商品寫入、raw snapshot、維運 CLI、smoke 檢查與 Discord bot。 |
| `packages/db` | PostgreSQL 的 Prisma schema、migration、seed 與 client。 |
| `packages/shared` | 跨 app 必須保持一致的 contract。 |

### 資料蒐集

1. Crawler 抓取固定的原價屋分類 URL，使用來源 URL allowlist、手動處理 redirect（最多 3 次，拒絕迴圈與跨來源）、content-type 檢查，以及可設定的分類間隔（預設 8 秒；daemon 預設每 1800 秒跑一輪）。
2. 內容驗證區分有效商品頁、無效內容與疑似封鎖。fetch、驗證或解析失敗時，不會覆寫最後一份有效的商品與價格資料。
3. 原始 HTML 以 content hash 去重後 gzip 保存，並有清理 daemon；回應 metadata 寫入 PostgreSQL。
4. 每個分類在一個 transaction 內寫入。只有價格改變才新增價格快照，否則僅更新 freshness。

### 價格追蹤與通知

- `price_snapshots` 保存價格歷史；`current_prices` 指向目前快照，不複製價格。
- Discord bot 自行實作 Gateway WebSocket（identify、heartbeat、reconnect）與 REST 呼叫，未使用 discord.js。
- 指令：`/price-report`、`/watch`、`/public-report settings`、`/bot help`，並有使用者冷卻。公開報告的權限（Manage Guild／Administrator）在每次 interaction 重新檢查。
- Discord 資料的保留與刪除流程在 `packages/db/src/discord-privacy/`。見 [docs/discord.md](docs/discord.md)。

### 公開 API 限制

API（[docs/api.md](docs/api.md)）服務官方網站，contract 可能隨網站調整。

- 依範圍（read、list、movement、image）限速，所有 route 經同一個包裝；production 只信任 `CF-Connecting-IP`。
- 有上限的查詢：page size 最大 100、搜尋字串與 facet 數量有限制、價格歷史最多 256 點與 64 KiB，statement timeout 為 2.5 秒。

### 部署與安全

- 單一主機的 Docker Compose；網站與 PostgreSQL 預設只綁 127.0.0.1；公開入口為可選的 Cloudflare Tunnel profile（見 [docs/deployment/](docs/deployment/)）。
- Migration 使用管理角色；長駐服務使用低權限 runtime role，由 `packages/db/prisma/configure-runtime-role.ts` 設定。
- 容器以非 root 使用者執行，並設定 `read_only` 與 `cap_drop`；Cloudflare token 以檔案 secret 傳入。
- CI（[.github/workflows/ci.yml](.github/workflows/ci.yml)）執行品質檢查（`pnpm audit --prod`、Prisma validate、typecheck、Biome、測試、build）、PostgreSQL 整合測試、Playwright smoke 測試，以及以唯讀方式啟動 image 並用 Trivy 掃描 HIGH／CRITICAL 的 image 檢查。

## 技術堆疊

TypeScript、Next.js 16、React 19、PostgreSQL 18、Prisma 7（`@prisma/adapter-pg`）、cheerio、iconv-lite、sharp、Vitest、Playwright、Biome、Docker Compose。

## 資料來源與第三方內容

- 商品資料來自可公開存取的原價屋頁面。本專案與原價屋沒有隸屬關係。
- 商品資訊與圖片的權利屬於各自的權利人。價格僅供參考，購買前請以原價屋頁面為準。
- 數值可能因更新時間、來源頁面調整或解析狀態而過期或有誤，不代表即時庫存或成交價。
- 商品圖片從 allowlist 來源下載、轉為 WebP，並由本專案提供（`/api/product-images/{id}.webp`）。
- Crawler 使用自己的 User-Agent 並在請求之間延遲。

## 開發

本機啟動見 [CONTRIBUTING.md](CONTRIBUTING.md)，設定範本見 [.env.example](.env.example)。常用檢查為 typecheck、Biome lint、Vitest（core／ops／discord／db 設定檔）與 Playwright。維運與復原：[docs/operations/](docs/operations/)。

## 限制

- 只支援原價屋一個來源。
- Rate limiter 的計數保存在單一程序的記憶體；重啟後清空，多個 instance 之間不共享。只信任 `CF-Connecting-IP` 的前提是網站不直接對外。
- Filesystem lock 只協調同一主機上的程序。

## 文件

| 主題 | 文件 |
| --- | --- |
| 開發與本機啟動 | [CONTRIBUTING.md](CONTRIBUTING.md) |
| 安全漏洞回報 | [SECURITY.md](SECURITY.md) |
| 系統組成與資料流 | [docs/architecture.md](docs/architecture.md) |
| 公開 API | [docs/api.md](docs/api.md) |
| Discord bot | [docs/discord.md](docs/discord.md) |
| 部署 | [docs/deployment/](docs/deployment/) |
| 維運 | [docs/operations/](docs/operations/) |

## 授權

[MIT](LICENSE)
