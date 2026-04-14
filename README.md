# Production Systems Portfolio
**Xtream Solutions** | Full-Stack Development & AI Automation

Live production systems built and maintained by Prince / Xtream Solutions.

---

## 1. Enviro Logistics Platform
**Freight compliance intelligence for hazardous waste carriers**

Merges FMCSA (2.2M+ carrier records) and EPA (500K+ handler records) to identify compliance gaps in the $80B+ waste transportation industry. Reduces carrier verification from 2-4 hours to 30 seconds.

**Stack:** FastAPI · PostgreSQL · n8n · Telegram Bot API · Docker · Cloudflare WAF/Tunnels · WordPress + WooCommerce · systemd · GitHub

| Metric | Value |
|---|---|
| FMCSA Records | 2.2M+ |
| Active Hazmat Carriers | 155,643 |
| EPA Handlers | 500,000+ |
| Compliance Gap Leads | 2,807 |
| Geocoding Completion | 93.1% |

**Key workflows:** Nightly async FMCSA + EPA enrichment · DOT status checker · Compliance gap scoring · JWT auth + RBAC · Docuseal document automation · Stripe billing

---

## 2. MC Delta
**Crypto market intelligence API with Telegram alerting**

Ingests live BTC/ETH/SOL/XRP price data. Detects MC Delta events (BTC moves 6-7.8% in <12h), tracks liquidity deltas, fires structured Telegram alerts for long/short signals.

**Stack:** Python · PostgreSQL · Telegram Bot API · Docker · GitHub

---

## 3. LevelUp VIP
**Auto-provisioned WordPress demo platform**

87+ live subdomains provisioned on demand via automation. Used for white-label SaaS demos and rapid client deployment.

**Stack:** WordPress · WooCommerce · n8n · DirectAdmin · Cloudflare DNS automation

---

## 4. SparkOps
**White-label AI SaaS for trade contractors**

AI operations layer for HVAC/plumbing/electrical contractors: lead intake, job scheduling, client communication workflows.

**Stack:** FastAPI · Python · n8n · Claude API · OpenRouter · Ollama · Cloudflare · Docker

---

## Infrastructure

```
4-node Tailscale mesh
├── xtreamaiserver   → AI automation, n8n, agent orchestration
├── xtreambtcserver  → Production APIs, PostgreSQL
├── xtreamai-t470    → Local workstation, Ollama LLM inference
└── openclaw-debian  → Playwright scraping, headless automation
```

**Daily tools:** GitHub · FastAPI · PostgreSQL · Docker · Python · n8n · Cloudflare · Linux/Ubuntu · systemd · Claude API · OpenRouter · Ollama · Telegram Bot API · WordPress

---

xtreamsolution.net | ramon@xtreamsolution.net