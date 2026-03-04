# Silver Tier — Complete Guide

> **Who this is for**: Someone who has completed Bronze tier and wants to build a fully functional AI Employee.
> This document explains everything built in Silver tier: what it is, why it exists, how to set it up, and how to test it.
> **Prerequisite**: You must have Bronze tier complete first.

---

## What Is the "Silver Tier"?

**Silver Tier** transforms your AI Employee from a passive system into an **active assistant** that:
- Watches multiple communication channels (Gmail, WhatsApp, LinkedIn, files)
- Thinks before acting (creates Plan.md reasoning documents)
- Asks for your approval on important actions
- Executes approved actions automatically
- Can post to LinkedIn to generate business leads
- Runs on a schedule (doesn't need you to trigger it)

Think of it as: **"The employee is now working, not just watching."**

### Bronze vs. Silver — What's New?

| Feature           | Bronze                | Silver                                    |
| ----------------- | --------------------- | ----------------------------------------- |
| Watchers          | 1 (Filesystem)        | 4 (Gmail, WhatsApp, LinkedIn, Filesystem) |
| AI Reasoning      | Basic task processing | Plan.md generation with risk assessment   |
| External Actions  | None                  | Email sending, LinkedIn posting           |
| Approval Workflow | Manual file moves     | Automated approval system with MCP server |
| Scheduling        | Manual triggering     | Cron/Task Scheduler automation            |
| Agent Skills      | 4 basic skills        | 10 specialized skills                     |

---

## The Silver Tier Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                        PERCEPTION LAYER                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────┐ │
│  │Gmail Watcher│  │WhatsApp     │  │LinkedIn     │  │File    │ │
│  │             │  │Watcher      │  │Watcher      │  │Watcher │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └───┬────┘ │
│         │                │                │             │      │
│         └────────────────┴────────────────┴─────────────┘      │
│                              │                                 │
│                    Creates .md files in                        │
│                    /Needs_Action/                              │
└──────────────────────────────┬─────────────────────────────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────────┐
│                        REASONING LAYER                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Claude Code + Agent Skills                             │   │
│  │  - Reads Needs_Action/                                  │   │
│  │  - Consults Company_Handbook.md                         │   │
│  │  - Creates Plan.md with reasoning                       │   │
│  │  - Routes to Auto-Execute or Pending_Approval           │   │
│  └─────────────────────────────────────────────────────────┘   │
└──────────────────────────────┬─────────────────────────────────┘
                               │
              ┌────────────────┴────────────────┐
              │                                 │
              ▼                                 ▼
    ┌─────────────────┐               ┌─────────────────┐
    │  Low Risk       │               │  High Risk      │
    │  Auto-execute   │               │  Needs Approval │
    │  (log & done)   │               │  → Pending_     │
    │                 │               │    Approval/    │
    └─────────────────┘               └────────┬────────┘
                                               │
                                               │ You move to
                                               │ /Approved/
                                               ▼
┌────────────────────────────────────────────────────────────────┐
│                        ACTION LAYER                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Orchestrator (watches /Approved/)                      │   │
│  │  - Parses approval file                                 │   │
│  │  - Calls ActionExecutor                                 │   │
│  │  - Executes via MCP Server or API Client                │   │
│  │  - Logs result, moves to Done/ or Failed/               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │Email MCP     │  │LinkedIn API  │  │WhatsApp MCP  │          │
│  │Server        │  │Client        │  │(Gold tier)   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└───────────────────────────────────────────────────────────────-┘
```

**Plain English flow**:
1. Watchers detect new emails/messages/files → create task files
2. Claude reads tasks → creates Plan.md with reasoning
3. Low-risk actions → auto-execute
4. High-risk actions → wait for your approval
5. You move file to `/Approved/` → Orchestrator executes it
6. Result logged → file moved to `/Done/` or `/Failed/`

---

## The Vault — Silver Tier Structure

Silver tier adds new folders and enhances existing ones:

```
AI_Employee_Vault/
├── Inbox/                      ← Raw files (legacy)
├── Needs_Action/               ← Tasks waiting for Claude
│   ├── Cloud/                  ← Tasks from email/LinkedIn
│   └── Local/                  ← Tasks from file drops
├── Plans/                      ← NEW: AI reasoning documents
│   ├── Cloud/
│   └── Local/
├── Pending_Approval/           ← Actions waiting for YOUR approval
│   ├── Cloud/
│   │   ├── Email/              ← Email approvals
│   │   ├── LinkedIn/           ← LinkedIn post approvals
│   │   └── WhatsApp/           ← Message approvals
│   └── Local/
├── Approved/                   ← You approved → executes automatically
├── Rejected/                   ← You rejected → logged, no action
├── Done/                       ← Completed tasks
├── Failed/                     ← Tasks that failed after approval
├── Logs/                       ← Audit trail (daily .md files)
│   ├── 2026-02-24.md
│   └── orchestrator.log
├── Dashboard.md                ← Live status
├── Company_Handbook.md         ← Rules (updated for Silver)
└── Business_Goals.md           ← NEW: Your business context
```

### New File: `Business_Goals.md`

This file tells Claude what your business does, so it can generate relevant LinkedIn posts and make smart decisions.

**Example content**:
```markdown
# Business Goals

## Company Overview
**Name**: Your Company Name
**Industry**: AI Consulting
**Target Audience**: Small business owners, startups

## Q1 2026 Objectives
- Generate 10 qualified leads per month
- Post 3x per week on LinkedIn
- Respond to all inquiries within 2 hours

## Services
1. AI Employee Implementation ($5,000)
2. Process Automation Consulting ($3,000)
3. Staff Training ($1,500/day)

## Brand Voice
- Professional but approachable
- Educational, not salesy
- Focus on practical benefits
```

---

## The Four Watchers — What They Do

### Watcher 1: Gmail Watcher

**File**: `scripts/watchers/gmail_watcher.py`

**What it does**: Polls your Gmail inbox every 60 seconds for important unread emails. When it finds one, it creates a task file in `Needs_Action/Cloud/`.

**Features**:
- OAuth2 authentication (secure, no passwords in code)
- Automatic token refresh
- Only watches `is:unread is:important` emails
- Tracks processed email IDs to avoid duplicates
- 60-second detection guarantee

**Task file created**:
```yaml
---
id: EMAIL_abc123_20260224
source: gmail
from: client@example.com
subject: Project Inquiry
received: 2026-02-24T10:30:00Z
priority: high
status: pending
---

## Email Content
Hi, I'm interested in your AI Employee services...

## Suggested Actions
- [ ] Reply to sender
- [ ] Create follow-up task
- [ ] Archive after processing
```

---

### Watcher 2: WhatsApp Watcher

**File**: `scripts/watchers/whatsapp_watcher.py`

**What it does**: Monitors WhatsApp Web for new messages containing urgent keywords.

**Features**:
- Playwright browser automation
- Persistent session (stays logged in)
- Keyword filtering: `urgent`, `asap`, `invoice`, `payment`, `help`
- 30-second polling interval

**⚠️ Terms of Service Warning**: This uses WhatsApp Web automation which may violate WhatsApp's ToS. Use only for educational/hackathon purposes. For production, use the official WhatsApp Business API.

**Task file created**:
```yaml
---
id: WHATSAPP_xyz789_20260224
source: whatsapp
from: +1234567890
received: 2026-02-24T11:15:00Z
keywords: [urgent, invoice]
priority: high
status: pending
---

## Message Content
Hi, urgent! Can you send the invoice for last month?

## Suggested Actions
- [ ] Send invoice
- [ ] Confirm receipt
```

---

### Watcher 3: LinkedIn Watcher

**File**: `scripts/watchers/linkedin_watcher.py`

**What it does**: Monitors LinkedIn for new messages, connection requests, and post engagement.

**Features**:
- Playwright browser automation
- Persistent session
- Urgency classification (high/medium/low)
- Tracks processed items

**⚠️ Terms of Service Warning**: This uses LinkedIn Web automation. Use only for educational purposes. For production, use the official LinkedIn API.

**Task file created**:
```yaml
---
id: LINKEDIN_msg456_20260224
source: linkedin
from: John Doe (CEO at StartupCo)
type: message
received: 2026-02-24T14:00:00Z
urgency: medium
status: pending
---

## Message Content
Hi, I saw your post about AI automation. Can we discuss?

## Suggested Actions
- [ ] Reply professionally
- [ ] Schedule call
- [ ] Send company info
```

---

### Watcher 4: Filesystem Watcher (Bronze, Enhanced)

**File**: `scripts/watchers/filesystem_watcher.py`

**What it does**: Watches a folder for any new files and creates tasks.

**Silver tier enhancement**: Now supports subfolders for different sources:
- `drop/local/` → `Needs_Action/Local/`
- `drop/email/` → `Needs_Action/Cloud/`

---

### Watcher Validation — 60-Second Detection Guarantee

All Silver Tier watchers must comply with **Constitution §VIII** (60-second detection guarantee). 

**Validation Task**: T060 in `/specs/004-gold-odoo-mcp-server/tasks.md` contains the compliance test that validates all watchers detect events within 60 seconds.

**See**: [Task T060: Verify Watcher 60-Second Detection Compliance](../specs/004-gold-odoo-mcp-server/tasks.md#task-t060-verify-watcher-60-second-detection-compliance)

---

## The MCP Server — External Actions

**What is MCP?**: Model Context Protocol is a standard for AI assistants to interact with external systems. Think of it as a "plugin system" for Claude.

**Silver Tier MCP Server**: `mcp-server/src/email-mcp.ts`

### Tools Available

| Tool | What It Does | Risk Level |
|------|-------------|------------|
| `send_email` | Send a single email | High |
| `reply_email` | Reply to an email thread | High |
| `draft_email` | Create a draft (doesn't send) | Medium |
| `send_batch` | Create multiple drafts | Medium |
| `test_connection` | Test SMTP connectivity | Low |

### How MCP Works

```
Claude decides to send email
         │
         ▼
┌─────────────────┐
│ ActionExecutor  │ ← Python wrapper
└────────┬────────┘
         │ JSON-RPC call
         ▼
┌─────────────────┐
│ MCP Server      │ ← Node.js process
│ (email-mcp.ts)  │
└────────┬────────┘
         │ SMTP
         ▼
┌─────────────────┐
│ Gmail/SMTP      │
│ Server          │
└─────────────────┘
```

### MCP Message Format

**Request** (Python → MCP):
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "send_email",
    "arguments": {
      "to": "client@example.com",
      "subject": "Invoice #123",
      "body": "Dear Client..."
    }
  }
}
```

**Response** (MCP → Python):
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "status": "sent",
    "message_id": "msg_abc123"
  }
}
```

---

## ActionExecutor — The Clean Interface

**File**: `scripts/orchestrator/action_executor.py`

**What it does**: Provides a simple Python API for all external actions, hiding the complexity of MCP communication.

### Usage Examples

```python
from scripts.orchestrator.action_executor import ActionExecutor

# Create executor
executor = ActionExecutor(
    mcp_server_path="mcp-server/build/email-mcp.js",
    dry_run=False,  # Set True to simulate without sending
)

# Send email
result = executor.send_email(
    to="client@example.com",
    subject="Invoice #123",
    body="Dear Client...",
)

if result.success:
    print(f"Email sent: {result.message}")
else:
    print(f"Failed: {result.error}")

# Post to LinkedIn
result = executor.post_linkedin(
    content="Excited to announce our new AI Employee service!",
    hashtags=["AI", "Automation", "Business"],
)

# Send WhatsApp
result = executor.send_whatsapp(
    phone="+1234567890",
    message="Hi! Your invoice is ready.",
)
```

### ActionResult Structure

```python
@dataclass
class ActionResult:
    success: bool          # True/False
    message: str           # Human-readable message
    error: str | None      # Error message if failed
    error_type: ErrorType  # TRANSIENT or PERMANENT
    action_type: str       # e.g., "send_email"
    response_data: dict    # Raw response from API
    attempts: int          # How many tries it took
    duration_ms: float     # How long it took
```

### Error Classification

The system automatically classifies errors to decide whether to retry:

| Error Type | Examples | Retry? |
|------------|----------|--------|
| **TRANSIENT** | Timeout, network error, rate limit, 503, 429 | YES |
| **PERMANENT** | Invalid email, unauthorized, 404, bad request | NO |
| **UNKNOWN** | Anything else | YES (default to safe) |

### Retry Logic

- **Exponential backoff**: Wait time doubles each retry (1s → 2s → 4s)
- **Max delay**: Capped at 30 seconds
- **Jitter**: Random variation (50-100%) to avoid thundering herd
- **Configurable**: Set via environment variables

```ini
# .env settings
MCP_MAX_RETRIES=3
MCP_BASE_DELAY_MS=1000
```

---

## Human-in-the-Loop Approval Workflow

This is the **most important** Silver tier feature. It ensures the AI never does anything risky without your approval.

### The Approval Flow

```
1. Claude detects action needed (e.g., reply to email)
         │
         ▼
2. Check Company_Handbook.md risk rules
         │
         ├── Low Risk ──→ Auto-execute → Log → Done/
         │
         └── High Risk ──→ Create approval file
                              │
                              ▼
3. File created in /Pending_Approval/Email/
   (You get notified somehow — check folder)
         │
         ▼
4. You review the file
   - Read the proposed action
   - Check the reasoning
         │
         ├── Approve: Move to /Approved/
         │              │
         │              ▼
         │        Orchestrator executes
         │              │
         │              ├── Success → Done/
         │              │
         │              └── Failure → Failed/
         │
         └── Reject: Move to /Rejected/
                      │
                      ▼
                Logged, no action
```

### Approval File Format

When Claude needs approval, it creates a file like this:

```markdown
---
action_type: send_email
task_id: EMAIL_abc123_20260224
risk_level: high
created: 2026-02-24T10:30:00Z
expires: 2026-02-25T10:30:00Z
status: pending
parameters:
  to: client@example.com
  subject: Re: Project Inquiry
  body: |
    Dear Client,
    
    Thank you for your inquiry...
---

## Action Summary
**Type**: Send Email
**To**: client@example.com
**Subject**: Re: Project Inquiry

## Reasoning
Client inquired about services. This is a standard business response.
Risk level: HIGH (external communication)

## Proposed Email Body
Dear Client,

Thank you for your inquiry about our AI Employee services...

---
## To Approve
Move this file to /Approved/ folder

## To Reject
Move this file to /Rejected/ folder with rejection_reason in frontmatter
```

### How to Approve

**Option 1: Manual (PowerShell)**
```powershell
# Move to Approved
mv AI_Employee_Vault\Pending_Approval\Email\APPROVAL_001.md AI_Employee_Vault\Approved\

# Move to Rejected (add rejection reason first)
# Edit file, add: rejection_reason: "Not appropriate right now"
mv AI_Employee_Vault\Pending_Approval\Email\APPROVAL_001.md AI_Employee_Vault\Rejected\
```

**Option 2: Windows Explorer**
1. Open `AI_Employee_Vault\Pending_Approval\Email\`
2. Read the file
3. Drag to `Approved\` or `Rejected\`

**Option 3: Obsidian**
1. Open vault in Obsidian
2. Navigate to Pending_Approval/Email/
3. Right-click → Move → Choose destination

---

## The Orchestrator — Execution Engine

**File**: `scripts/orchestrator/orchestrator.py`

**What it does**: Watches `/Approved/` folder and executes approved actions automatically.

### Features

- **Claim-by-move pattern**: Only acts when files are moved INTO `/Approved/`
- **Rate limiting**: Max 10 actions per minute (configurable)
- **Retry logic**: Retries transient failures with backoff
- **Privacy-safe logging**: Redacts email addresses, subjects
- **Dashboard updates**: Logs all activity to `Dashboard.md`

### How to Start the Orchestrator

```powershell
# Basic usage
uv run python scripts\orchestrator\orchestrator.py AI_Employee_Vault

# Dry run (simulate without executing)
uv run python scripts\orchestrator\orchestrator.py AI_Employee_Vault --dry-run

# Custom MCP server path
uv run python scripts\orchestrator\orchestrator.py AI_Employee_Vault --mcp-server path/to/email-mcp.js
```

**Expected output**:
```
2026-02-24 10:00:00 [INFO] Orchestrator started
2026-02-24 10:00:00 [INFO]   Watching approvals: AI_Employee_Vault\Approved
2026-02-24 10:00:00 [INFO]   Watching rejections: AI_Employee_Vault\Rejected
2026-02-24 10:00:00 [INFO]   Rate limit: 10 actions/min
2026-02-24 10:00:00 [INFO]   MCP retries: 3 (backoff: 1000ms)
2026-02-24 10:00:00 [INFO]   Log file: AI_Employee_Vault\Logs\orchestrator.log
```

Leave this running in the background. It will process approvals as you move them.

---

## LinkedIn Auto-Posting for Business

This is a **key Silver tier feature**: automatically generating and posting LinkedIn content to generate business leads.

### How It Works

```
1. LinkedIn Watcher detects engagement
   OR
   Scheduled trigger (daily/weekly)
         │
         ▼
2. Claude reads Business_Goals.md for context
         │
         ▼
3. LinkedIn Poster Skill generates post
   - Professional tone
   - Relevant to business
   - Includes hashtags
         │
         ▼
4. Creates approval file in /Pending_Approval/LinkedIn/
         │
         ▼
5. You approve → posted via LinkedIn API
```

### The LinkedIn Poster Skill

**File**: `.claude/skills/linkedin-poster/SKILL.md`

**Post Types**:
- **Achievement**: "Just completed a project..."
- **Educational**: "Here's a tip for..."
- **Promotion**: "Announcing our new service..."
- **Insight**: "Interesting trend I'm seeing..."

**How to invoke**:
```
/linkedin-poster
```

Or ask Claude:
```
"Generate a LinkedIn post about our new AI Employee service"
```

**Output**: Approval file in `Pending_Approval/LinkedIn/`

### Example LinkedIn Post Approval File

```markdown
---
action_type: post_linkedin
task_id: LINKEDIN_POST_20260224
post_type: educational
created: 2026-02-24T09:00:00Z
content: |
  🚀 5 Signs Your Business Needs an AI Employee

  1. You're spending 10+ hours/week on repetitive tasks
  2. Important emails slip through the cracks
  3. Social media posting is inconsistent
  4. You want 24/7 monitoring but can't hire overnight staff
  5. You're ready to scale but processes aren't automated

  The solution? A Personal AI Employee that works 24/7 for less than
  the cost of a part-time assistant.

  Want to see how it works? Drop a comment or DM me.

  #AIAutomation #BusinessEfficiency #DigitalTransformation
hashtags:
  - AIAutomation
  - BusinessEfficiency
  - DigitalTransformation
schedule_time: null
---

## Post Summary
**Type**: Educational
**Length**: 847 characters
**Hashtags**: 3

## To Approve
Move this file to /Approved/ folder
```

### LinkedIn API Client

**File**: `scripts/linkedin/client.py`

**What it does**: Pure Python client for LinkedIn API (no browser automation).

**Usage**:
```python
from scripts.linkedin.client import LinkedInClient

client = LinkedInClient()

result = client.create_post(
    content="Your post content here...",
    hashtags=["AI", "Automation"],
    visibility="PUBLIC",  # or "CONNECTIONS"
)

if result["success"]:
    print(f"Post created: {result['post_url']}")
else:
    print(f"Failed: {result['error']}")
```

**OAuth Setup Required**:
1. Create LinkedIn app at https://www.linkedin.com/developers/apps
2. Get Client ID and Client Secret
3. Add to `.env`:
   ```ini
   LINKEDIN_CLIENT_ID=your_client_id
   LINKEDIN_CLIENT_SECRET=your_client_secret
   LINKEDIN_REDIRECT_URI=http://localhost:8080/callback
   ```
4. Run auth flow once to get token

---

## Claude Reasoning Loop — Plan.md Generation

Silver tier adds **structured reasoning** before acting. Claude doesn't just react — it thinks.

### The Plan Generator Skill

**File**: `.claude/skills/plan-generator/SKILL.md`

**What it does**:
1. Reads all files in `Needs_Action/`
2. For each task:
   - Reads the content
   - Consults `Company_Handbook.md` for rules
   - Determines action type and risk level
   - Creates a `Plan.md` with reasoning
   - Routes: auto-execute or approval required

### Plan.md Format

```markdown
---
id: 20260224-100000-plan
task_id: EMAIL_abc123_20260224.md
timestamp: 2026-02-24T10:00:00Z
status: draft
risk_level: high
requires_approval: true
---

## Task Understanding
**Source**: Gmail
**From**: client@example.com
**Subject**: Project Inquiry
**Type**: Business inquiry requiring response

## Reasoning Steps
1. Client is interested in AI Employee services
2. This is a qualified lead (CEO at startup)
3. Response should be professional and informative
4. Action: Send introductory email with service overview

## Proposed Actions
1. Compose email using email-composer skill
2. Use professional tone template
3. Include service overview and pricing
4. Route to approval (high risk: external communication)

## Risk Assessment
**Risk Level**: HIGH
**Reason**: External email communication
**Approval Required**: YES
**Company Handbook Rule**: Section 2.1 — All external emails require approval

## Next Steps
- Create approval file in Pending_Approval/Email/
- Wait for human approval before sending
```

### How to Invoke Plan Generation

In Claude Code:
```
/plan-generator
```

Or ask:
```
"Generate plans for all pending tasks"
```

---

## Agent Skills — All AI Functionality

Silver tier requires **all AI functionality as Agent Skills**. This means Claude doesn't have hardcoded behavior — everything is a skill.

### Skills Directory Structure

```
.claude/skills/
├── plan-generator/
│   └── SKILL.md          ← Generate reasoning plans
├── approval-router/
│   └── SKILL.md          ← Route actions by risk
├── email-composer/
│   └── SKILL.md          ← Write professional emails
├── linkedin-poster/
│   └── SKILL.md          ← Generate LinkedIn posts
├── task-processor/
│   └── SKILL.md          ← Process tasks from Needs_Action
├── file-classifier/
│   └── SKILL.md          ← Classify and sort files
├── skill-creator/
│   └── SKILL.md          ← Create new skills
├── fastapi/
│   └── SKILL.md          ← FastAPI development helper
├── docker-production/
│   └── SKILL.md          ← Docker deployment helper
└── test-to-vault-io/
    └── SKILL.md          ← Test vault I/O (Bronze)
```

### How Skills Work

Each skill is a `SKILL.md` file with:
1. **Purpose**: What the skill does
2. **Process**: Step-by-step instructions
3. **Templates**: Pre-built formats for output
4. **Rules**: Constraints and guidelines

**Example** (email-composer excerpt):
```markdown
# Email Composer Agent Skill

## Purpose
Compose professional emails using templates and tone guidelines.

## Process
1. Read task from Needs_Action/
2. Determine email type (reply, inquiry, follow-up)
3. Select appropriate template
4. Compose email with proper tone
5. Route to approval-router for risk assessment

## Templates
### Professional Tone
- Use for: Business partners, clients, vendors
- Style: Clear, respectful, action-oriented
- Sign-off: "Best regards" or "Sincerely"

### Friendly Tone
- Use for: People you know well
- Style: Warm, conversational
- Sign-off: "Best" or "Thanks"

## Rules
- NEVER send email directly — always route to approval
- Include original message context for replies
- Keep subject lines under 50 characters
```

---

## Scheduling — Automated Execution

Silver tier includes **scheduled execution** so the AI Employee works even when you're not there.

### Option 1: Cron (Linux/Mac)

**Template**: `scripts/scheduling/cron-template.txt`

```cron
# Process AI Employee tasks daily at 8:00 AM
0 8 * * * cd /path/to/ai-employee-sdd && uv run python scripts/scheduling/process-tasks.sh >> AI_Employee_Vault/Logs/scheduled.log 2>&1

# Process every 2 hours during business hours
0 9-17/2 * * 1-5 cd /path/to/ai-employee-sdd && uv run python scripts/scheduling/process-tasks.sh
```

**How to install**:
```bash
crontab -e
# Paste the cron lines
crontab -l  # Verify
```

### Option 2: Windows Task Scheduler

**Script**: `scripts/scheduling/process-tasks.ps1`

```powershell
# Process AI Employee tasks via Claude Code.
# Intended for Windows Task Scheduler.

$VAULT_PATH = "E:\humanoid-book\ai-employee-sdd\AI_Employee_Vault"
$LOG_FILE = "$VAULT_PATH\Logs\scheduled-$(Get-Date -Format 'yyyy-MM-dd').md"

# Count pending tasks
$PENDING = (Get-ChildItem "$VAULT_PATH\Needs_Action" -Filter *.md | Where-Object { $_.Name -ne '.gitkeep' }).Count

Write-Host "Found $PENDING pending tasks"

# Invoke Claude Code to process tasks
claude --print "Read all .md files in $VAULT_PATH\Needs_Action\. For each task:
1. Read Company_Handbook.md for rules.
2. Create a Plan.md in $VAULT_PATH\Plans/ with reasoning.
3. If action is high risk, create an ApprovalRequest.md in $VAULT_PATH\Pending_Approval/.
4. If action is low risk, execute and log to $LOG_FILE.
5. Move processed tasks to $VAULT_PATH\Done/."
```

**Template**: `scripts/scheduling/task-scheduler-template.xml`

```xml
<?xml version="1.0" encoding="UTF-16"?>
<Task version="1.2">
  <RegistrationInfo>
    <Description>Process AI Employee tasks daily at 8:00 AM</Description>
  </RegistrationInfo>
  <Triggers>
    <CalendarTrigger>
      <StartBoundary>2026-02-24T08:00:00</StartBoundary>
      <ScheduleByDay>
        <DaysInterval>1</DaysInterval>
      </ScheduleByDay>
    </CalendarTrigger>
  </Triggers>
  <Actions>
    <Exec>
      <Command>powershell.exe</Command>
      <Arguments>-ExecutionPolicy Bypass -File "E:\humanoid-book\ai-employee-sdd\scripts\scheduling\process-tasks.ps1"</Arguments>
    </Exec>
  </Actions>
</Task>
```

**How to install**:
```powershell
# Import the scheduled task
schtasks /Create /XML "scripts\scheduling\task-scheduler-template.xml" /TN "AI_Employee_Daily_Process"

# Verify
schtasks /Query /TN "AI_Employee_Daily_Process"

# Run manually for testing
schtasks /Run /TN "AI_Employee_Daily_Process"
```

### Option 3: Always-On Watchers + Orchestrator

For true 24/7 operation, run watchers and orchestrator as background services:

**Windows (PowerShell background job)**:
```powershell
# Start Gmail Watcher as background job
Start-Job -ScriptBlock {
    Set-Location "E:\humanoid-book\ai-employee-sdd"
    uv run python scripts\watchers\gmail_watcher.py AI_Employee_Vault
} -Name "GmailWatcher"

# Start Orchestrator as background job
Start-Job -ScriptBlock {
    Set-Location "E:\humanoid-book\ai-employee-sdd"
    uv run python scripts\orchestrator\orchestrator.py AI_Employee_Vault
} -Name "Orchestrator"

# Check status
Get-Job

# Stop jobs when done
Stop-Job -Name "GmailWatcher", "Orchestrator"
Remove-Job -Name "GmailWatcher", "Orchestrator"
```

---

## Setup: Step by Step

### Prerequisites

✅ **Complete Bronze tier first** (all tests passing)

### Step 1 — Install Additional Dependencies

Silver tier needs extra Python packages:

```powershell
cd E:\humanoid-book\ai-employee-sdd
uv add playwright
uv run playwright install chromium
```

**What this does**: Installs Playwright for browser automation (WhatsApp, LinkedIn watchers).

**Verify**:
```powershell
uv run python -c "import playwright; print('Playwright OK')"
```

### Step 2 — Build MCP Server

```powershell
cd mcp-server
npm install
npm run build
```

**Expected output**:
```
> email-mcp-server@1.0.0 build
> tsc

Build completed successfully.
```

**Verify**:
```powershell
dir build\index.js
```

### Step 3 — Configure Environment Variables

Edit `.env` and add:

```ini
# === Silver Tier Settings ===

# Gmail OAuth (for Gmail Watcher)
GMAIL_CLIENT_ID=your_client_id
GMAIL_CLIENT_SECRET=your_client_secret
GMAIL_REDIRECT_URI=http://localhost:8080/callback
GMAIL_TOKEN_PATH=./tokens/gmail_token.json

# LinkedIn OAuth (for LinkedIn Poster)
LINKEDIN_CLIENT_ID=your_client_id
LINKEDIN_CLIENT_SECRET=your_client_secret
LINKEDIN_REDIRECT_URI=http://localhost:8080/callback
LINKEDIN_TOKEN_PATH=./tokens/linkedin_token.json

# MCP Server
MCP_SERVER_PATH=E:\humanoid-book\ai-employee-sdd\mcp-server\build\email-mcp.js
MCP_MAX_RETRIES=3
MCP_BASE_DELAY_MS=1000

# Orchestrator
ORCHESTRATOR_RATE_LIMIT=10
LOG_REDACTION_LEVEL=full
LOG_MAX_SUBJECT_LENGTH=50

# WhatsApp (optional)
WHATSAPP_SESSION_PATH=./sessions/whatsapp
```

### Step 4 — Authenticate OAuth Apps

**Gmail**:
```powershell
uv run python scripts\watchers\auth_handler.py --service gmail
```

Follow the browser prompts to authenticate. Token saved to `tokens/gmail_token.json`.

**LinkedIn**:
```powershell
uv run python scripts\linkedin\auth.py
```

Follow the browser prompts. Token saved to `tokens/linkedin_token.json`.

### Step 5 — Create Business Goals File

```powershell
notepad AI_Employee_Vault\Business_Goals.md
```

Paste your business context (see template above).

### Step 6 — Start the Watchers

**Window 1 — Gmail Watcher**:
```powershell
uv run python scripts\watchers\gmail_watcher.py AI_Employee_Vault
```

**Window 2 — WhatsApp Watcher** (optional):
```powershell
uv run python scripts\watchers\whatsapp_watcher.py AI_Employee_Vault
```

**Window 3 — LinkedIn Watcher** (optional):
```powershell
uv run python scripts\watchers\linkedin_watcher.py AI_Employee_Vault
```

**Window 4 — Orchestrator**:
```powershell
uv run python scripts\orchestrator\orchestrator.py AI_Employee_Vault
```

Leave all windows running.

---

## How to Test Everything (End-to-End)

### Test 1: MCP Server Build
```powershell
cd mcp-server
npm run build
node build\email-mcp.js --help
```
✅ Pass if: No errors, help message displayed

### Test 2: Gmail Watcher
```powershell
# Start watcher (Window 1)
uv run python scripts\watchers\gmail_watcher.py AI_Employee_Vault

# Wait for poll interval (60s)
# Check for new task files
dir AI_Employee_Vault\Needs_Action\Cloud\*.md
```
✅ Pass if: Task files appear for new important emails

### Test 3: LinkedIn Poster
```powershell
# In Claude Code
/linkedin-poster

# Check for approval file
dir AI_Employee_Vault\Pending_Approval\LinkedIn\*.md
```
✅ Pass if: Approval file created with post content

### Test 4: Plan Generation
```powershell
# Ensure there's a task in Needs_Action/
# In Claude Code
/plan-generator

# Check for plan file
dir AI_Employee_Vault\Plans\*.md
```
✅ Pass if: Plan.md created with reasoning

### Test 5: Approval Workflow
```powershell
# 1. Create a test approval file
notepad AI_Employee_Vault\Pending_Approval\Email\TEST_APPROVAL.md
```

Paste:
```yaml
---
action_type: send_email
task_id: TEST_001
parameters:
  to: test@example.com
  subject: Test Email
  body: This is a test.
---

## Test Approval
```

```powershell
# 2. Move to Approved
mv AI_Employee_Vault\Pending_Approval\Email\TEST_APPROVAL.md AI_Employee_Vault\Approved\

# 3. Wait for orchestrator (5s)
timeout /t 5

# 4. Check result
dir AI_Employee_Vault\Done\*.md
type AI_Employee_Vault\Logs\*.md
```
✅ Pass if: File moved to Done/, log entry created

### Test 6: Orchestrator Execution (Dry Run)
```powershell
# Start in dry-run mode
uv run python scripts\orchestrator\orchestrator.py AI_Employee_Vault --dry-run

# Move approval file to Approved/
# Check logs — should say "DRY RUN"
type AI_Employee_Vault\Logs\orchestrator.log
```
✅ Pass if: Logs show "DRY RUN" instead of actual execution

### Test 7: Agent Skills
```powershell
# In Claude Code, test each skill
/task-processor
/file-classifier
/email-composer
/approval-router
```
✅ Pass if: Each skill executes without errors

### Test 8: Scheduling (Manual Trigger)
```powershell
# Run scheduled task script manually
.\scripts\scheduling\process-tasks.ps1

# Check logs
type AI_Employee_Vault\Logs\scheduled-*.md
```
✅ Pass if: Tasks processed, log updated

---

## Silver Tier Compliance Matrix

| #   | Requirement                     | Status | How to Verify                                                     |
| --- | ------------------------------- | ------ | ----------------------------------------------------------------- |
| 1   | All Bronze requirements         | ✅      | Bronze tests passing                                              |
| 2   | Two or more Watcher scripts     | ✅      | 4 watchers: Gmail, WhatsApp, LinkedIn, Filesystem                 |
| 3   | Auto-post on LinkedIn           | ✅      | LinkedIn Poster skill + API client                                |
| 4   | Claude reasoning loop (Plan.md) | ✅      | Plan Generator skill creates Plan.md files                        |
| 5   | One working MCP server          | ✅      | Email MCP with 5 tools                                            |
| 6   | Human-in-the-loop approval      | ✅      | Approval workflow with /Pending_Approval/, /Approved/, /Rejected/ |
| 7   | Basic scheduling                | ✅      | Cron + PowerShell + Task Scheduler templates                      |
| 8   | All AI as Agent Skills          | ✅      | 10 skills in `.claude/skills/`                                    |

**Silver Status: 100% Complete ✅**

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `ModuleNotFoundError: playwright` | Playwright not installed | `uv add playwright` + `playwright install chromium` |
| `Gmail API error: invalid_grant` | Token expired | Re-run `auth_handler.py --service gmail` |
| `MCP server not found` | Wrong path in `.env` | Update `MCP_SERVER_PATH` in `.env` |
| `LinkedIn API error: unauthorized` | Token expired | Re-run LinkedIn auth |
| Orchestrator not processing approvals | Not running | Start orchestrator in separate window |
| Approval file not executed | Missing frontmatter | Ensure YAML frontmatter is valid |
| Rate limit exceeded | Too many actions | Wait 60s or increase `ORCHESTRATOR_RATE_LIMIT` |
| `npm run build` fails | TypeScript error | Run `npm install` first |

---

## File Reference

| File | What It Does |
|------|-------------|
| `scripts/watchers/gmail_watcher.py` | Polls Gmail for important emails |
| `scripts/watchers/whatsapp_watcher.py` | Monitors WhatsApp Web |
| `scripts/watchers/linkedin_watcher.py` | Monitors LinkedIn Web |
| `scripts/watchers/filesystem_watcher.py` | Watches file drops |
| `scripts/watchers/auth_handler.py` | Handles OAuth authentication |
| `scripts/orchestrator/orchestrator.py` | Executes approved actions |
| `scripts/orchestrator/action_executor.py` | MCP client wrapper |
| `scripts/linkedin/client.py` | LinkedIn API client |
| `scripts/linkedin/auth.py` | LinkedIn OAuth flow |
| `mcp-server/src/email-mcp.ts` | Email MCP server (Node.js) |
| `mcp-server/build/index.js` | Compiled MCP server |
| `scripts/scheduling/process-tasks.ps1` | Windows scheduled task script |
| `scripts/scheduling/process-tasks.sh` | Linux/Mac cron script |
| `scripts/scheduling/task-scheduler-template.xml` | Windows Task Scheduler template |
| `.claude/skills/*/SKILL.md` | Agent skills (10 total) |
| `AI_Employee_Vault/Business_Goals.md` | Your business context |
| `AI_Employee_Vault/Company_Handbook.md` | AI rules and permissions |
| `AI_Employee_Vault/Dashboard.md` | Live status |
| `.env` | Configuration and secrets |

---

## Security Notes

### Secrets Management

**NEVER commit `.env` to git**. It contains:
- OAuth client secrets
- SMTP passwords
- API tokens

The `.gitignore` file should include:
```
.env
tokens/
sessions/
*.log
```

### OAuth Security

- Tokens stored in `tokens/` folder (not in git)
- Refresh tokens automatically
- Rotate credentials monthly
- Use separate test credentials for development

### Privacy Redaction

Logs automatically redact:
- Email addresses: `user@example.com` → `u***@e***.com`
- Subjects: Truncated to 50 chars
- Body content: Only metadata (char count, word count)

Configure in `.env`:
```ini
LOG_REDACTION_LEVEL=full  # Options: none, partial, full
LOG_MAX_SUBJECT_LENGTH=50
```

---

## Next Steps: Gold Tier

After Silver is complete, consider Gold tier additions:
- **WhatsApp MCP server** for sending messages
- **Twitter/X integration** for posting
- **Facebook integration** for posting
- **Weekly Business Audit** with CEO Briefing
- **Error recovery** and graceful degradation
- **Comprehensive audit logging**
- **Ralph Wiggum loop** for autonomous multi-step tasks

---

## Silver Tier Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         SILVER TIER ARCHITECTURE                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PERCEPTION LAYER (Watchers)                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐   │
│  │ Gmail        │  │ WhatsApp     │  │ LinkedIn     │  │ Filesystem │   │
│  │ Watcher      │  │ Watcher      │  │ Watcher      │  │ Watcher    │   │
│  │ (OAuth2)     │  │ (Playwright) │  │ (Playwright) │  │ (watchdog) │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └─────┬──────┘   │
│         │                 │                 │                │          │
│         └─────────────────┴────────┬────────┴────────────────┘          │
│                                   │                                     │
│                          Creates .md files in                           │
│                          /Needs_Action/{Cloud,Local}/                   │
│                                   │                                     │
│                                   ▼                                     │
│  REASONING LAYER (Agent Skills)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Claude Code + 10 Agent Skills                                  │   │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐   │   │
│  │  │ plan-generator  │  │ approval-router │  │ email-composer │   │   │
│  │  │ task-processor  │  │ file-classifier │  │ linkedin-poster│   │   │
│  │  └─────────────────┘  └─────────────────┘  └────────────────┘   │   │
│  │                                                                 │   │
│  │  Reads: Company_Handbook.md, Business_Goals.md                  │   │
│  │  Creates: Plan.md files with reasoning                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                   │                                    │
│              ┌────────────────────┴────────────────────┐               │
│              │                                         │               │
│              ▼                                         ▼               │
│    ┌─────────────────┐                       ┌─────────────────┐      │
│    │ LOW RISK        │                       │ HIGH RISK       │      │
│    │ Auto-execute    │                       │ Needs Approval  │      │
│    │ - Log result    │                       │ - Create file   │      │
│    │ - Move to Done/ │                       │ - Wait for you  │      │
│    └─────────────────┘                       │   in            │      │
│                                              │   Pending_      │      │
│                                              │   Approval/     │      │
│                                              └────────┬────────┘      │
│                                                       │               │
│                                                       │ You move to   │
│                                                       │ /Approved/    │
│                                                       ▼               │
│  ACTION LAYER (Execution)                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Orchestrator (watches /Approved/)                              │   │
│  │  - Parses approval files                                        │   │
│  │  - Rate limiting (10/min)                                       │   │
│  │  - Retry logic (exponential backoff)                            │   │
│  │  - Privacy-safe logging                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│         │                    │                    │                   │
│         ▼                    ▼                    ▼                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐             │
│  │ Email MCP    │    │ LinkedIn API │    │ WhatsApp MCP │             │
│  │ Server       │    │ Client       │    │ (Gold)       │             │
│  │ (Node.js)    │    │ (Python)     │    │              │             │
│  └──────────────┘    └──────────────┘    └──────────────┘             │
│                                                                       │
│  SCHEDULING LAYER                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                 │
│  │ Cron (Linux) │  │ Task         │  │ Background   │                 │
│  │              │  │ Scheduler    │  │ Jobs         │                 │
│  │              │  │ (Windows)    │  │              │                 │
│  └──────────────┘  └──────────────┘  └──────────────┘                 │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
```

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-24  
**Tier Status**: Silver Complete ✅
