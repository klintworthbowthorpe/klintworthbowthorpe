# Bowthorpe Klintworth

Independent Software Engineer focused on **Production AI Data Pipelines (RAG PDF/Table Normalization)**, **Zero-Dependency DNS/Deliverability & Webhook Audits**, **Shopify Liquid Structured Data Remediation**, **EU AI Act Article 50 Compliance Tooling**, and **Zero-Dependency Node.js MCP Servers**.

## New Path D: Production Pipeline, Deliverability & QA Engineering (Fixed-Scope, Async)

1. **RAG PDF & Markdown Table Normalization ($149–$300 Starter / $500+ Pipeline)**
   - Detect and repair merged header+first-row cells (`<br>` splits, schema-prefixed headers, placeholder headers, numeric headers) in Docling / Markdown exports
   - Cross-environment drift checks (Linux container vs. local builds) and row-level header-prefixed chunk linearization for vector stores (Qdrant / pgvector)
   - Deterministic Python regression tests (`unittest` / `pytest`) with zero bloated framework lock-in

2. **Zero-Dependency DNS (MX/SPF/DMARC) & Form/Webhook Health Audits ($149–$300)**
   - Audit RFC 7208 SPF 10-lookup limits, `?all` / `+all` misconfigurations, multiple-SPF PermErrors, and missing or `p=none` `_dmarc` policies
   - Static HTML `<form>` contract checks (e.g., catching `type="email"` on phone inputs) and HTTP/JSON webhook reachability probes
   - Automated DNS patch drafts and CI/cron watchdog scripts

3. **Async Backend & API Ingestion Connectors ($149–$300 Trial / $500+ Production)**
   - Idempotent webhook/API workers, clean schema validation, fail-closed parsing, and reproducible PR delivery

- **Overseas Async Intake Form**: [Submit a Fixed-Scope Project Brief](https://tally.so/r/aO6Q1b)

## Existing Compliance & E-Commerce Tooling (Fixed-Scope, Async)

1. **Shopify Liquid JSON-LD & Agency Overflow Patches ($500–$750)**
   - Deduplicate conflicting `Product` / `ProductGroup` JSON-LD blocks injected by themes and third-party review/SEO apps
   - Fix `sku` vs. `gtin`, `priceCurrency`, `schema.org/InStock`, `hasMerchantReturnPolicy`, and `OfferShippingDetails`
   - Live client-side checker: [shopify-agentic-audit](https://klintworthbowthorpe.github.io/shopify-agentic-audit/) · [Source](https://github.com/klintworthbowthorpe/shopify-agentic-audit)

2. **EU AI Act Article 50 Deployer Remediation Kit ($650)**
   - Updated for the **Dec 2, 2026** transition cutoff and **Feb 2, 2027** Code of Practice watermarking interoperability deadline
   - C2PA Content Credentials / `c2patool` export pipeline, EU-geo Annex I `"AI"` disclosure badges, and spoken audio-start disclaimers
   - Live client-side checker: [eu-ai-act-art50-audit](https://klintworthbowthorpe.github.io/eu-ai-act-art50-audit/) · [Source](https://github.com/klintworthbowthorpe/eu-ai-act-art50-audit)

## 国内异步工程定制入口（中文项目 · 48–72h 固定范围）

面向国内独立开发者、技术团队与跨境卖家，承接可书面异步闭环的短程工程交付（数电发票 XML/PDF 20 位票号解析与飞书多维表格防重、GB 45438-2025 本地元数据与角标校验、扣子迁 Dify/n8n 与异常告警、AI 出海合规与独立站结构化数据清洗）：

- **中文需求评估表（飞书多维表格）**：[填写异步定制评估表](https://my.feishu.cn/share/base/form/shrcnAC1GS7mpR1KUMKBHGEWVGe)
- **协作与开票边界**：全程文字 / 文档 / 代码 PR / 演示录屏纯异步交付（不接驻场与白天实时语音会议）；支持免票直结或配合个人数电普票代开，暂不承接必须开具 6%/13% 增值税专用发票或垫资账期的需求。

## Public Open-Source Proof of Work

- [`siliconflow-multimodal-mcp`](https://github.com/klintworthbowthorpe/siliconflow-multimodal-mcp) — Zero-dependency Node.js (`>=20`) ESM MCP server wrapping SiliconFlow Global & CN multimodal REST APIs (6 tools, mock-HTTP E2E tested with `node:test`).
- [`akool-rest-v3-mcp`](https://github.com/klintworthbowthorpe/akool-rest-v3-mcp) — Zero-dependency Node.js (`>=20`) ESM MCP server for Akool REST OpenAPI v3 workflows (5 tools, mock-HTTP E2E tested with `node:test`).
- [`shopify-agentic-audit`](https://github.com/klintworthbowthorpe/shopify-agentic-audit) — Zero-upload browser readiness audit for Shopify structured data and agentic checkout signals.
- [`eu-ai-act-art50-audit`](https://github.com/klintworthbowthorpe/eu-ai-act-art50-audit) — Zero-upload browser readiness audit for EU AI Act Art. 50 deployers.

## Engagement Terms & Contact

- **Delivery**: Clean-room code/snippets + automated verification tests, 50% kickoff / 50% on verified acceptance, 7-day post-delivery fix warranty (or upfront fixed-milestone acceptance for starter tasks).
- **Portfolio Hub**: [klintworthbowthorpe.github.io](https://klintworthbowthorpe.github.io/)
- **Direct Email**: `klintworthbowthorpe@gmail.com`
- **Dev.to**: [bowthorpe_klintworth_d639](https://dev.to/bowthorpe_klintworth_d639) · **Bluesky**: [@klintworth02.bsky.social](https://bsky.app/profile/klintworth02.bsky.social) · **Mastodon**: [@klintworthbowthorpe](https://mastodon.social/@klintworthbowthorpe)
