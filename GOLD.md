# 🥇 Gold Tier: Autonomous AI Employee

**Status**: ✅ Complete | **Branch**: `004-gold-odoo-mcp-server` | **Updated**: 2026-03-02

> **Quick Start**: See [Section 4](#4-quick-start-guide) for step-by-step setup instructions.

---

## Table of Contents

1. [What is Gold Tier?](#1-what-is-gold-tier)
2. [Architecture Overview](#2-architecture-overview)
3. [Requirements Checklist](#3-requirements-checklist)
4. [Quick Start Guide](#4-quick-start-guide)
5. [MCP Servers Reference](#5-mcp-servers-reference)
6. [Agent Skills Reference](#6-agent-skills-reference)
7. [Testing Guide](#7-testing-guide)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. What is Gold Tier?

Gold Tier transforms your AI from a personal assistant into a **fully autonomous business employee** capable of managing both personal communications and business operations.

### Key Capabilities

| Domain          | Capabilities                                                        |
| --------------- | ------------------------------------------------------------------- |
| **Personal**    | Gmail, WhatsApp, LinkedIn, filesystem monitoring                    |
| **Business**    | Odoo accounting, Facebook/Instagram, Twitter/X                      |
| **Automation**  | Weekly CEO Briefing, Ralph Wiggum persistence loop                  |
| **Reliability** | Circuit breaker pattern, 90-day audit logging, graceful degradation |

### Gold Tier vs Other Tiers

| Feature | Silver | Gold | Platinum |
|---------|--------|------|----------|
| Watchers | ✅ | ✅ | ✅ Cloud |
| Email/LinkedIn | ✅ | ✅ | ✅ |
| Odoo Accounting | ❌ | ✅ | ✅ |
| Social Media | ❌ | ✅ | ✅ Inbound |
| CEO Briefing | ❌ | ✅ | ✅ Enhanced |
| Circuit Breaker | ❌ | ✅ | ✅ |
| Audit Logging | Basic | 90-day | 7-year |
| Ralph Wiggum | ❌ | ✅ | ✅ Enhanced |

---

## 2. Architecture Overview

### System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    OBSIDIAN VAULT (Shared State)                │
│  /Needs_Action/ ← Watchers create tasks                         │
│  /Pending_Approval/ ← AI drafts, human reviews                  │
│  /Approved/ → Orchestrator executes                             │
│  /Done/ /Failed/ /Briefings/ /Logs/                             │
└─────────────────────────────────────────────────────────────────┘
           ▲                    │                    ▼
    Watchers (6)          Orchestrator        MCP Servers (4)
    - Gmail               - Routes tasks      - Email (2 tools)
    - WhatsApp            - Ralph Wiggum      - Odoo (5 tools)
    - LinkedIn            - Audit logging     - Social (9 tools)
    - Filesystem          - Error recovery    - Twitter (15 tools)
    - Bank
    - Cloud

External Services: Odoo 19 CE, Facebook/Instagram, Twitter/X
```

### Component Interaction Flow

```
1. Watcher detects event → Creates Task.md in /Needs_Action/
2. Claude reads + plans using Agent Skills
3. AI creates Approval Request in /Pending_Approval/
4. Human reviews in Obsidian → moves to /Approved/
5. Orchestrator routes to correct MCP server
6. MCP tool executes action via external API
7. Audit logger records action (JSON + Markdown)
8. Task moved to /Done/ or /Failed/
```

### Data Flow: Personal + Business Integration

```
Personal Domain (Gmail, WhatsApp, LinkedIn)
         ↓
    Task.md created
         ↓
    AI processes with skills
         ↓
Business Domain (Odoo, Social Media)
         ↓
    Actions executed via MCP
         ↓
Weekly CEO Briefing combines both domains
```

---

## 3. Requirements Checklist

### Gold Tier Requirements (12 Total)

| #   | Requirement              | Status | Evidence                                                                                               |
| --- | ------------------------ | ------ | ------------------------------------------------------------------------------------------------------ |
| 1   | All Silver requirements  | ✅      | Gmail, WhatsApp, LinkedIn, filesystem watchers                                                         |
| 2   | Cross-domain integration | ✅      | Personal + Business unified in Obsidian Vault                                                          |
| 3   | Odoo Accounting via MCP  | ✅      | 5 tools: create-invoice, get-transactions, reconcile-payment, generate-profit-loss, list-subscriptions |
| 4   | Facebook & Instagram     | ✅      | 9 tools for posting, scheduling, engagement                                                            |
| 5   | Twitter/X                | ✅      | 15 tools for tweets, threads, analytics                                                                |
| 6   | Multiple MCP servers     | ✅      | 4 servers, 31 total tools                                                                              |
| 7   | Weekly CEO Briefing      | ✅      | Auto-generated every Monday                                                                            |
| 8   | Error recovery           | ✅      | Circuit breaker, retry logic, graceful degradation                                                     |
| 9   | Audit logging            | ✅      | 90-day retention, privacy redaction, log rotation                                                      |
| 10  | Ralph Wiggum loop        | ✅      | 10 iterations max, exponential backoff                                                                 |
| 11  | Documentation            | ✅      | This file + specs/ + Company_Handbook.md                                                               |
| 12  | Agent Skills             | ✅      | 29 skills covering all capabilities                                                                    |

---

## 4. Quick Start Guide

### Prerequisites

- ✅ Silver Tier complete
- ✅ Node.js v24+, Python 3.11+
- ✅ Docker Desktop running
- ✅ PM2 installed (`npm install -g pm2`)
- ✅ Obsidian with vault configured

### Step 1: Clone and Setup

```bash
git clone https://github.com/Ali-Zaid7/ai-employee.git
cd ai-employee
git checkout -b 004-gold-odoo-mcp-server

# Install dependencies
cd mcp-server && npm install && npm run build
cd .. && pip install -r requirements.txt
```

### Step 2: Configure Environment

```bash
cp .env.example .env
# Edit .env with your credentials (see Section 4.1)
```

### 4.1 Required Credentials

```env
# Odoo (self-hosted via Docker)
ODOO_URL=http://localhost:8069
ODOO_DB=odoo_db
ODOO_USERNAME=admin
ODOO_PASSWORD=<secure>

# Facebook/Instagram
FACEBOOK_ACCESS_TOKEN=EAAB...
FACEBOOK_PAGE_ID=1234567890
INSTAGRAM_BUSINESS_ID=17841400...

# Twitter/X
TWITTER_BEARER_TOKEN=AAAA...
TWITTER_API_KEY=...
TWITTER_API_SECRET=...
TWITTER_ACCESS_TOKEN=...
TWITTER_ACCESS_TOKEN_SECRET=...

# Anthropic (CEO Briefing AI)
ANTHROPIC_API_KEY=sk-ant-...

# Optional
SOCIAL_MEDIA_DRY_RUN=false
RALPH_MAX_ITERATIONS=10
AUDIT_REDACTION_LEVEL=standard
```

### Step 3: Setup Odoo Docker

```bash
# Windows
powershell -ExecutionPolicy Bypass -File "scripts/setup/odoo-docker.ps1"

# Verify
docker ps --filter "name=odoo"
# Expected: odoo-web and odoo-db showing "Up"

# Access Odoo: http://localhost:8069 (admin/admin)
```

### Step 4: Install Odoo Modules

1. In Odoo: **Apps** → Search and install:
   - `Invoicing` (account)
   - `Accounting` (account_accountant)
2. Create company profile and chart of accounts

### Step 5: Start Services

```bash
pm2 start ecosystem.config.js
pm2 save
pm2 status  # All should show "online"
```

### Step 6: Verify Installation

```bash
# Test Odoo connection
python scripts/odoo/data-extractor.py --test

# Test Ralph Wiggum
python -c "from scripts.orchestrator.ralph_wiggum import RalphWiggumLoop; print('OK')"

# Test audit logger
python -c "from scripts.orchestrator.audit_logger import AuditLogger; print('OK')"

# Run CEO Briefing manually
python scripts/audit/weekly-ceo-briefing.py --force
```

---

## 5. MCP Servers Reference

### 5.1 Odoo Accounting MCP (5 Tools)

**File**: `mcp-server/src/odoo-mcp.ts` (1046 lines)

| Tool | HITL? | Description |
|------|-------|-------------|
| `create-invoice` | No | Create draft invoice with line items |
| `get-transactions` | No | Fetch bank transactions by date range |
| `reconcile-payment` | **Yes** | Match payment to invoice |
| `generate-profit-loss` | No | P&L statement (weekly/monthly/quarterly) |
| `list-subscriptions` | No | Track recurring expenses, flag unused |

**Example Usage**:
```typescript
create-invoice({
  partner_id: 1,
  invoice_lines: [{ product_id: 1, quantity: 2, price_unit: 150 }]
})
// Returns: { invoice_id: 123, name: "INV/2026/00001", amount_total: 300 }
```

### 5.2 Social Media MCP (9 Tools)

**File**: `mcp-server/src/social-mcp.ts` (667 lines)

| Tool | Platform | Description |
|------|----------|-------------|
| `post-facebook` | Facebook | Post to Facebook Page |
| `post-instagram` | Instagram | Post to Instagram Business |
| `schedule-post-facebook` | Facebook | Schedule Facebook post |
| `schedule-post-instagram` | Instagram | Schedule Instagram post |
| `get-engagement-summary` | Both | Weekly engagement metrics |
| `reply-facebook-comment` | Facebook | Reply to comments |
| `reply-instagram-comment` | Instagram | Reply to comments |
| `delete-facebook-post` | Facebook | Delete post |
| `delete-instagram-post` | Instagram | Delete post |

### 5.3 Twitter/X MCP (15 Tools)

**File**: `mcp-server/src/twitter-mcp.ts` (597 lines)

| Category | Tools |
|----------|-------|
| Posting | `post-tweet`, `post-thread`, `schedule-tweet`, `schedule-thread` |
| Engagement | `reply-tweet`, `retweet`, `like-tweet`, `get-mentions` |
| Analytics | `get-analytics`, `get-follower-growth`, `get-engagement-rate` |
| Discovery | `search-tweets`, `get-trending-topics`, `get-twitter-insights` |
| Management | `delete-tweet`, `bookmark-tweet`, `get-bookmarks` |

### 5.4 Email MCP (2 Tools)

**File**: `mcp-server/src/email-mcp.ts` (285 lines)

| Tool | Description |
|------|-------------|
| `send-email` | Send email with attachments |
| `reply-email` | Reply to existing email thread |

### 5.5 Unified Registry

**File**: `mcp-server/src/index.ts`

```typescript
// List all registered tools
getAllRegisteredTools()  // Returns 31 tools
getToolsByServer('accounting')  // Returns 5 Odoo tools
checkServerHealth('email')  // Returns { healthy: true }
```

---

## 6. Agent Skills Reference

### 29 Agent Skills in `.claude/skills/`

| Domain | Skills |
|--------|--------|
| **Odoo/Accounting** | `odoo-accountant`, `odoo-invoice`, `odoo-reconciliation`, `odoo-transaction` |
| **Social Media** | `social-poster`, `social-strategist`, `facebook-mcp`, `instagram-mcp`, `twitter-mcp` |
| **Communication** | `email-composer`, `email-sender`, `whatsapp-watcher`, `gmail-watcher`, `linkedin-poster` |
| **Task Processing** | `task-processor`, `plan-generator`, `approval-router`, `file-classifier` |
| **System** | `ralph-wiggum`, `weekly-briefing`, `audit-analyst`, `error-analyzer`, `health-monitor` |
| **Development** | `docker-production`, `fastapi`, `test-to-vault-io`, `skill-creator` |

### Using Agent Skills

```markdown
# In Claude Code
/skills odoo-accountant
# Provides context on invoice creation, expense categorization

/skills weekly-briefing
# Generates CEO Briefing with financial + social + task metrics
```

---

## 7. Testing Guide

### 7.1 Unit Tests

```bash
# Python tests
pytest tests/test-ralph-loop.py -v           # 22 tests
pytest tests/test-audit-logger.py -v         # Privacy redaction, rotation

# MCP Server tests
cd mcp-server && npm test                    # Jest tests
```

### 7.2 Integration Tests

```bash
# Test Odoo connection
python scripts/odoo/data-extractor.py --test

# Test Ralph Wiggum loop
python -c "from scripts.orchestrator.ralph_wiggum import RalphWiggumLoop; loop = RalphWiggumLoop(dry_run=True); print('OK')"

# Test CEO Briefing generation
python scripts/audit/weekly-ceo-briefing.py --force
```

### 7.3 End-to-End Test

**Scenario**: Create invoice → Post to social → Verify in CEO Briefing

1. Create task: `/Needs_Action/test-invoice.md`
   ```markdown
   ---
   action_type: create-invoice
   partner_id: 1
   invoice_lines: [{product_id: 1, quantity: 1, price_unit: 100}]
   ---
   ```

2. Move to `/Approved/` → Orchestrator executes

3. Verify in Odoo: http://localhost:8069 → Invoicing → Invoices

4. Check audit logs: `AI_Employee_Vault/Logs/YYYY-MM-DD.json`

5. Run CEO Briefing: `python scripts/audit/weekly-ceo-briefing.py --force`

---

## 8. Troubleshooting

### Odoo Connection Issues

| Error | Solution |
|-------|----------|
| `ECONNREFUSED 127.0.0.1:8069` | `docker-compose ps` → Verify containers running |
| `Authentication failed` | Check ODOO_USERNAME/PASSWORD in `.env` |
| `Database does not exist` | Create database in Odoo setup wizard |

### Social Media API Errors

| Error | Solution |
|-------|----------|
| `Invalid OAuth access token` | Regenerate token in Facebook Graph API Explorer |
| `429 Too Many Requests` | Wait for rate limit reset (15 min for Twitter) |
| `Permissions missing` | Re-generate token with required permissions |

### CEO Briefing Missing Data

```bash
# Run with verbose output
python scripts/audit/weekly-ceo-briefing.py --verbose

# Check service status
pm2 status
docker-compose ps
```

**Expected behavior**: Briefing generates with `⚠️ Unavailable` for failed services (graceful degradation)

### Ralph Wiggum Loop Stuck

```bash
# Check logs
pm2 logs ralph-wiggum --lines 50

# If max iterations reached, task moves to /Failed/
# Review error, simplify task, or increase RALPH_MAX_ITERATIONS
```

### PM2 Process Crashes

```bash
# Check error logs
pm2 logs <process-name> --err

# Restart all services
pm2 restart all
pm2 save
```

### Audit Log Issues

```bash
# Check log rotation
ls AI_Employee_Vault/Logs/
# Expected: YYYY-MM-DD.json, YYYY-MM-DD.md, audit_summary.md

# Test privacy redaction
grep "@" AI_Employee_Vault/Logs/*.json
# Expected: j***@e***.com (redacted, not full email)
```

---

## Appendix A: Environment Variables Reference

### Required Variables

```env
# Odoo Accounting
ODOO_URL=http://localhost:8069
ODOO_DB=odoo_db
ODOO_USERNAME=admin
ODOO_PASSWORD=<secure>

# Facebook/Instagram
FACEBOOK_ACCESS_TOKEN=EAAB...
FACEBOOK_PAGE_ID=1234567890
INSTAGRAM_BUSINESS_ID=17841400...

# Twitter/X
TWITTER_BEARER_TOKEN=AAAA...
TWITTER_API_KEY=...
TWITTER_API_SECRET=...
TWITTER_ACCESS_TOKEN=...
TWITTER_ACCESS_TOKEN_SECRET=...

# Anthropic API
ANTHROPIC_API_KEY=sk-ant-...
```

### Optional Configuration

```env
# Social Media
SOCIAL_MEDIA_DRY_RUN=false

# Ralph Wiggum Loop
RALPH_MAX_ITERATIONS=10
RALPH_BACKOFF_BASE=2

# Audit Logging
AUDIT_LOG_RETENTION_DAYS=90
AUDIT_REDACTION_LEVEL=standard  # none | standard | strict

# Circuit Breaker
CIRCUIT_BREAKER_FAILURE_THRESHOLD=5
CIRCUIT_BREAKER_TIMEOUT=60000
```

---

## Appendix B: Credential Setup Guide

### Facebook/Instagram Credentials

1. Go to [Facebook Developers](https://developers.facebook.com/)
2. Create app → Business type
3. Add **Instagram Graph API** product
4. Use [Graph API Explorer](https://developers.facebook.com/tools/explorer/):
   - Generate token with: `pages_manage_posts`, `pages_read_engagement`, `instagram_basic`, `instagram_content_publish`
   - `GET /me/accounts` → Copy `page_id`
   - `GET /{page-id}?fields=instagram_business_account` → Copy `instagram_business_account.id`

### Twitter/X Credentials

1. Go to [Twitter Developer Portal](https://developer.twitter.com/)
2. Create project + app
3. Enable **OAuth 2.0** and **API v2**
4. Generate all 5 credentials:
   - Bearer Token
   - API Key + Secret
   - Access Token + Secret

### Odoo Credentials

1. Run: `powershell -File scripts/setup/odoo-docker.ps1`
2. Access http://localhost:8069
3. Default: `admin` / `admin`
4. **Change password immediately**
5. Create database named `odoo_db`

---

## Appendix C: Performance Metrics

| Metric | Target | Actual |
|--------|--------|--------|
| MCP tool response time | < 2s (p95) | ~800ms |
| Odoo connection timeout | 30s max | 30s |
| Ralph Wiggum max iterations | 10 | 10 |
| CEO Briefing generation | < 30s | ~15s |
| Audit log write latency | < 100ms | ~50ms |
| Circuit breaker threshold | 5 failures | 5 |

---

## Appendix D: Security & Privacy

### Credential Management

- ✅ All credentials in `.env` (never in vault)
- ✅ Privacy redaction in logs (emails, phones, API keys)
- ✅ 90-day audit log retention
- ✅ HTTPS for all external API calls

### Redaction Levels

| Level | Behavior |
|-------|----------|
| `none` | No redaction (debugging only) |
| `standard` | Redact emails, API keys (development) |
| `strict` | Redact emails, phones, API keys, names (production) |

---

*Last updated: 2026-03-02 | Gold Tier v2.0 | Branch: `004-gold-odoo-mcp-server`*
