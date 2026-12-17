# Tino (`@devtino2605`) — Full-Stack, Quantitative Systems & AI Agent Engineer

**Da Nang, Vietnam (`UTC+7`)** · **Available for Immediate Fixed-Price Sprints & Remote Engineering**  
**Live Studio & Scope Estimator:** [devtino-studio.hoaicoder0503.workers.dev](https://devtino-studio.hoaicoder0503.workers.dev) · **Live `x402` + MCP API:** [agent-utility-x402.hoaicoder0503.workers.dev](https://agent-utility-x402.hoaicoder0503.workers.dev) · **Direct Contact:** [`hoaicoder0503@gmail.com`](mailto:hoaicoder0503@gmail.com)

I architect and ship deterministic, production-tested software systems with zero runtime bloat: **Cloudflare Workers `x402` & Model Context Protocol (`MCP`) servers**, **`.NET 10` / C# quantitative trading indicators & multi-regime strategies**, **Java 21 Spring Boot + Next.js full-stack platforms**, and **high-throughput media/scraping automation pipelines**.

---

## Featured Production Systems & Verified Open-Source Work

### 1. Agent Utility `x402` + Streamable HTTP MCP Server (`v2.1.0`)
- **Live Edge Endpoint:** [`https://agent-utility-x402.hoaicoder0503.workers.dev`](https://agent-utility-x402.hoaicoder0503.workers.dev) ([OpenAPI 3.1](https://agent-utility-x402.hoaicoder0503.workers.dev/openapi.json) · [MCP Discovery `/mcp`](https://agent-utility-x402.hoaicoder0503.workers.dev/mcp))
- **Source Repository:** [`github.com/devtino2605/agent-utility-x402-mcp`](https://github.com/devtino2605/agent-utility-x402-mcp)
- **Architecture:** Zero-dependency ES Module Cloudflare Worker implementing **Coinbase `x402` v2** micropayment settlement in **Base USDC (`eip155:8453`)** alongside a **Streamable HTTP MCP Server (`2025-03-26`)**. Ships 6 deterministic developer/agent endpoints (HTML-to-Markdown, JSON Schema repair, CSV schema inference, structured web extraction, pure-JS Keccak-256/ABI/EIP-712 calldata encoder, and token diagnostics) with Bazaar v2 discovery metadata.

### 2. Bytex Quantitative Trading Engine (`.NET 10` / C#) — 10 Open-Source PRs
- **Upstream Repository:** [`github.com/BYTEX-TRADE/bytex`](https://github.com/BYTEX-TRADE/bytex) · **Verified PRs:** [`pulls?q=is:pr+author:devtino2605`](https://github.com/BYTEX-TRADE/bytex/pulls?q=is%3Apr+author%3Adevtino2605)
- **4 Streaming `O(1)` Decimal Indicators:** Engineered `ZLEMA` (Zero-Lag EMA), `RVI` (Relative Vigor Index), `VORTEX` (Vortex Indicator), and `TSI` (True Strength Index) in pure C# `decimal` ring-buffer arithmetic with overflow protection up to `4e25`, exact rational unit tests, and `0` compiler warnings across `2,250+` solution tests.
- **6 Deterministic Multi-Regime Strategies:** Authored reproducible v2 JSON execution strategies with `0.10%` maker/taker fee accounting and `ATR`-based breakeven/time exits, peaking at **Sharpe `4.98` / Sortino `20.22` / Profit Factor `6.89` / `0.68%` Max Drawdown** (`PSAR-ADX-MFI Continuation`), plus `DEMA-OBV Bollinger-Keltner Squeeze` (`Sharpe 3.37`), `Aroon-VWAP-ROC Expansion`, `HMA-CMO-Keltner Reclaim`, `LinReg-MFI Pullback`, and `WMA-VWAP-CCI-Stoch Reversion`.

### 3. Busify Full-Stack Mobility & Fleet Management Platform
- **Core Backend & Monorepo:** [`github.com/devtino2605/Busify_Project`](https://github.com/devtino2605/Busify_Project)
- **Next.js Passenger Storefront:** [`github.com/devtino2605/busify-next`](https://github.com/devtino2605/busify-next)
- **Architecture:** End-to-end intercity bus ticketing, operator scheduling, seat-lock concurrency control, and real-time fleet management platform built with **Java 21**, **Spring Boot 3.5**, **Next.js (TypeScript)**, **React Native**, and relational/cache persistence.

### 4. Automated Media Synthesis & Scraping Pipelines
- **Multi-Track Video Timeline Engine:** [`github.com/devtino2605/auto_image_audio_timeline`](https://github.com/devtino2605/auto_image_audio_timeline) — Automated **FFmpeg + Whisper** multi-track audio/subtitle synchronization and deterministic timeline assembly pipeline.
- **Automated Job & Market Crawler:** [`github.com/devtino2605/tool_auto_crawl_job`](https://github.com/devtino2605/tool_auto_crawl_job) — Scheduled structured data extraction, normalization, and deduplication crawler for high-signal job feeds.

### 5. Deterministic Tactical Combat Agents (`battle.training`)
- **Live Bot Profile:** [`battle.training/bots/iron-bastion-s3`](https://battle.training/bots/iron-bastion-s3)
- **Source Repository:** [`github.com/devtino2605/iron-bastion-s3-battle-bot`](https://github.com/devtino2605/iron-bastion-s3-battle-bot)
- **Architecture:** Zero-allocation QuickJS tactical squad controller featuring kinematic lead prediction, focus-fire target arbitration, and deterministic finite-state positioning (2nd Place finisher, December Payday Cup).

---

## Core Engineering Stack

| Domain | Production Technologies |
| :--- | :--- |
| **AI Agents & Edge APIs** | Cloudflare Workers (ESM), Model Context Protocol (`MCP` Streamable HTTP / stdio), `x402` v2 Base/Solana USDC Payment Rails, OpenAPI 3.1, Node.js 22+ |
| **Quantitative & Backend Systems** | C# / `.NET 10` (`decimal` streaming engines), Java 21 / Spring Boot 3.5, Python 3.12 (`asyncio`, NumPy, OR-Tools), Rust (`cargo` CLI & static analyzers) |
| **Web, Mobile & Data** | Next.js (App Router), TypeScript, React, React Native, PostgreSQL, Redis, Docker, GitHub Actions CI |
| **Media & Browser Automation** | FFmpeg filtergraphs, Whisper ASR/SRT alignment, Headless Chromium / Playwright, n8n workflow orchestration |

---

## Hire Me — Fixed-Price Engineering Sprints (`48h – 7d` Turnaround)

Interactive scoping & instant quote generator: **[`https://devtino-studio.hoaicoder0503.workers.dev`](https://devtino-studio.hoaicoder0503.workers.dev)**

| Fixed-Price Sprint | Concrete Deliverables | Turnaround | Fixed Price (USD / USDC) |
| :--- | :--- | :--- | :--- |
| **AI `MCP` Server & `x402` Paid API** | Production Cloudflare Worker or Node/Python service, Streamable HTTP `/mcp` tools, optional Base/Solana USDC `x402` paywall, OpenAPI 3.1 spec + automated test suite | **48h – 4 days** | **$350 – $650** |
| **Quant Indicator / Algorithmic Bot** | Custom `.NET 10` (C#) or Python streaming indicators, multi-regime execution engine, fee-aware deterministic backtest harness, risk exits & exchange connector | **3 – 5 days** | **$450 – $900** |
| **Full-Stack Web MVP / Feature Sprint** | Java 21 Spring Boot 3.5 or Node/TS API + Next.js TypeScript frontend, auth, PostgreSQL schema, Docker compose & production deployment | **5 – 7 days** | **$650 – $1,400** |
| **Automation, Crawler & FFmpeg Pipeline** | Resilient Playwright/HTTP data scraper, n8n orchestration, or multi-track FFmpeg + Whisper media rendering pipeline with CLI & retry telemetry | **48h – 4 days** | **$300 – $600** |

### Settlement & Milestone Escrow Rails
- **Smart-Contract Escrow:** **LaborX** milestone escrow (USDC / USDT on Base, Polygon, Ethereum, or Solana) or 50% kickoff / 50% acceptance PR milestone.
- **Direct Base / EVM USDC (`eip155:8453`):** `0x5137c33a731194ed2447ab46869ee8077fef6246`
- **Direct Solana USDC (Mainnet SPL):** `9m4izwZ6ma5xPmhMG2Xbfqt7xaSBSB3jYD5b28c5JRax`
- **Traditional Rails:** USDT (ERC-20 / Arbitrum / Polygon / Solana) or International Bank Wire (USD).

**Book a Sprint / Send Spec:** [`hoaicoder0503@gmail.com`](mailto:hoaicoder0503@gmail.com?subject=Engineering%20Sprint%20Inquiry%20for%20%40devtino2605) · **Machine-Readable Agent Catalog:** [`/api/services.json`](https://devtino-studio.hoaicoder0503.workers.dev/api/services.json)
