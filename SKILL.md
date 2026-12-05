---
name: fmcg-price-watch
description: >-
  Use when the user wants to check, compare, track, or report price changes for
  FMCG (快消品) such as groceries, beverages, personal care, household staples,
  or snacks — especially on 天猫/淘宝, 京东, 拼多多, supermarket sites, or from
  a pasted product link or SKU.
---

# FMCG 价格观测（快消品比价与跟踪）

观测快消品价格变化与跨店对比。默认货币 CNY，时区 Asia/Shanghai。不做购买、加购、登录绕过或反爬对抗。

## When to use

- 「这个洗衣液京东和天猫谁便宜」
- 「盯一下这款可乐 12 罐装，降到 xx 告诉我」
- 「对比同规格牙膏/牛奶/纸巾最近价格」
- 用户粘贴商品链接 / SKU / 条码，要求比价或看变化

## Tool order

Use in this order; do not invent prices:

1. **ProductSearch** first for discovery and structured offers (`country: "CN"` when the user is in China; pass `sites` only when they name stores).
2. **shopping** / **shopping-deals** / **grocery-shopping** skills when the ask is buy, compare, or deal-shaped.
3. **WebSearch + WebFetch** on the product’s own public page to confirm shelf/list price, pack size, and promo badge.
4. Browser only when pages need render and public fetch fails — stop at login, CAPTCHA, or agent blocks; record `skipped: blocked`.
5. Optional external trackers the user already runs (for example self-hosted changedetection.io, or a cloned skill repo) — read their reports; do not deploy scrapers that bypass site access controls.

Never use credential stuffing, session theft, or exploit-style scraping. Prefer official or public pages and catalog APIs the environment already exposes.

## FMCG matching rules (critical)

Compare only like-for-like:

- Same brand + product line + flavor/scent
- Same net content / pack count (e.g. 500ml × 12 vs 500ml × 6 are different SKUs)
- Note unit price (元/100ml, 元/kg, 元/片) when pack sizes differ
- Separate **挂牌价 / 券后价 / 会员价 / 满减门槛** — never mix them in one “lowest” cell without labels
- Flag 预售、定金、地区价、缺货、第三方店铺 vs 自营
- For supermarket FMCG, prefer barcode/EAN/UPC when visible; otherwise normalize name + size

## Workflow A — One-shot compare

1. Parse: product query, optional target price, preferred stores, pack/size constraints.
2. ProductSearch with CN locale; if the user named 京东/天猫/拼多多/某超市, set `sites` to those domains.
3. Shortlist 2–5 matching offers; drop accessories and wrong sizes.
4. Confirm each winner on its product page (WebFetch or browser). Record check time in Asia/Shanghai.
5. Reply with a compact table:

| 商品规格 | 平台/店铺 | 标价 | 到手价条件 | 单位价 | 库存 | 链接 | 观测时间 |
| --- | --- | --- | --- | --- | --- | --- | --- |

6. One-line verdict: cheapest landed comparable offer + caveats. Offer to add to watchlist.

## Workflow B — Add / check watchlist

Persist under the bot workspace (not git unless the user asks), e.g. `price-watch/watchlist.json` and `price-watch/history.ndjson`.

Watchlist item fields:

- `id`, `query`, `normalized_name`, `pack_size`, `barcode` (optional)
- `target_price` (optional), `currency` (default CNY)
- `sources[]`: `{ site, url, seller_type }`
- `active`, `created_at`, `last_checked_at`

On each check:

1. Load active items and sources.
2. Refresh discovery if sources are empty or repeatedly fail.
3. For each source, observe price/availability; append one NDJSON line with `ts`, `item_id`, `site`, `url`, `price`, `currency`, `unit_price`, `promo`, `availability`, `note`. Use an ISO-8601 timestamp with `+08:00`.
4. Diff vs previous observation: absolute and % change; whether `target_price` is met.
5. Report Markdown: lowest current, movers, blocked sources. Do not send external alerts unless the user set a routine or channel.

## Workflow C — Category / FMCG change scan

When the user watches a category (e.g. 「碳酸饮料 330ml 多联装」「抽纸 3 层」):

1. Keep a small SKU set (5–20) the user confirms.
2. Check on a schedule only via an approved **routine** (never invent high-frequency crawling on third-party sites).
3. Summarize: 涨价/降价/促销力度变化, not raw dumps.
4. Call out calendar effects (618、双11、年货节) as context, not as invented history.

## Source notes for China FMCG

- 京东 / 天猫 / 淘宝 / 拼多多 pages often block automated fetch; treat blocks as data gaps.
- Prefer user-supplied product URLs for stable SKUs.
- Third-party “买手/比价 API” skills need the user’s own keys and may have ToS issues — only use if the user explicitly installs and configures them.
- Global agent skills (Spicrawl and similar) are better for JSON-LD Shopify/US retail than for 国内快消主站.

## Output language

Reply in the user’s language (default 简体中文). Keep brand names, SKUs, and URLs verbatim. Every price must cite when and where it was read this turn.

## Guardrails

- No purchase, checkout, or cart unless the user clearly asks and the purchases skill applies.
- No bypass of login, CAPTCHA, paywall, or bot checks.
- No fabricated prices or history.
- High-level ToS: scraping retailer sites may violate their terms; prefer public pages the tools can read and user-owned watch infrastructure.
- Rate limit: batch politely; prefer daily or few-times-daily checks over aggressive polling.
