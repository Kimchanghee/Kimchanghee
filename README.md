# Changhee Kim — AI Automation & Product Engineering

Seoul (KST) · building and operating 48 live web products end to end.
I take a workflow from **idea → working product → running unattended**.

| Area | What I build |
|---|---|
| **Shopping Shorts · SSMaker v3** | Product link → script → voice → captions → 1080×1920 MP4, batch, auto-saved to Google Drive |
| **Trading · indicators & bots** | TradingView Pine Script, exchange-API bots (Upbit · Bithumb · Binance), risk controls, ops dashboard |
| **Telegram bots · mini apps · web dashboards** | Python bots, Telegram bots + mini app / web dashboard screens, admin panels, payments, scheduled jobs |

---

## 1 · Shopping Shorts — SSMaker Studio v3

Bulk commerce shorts from product links: Coupang, Naver, Toss Shopping and Amazon links in — finished 9:16 shorts out, with Korean/English AI voice-over, burned-in captions and per-product variation.

![SSMaker Studio v3](images/shorts-studio.jpg)

![SSMaker library — 10 finished clips](images/shorts-library.jpg)

![Auto-delivered to Google Drive](images/shorts-drive.jpg)

![Finished 1080×1920 outputs](images/shorts-output.jpg)

- Measured on a batch of 8: **≈ ₩12–27 (avg ₩16.7, ≈ $0.012) per video**, sourcing 1.5–7.8 s per product, 3 min 15 s – 9 min 24 s render per clip.
- 23 multilingual channels automated (~450k views), shipped as a Windows app on the Microsoft Store.
- Hire: [Bulk Shopping Shorts from Links — AI Pipeline (Freelancer.com, $300)](https://www.freelancer.com/service/video_production/bulk-shopping-shorts-from-links-ai-pipeline?frm=changheekim) · [AI product short videos (Contra, $85)](https://contra.com/s/22cWOYRg-ai-product-short-videos-30-40s-for-tik-tok-reels-and-shorts)

## 2 · Trading — Pine Script indicators, pineoptimizer & exchange bots

TradingView Pine Script indicators/strategies with webhook alerts feeding exchange-API bots. Self-hosted monitoring UI shows listing signals, exchange connections, WebSocket latency and risk state.

![Trading ops dashboard](images/trading-dashboard.jpg)

![Trading dashboard on phone](images/trading-phone.jpg)

**Pine Script in TradingView** — script editor, strategy on a 1D BTCUSDT chart (built-in *RSI Example* strategy used as a sample):

![TradingView Pine Editor — Pine Script v5 strategy](images/tradingview-pine-editor.jpg)

![TradingView strategy chart — 1D BTCUSDT RSI Example](images/tradingview-strategy-chart.jpg)

*Chart shows TradingView's built-in "RSI Example" strategy on BTCUSDT 1D as a sample script. Past performance does not guarantee future results.*

**pineoptimizer** — a web tool I built that runs your TradingView Pine Script strategy across take-profit / stop-loss / leverage / indicator parameter ranges on historical exchange data, then re-checks the winner on held-out data:

![pineoptimizer — strategy optimization](images/pineoptimizer-optimize.jpg)

![pineoptimizer — example search results with out-of-sample check](images/pineoptimizer-results.jpg)

*Example searches on 4,320 Binance hourly candles (2026-06-16 → 2026-12-13), first 70% in-sample / last 30% out-of-sample. Results above are historical backtests only — past performance does not guarantee future results.*

- Upbit · Bithumb · Binance REST + WebSocket execution; position caps, per-order limits, daily-loss stop, kill-switch.
- Hire: [Pine Script Indicators & Crypto Trade Bots (Freelancer.com, $400)](https://www.freelancer.com/service/python/pine-script-indicators-and-crypto-trade-bots?frm=changheekim) · [TradingView Pine Script indicator or crypto trading bot (Contra, $290)](https://contra.com/s/lNb3sRBl-trading-view-pine-script-indicator-or-crypto-trading-bot)

## 3 · Telegram bots, mini apps & web dashboards

Bots that do real work — alerts, orders, subscriptions, payments, support — plus the web screen (mini app / web dashboard) when chat is not enough.

**Telegram bot — listing alerts** (exchange listing notices collected from Telegram channels and exchange announcement APIs, latency- and staleness-filtered, then pushed to a Telegram chat):

![Telegram listing-alert bot](images/telegram-alert-bot.jpg)

![Telegram bot profile card — @changhui_whitehat_bot](images/telegram-bot-card.jpg)

**Mini app / web dashboard** for the same listing bot — per-group trade settings (investment, leverage, take-profit, stop-loss), live feed status (Upbit / Bithumb / Binance / Telegram channels, WS latency) and the recent-signal log:

![Mini app / web dashboard — wide](images/miniapp-listing-wide.jpg)

![Mini app / web dashboard — phone](images/miniapp-listing-phone.jpg)

![Mini app / web dashboard — trade settings](images/miniapp-trade-settings.jpg)

- Telegram bots (Python aiogram / Node), mini app / web dashboard screens on React / Next.js, admin dashboards.
- Backend: REST + WebSocket APIs, Postgres, cron / scheduled jobs, webhooks, Stripe / PayPal / Paddle.
- Ops: Docker runbook, `.env` template, logging and alerting.
- Hire: [Telegram Bots, Mini Apps & Web Dashboards (Freelancer.com, $350)](https://www.freelancer.com/service/python/telegram-bots-mini-apps-and-web-dashboards?frm=changheekim) · [Telegram bots, mini apps and admin dashboards (Contra, $350)](https://contra.com/s/kLYmgqXR-telegram-bots-mini-apps-and-admin-dashboards)

---

## 4 · Live AI news & data platforms — automated publishing, 24/7

Three production web platforms I built and operate end to end. Each one runs an AI-powered pipeline that ingests real-time news and data, curates and rewrites it, and publishes automatically — with multilingual output and technical SEO for organic traffic.

| Platform | Live | What it covers | Languages |
|---|---|---|---|
| **EconoJabis** | [econojabis.com](https://econojabis.com) | Macro & markets briefing — interest rates, KOSPI/equities, FX, real estate, AI industry | KO |
| **Creator News** | [creator-news.info](https://creator-news.info) | YouTubers, streamers, influencers, K-pop and creator-industry news | KO · EN |
| **Global Sports Wire** | [gsportswire.cloud](https://gsportswire.cloud) | Global sports wire — football, basketball, NFL, baseball, tennis, golf | KO · EN · ES · JA |

- **AI-powered ingestion → curation → publishing**: real-time news/data collection, AI summarization and rewriting, scheduled and continuous auto-publishing with no manual editing.
- **Multilingual & technical SEO**: localized editions (up to 4 locales), `hreflang` alternates, Open Graph metadata, JSON-LD structured data and sitemaps.
- **24/7 live production**: always-on hosting, continuous deployment and monitoring.

---

Also building: calculators, content pipelines — see the other public repositories on this profile.

**Contact:** message me on [Freelancer.com @changheekim](https://www.freelancer.com/u/changheekim) or [Contra](https://contra.com/changhee_kim_urwv4fxw) · replies within the day (KST).
