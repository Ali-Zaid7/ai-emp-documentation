# Bronze Tier — Complete Guide

> **Who this is for**: Someone with zero knowledge of the project.
> This document explains everything built in Bronze tier: what it is, why it exists, how to set it up, and how to test it.

---

## What Is the "Bronze Tier"?

This project builds a **Personal AI Employee** — a system where Claude (AI) reads your emails and files, figures out what needs to be done, and either does it automatically or asks for your approval first.

**Bronze Tier** is the foundation. It means:
- A folder system (called a "Vault") is set up and working
- A script watches a folder for new files and creates tasks automatically
- Claude can read and write to the vault
- A dashboard tracks everything that happens
- No secrets are hardcoded (they live in a `.env` file)

Think of Bronze as: **"The building exists and the lights are on."**

---

## The Vault — What It Is

The **Vault** is a folder called `AI_Employee_Vault` in the project. It is the brain/inbox/archive of the AI Employee. Every piece of work flows through it.

### Vault Folder Structure

```
AI_Employee_Vault/
├── Inbox/                  ← Raw files that arrive (legacy entry point)
├── Needs_Action/           ← Tasks waiting for Claude to process
│   ├── Cloud/              ← Tasks from email/cloud sources
│   └── Local/              ← Tasks from local file drops
├── Done/                   ← Finished tasks (archived here)
├── Plans/                  ← AI reasoning documents (created by Claude)
│   ├── Cloud/
│   └── Local/
├── Pending_Approval/       ← Actions waiting for YOUR approval
│   ├── Cloud/
│   └── Local/
├── Approved/               ← You approved it → system executes it
├── Rejected/               ← You rejected it → nothing happens
├── Logs/                   ← Audit trail of every action
├── Quarantine/             ← Bad/broken files go here
├── Failed/                 ← Actions that failed after approval
├── Dashboard.md            ← Live status of everything
└── Company_Handbook.md     ← Rules Claude must follow
```

**Plain English**:
- Drop a file somewhere → it ends up in `Needs_Action/`
- Claude reads it → creates a plan → either acts or asks you
- You decide: approve or reject
- Everything gets logged

---

## The Two Key Files in the Vault

### `Dashboard.md`
A live status file. Every time Claude processes a task, it updates this file. You can open it in any text editor or Obsidian to see what's happening.

It contains:
- Counts of tasks in each folder
- Recent activity log (what Claude did and when)
- System status (which watchers are running)

### `Company_Handbook.md`
The rules Claude must follow. This is how you control what the AI is allowed to do automatically vs. what requires your approval.

Key rule: **Default-Deny** — if Claude doesn't recognize an action type, it asks for approval. It never acts on unknown actions automatically.

| What Claude Does | Risk | Needs Your Approval? |
|------------------|------|---------------------|
| Summarize content | Low | NO — automatic |
| Update Dashboard | Low | NO — automatic |
| Create a plan | Low | NO — automatic |
| Draft an email | Medium | NO — automatic (draft only) |
| **Send an email** | **High** | **YES — always** |
| **Post to social media** | **High** | **YES — always** |
| **Call external API** | **High** | **YES — always** |
| Anything unknown | High | YES — always |

---

## Setup: Step by Step

### Step 1 — Install Python Dependencies

Open PowerShell in the project folder:

```powershell
cd E:\humanoid-book\ai-employee-sdd
uv add -r requirements.txt
```

**What this does**: Installs all the Python libraries the scripts need. The main ones are:
- `watchdog` — watches folders for new files
- `python-dotenv` — reads your `.env` config file
- `PyYAML` — reads/writes the YAML frontmatter in .md files

**How to verify it worked**:
```powershell
uv run python -c "import watchdog, dotenv, yaml; print('All dependencies OK')"
```
Expected output: `All dependencies OK`

---

### Step 2 — Create the `.env` File

```powershell
copy config\.env.example .env
```

**What this does**: Creates a configuration file called `.env`. This is where your settings and secrets live. The AI reads settings from here instead of having them hardcoded in the code (which would be a security risk).

Open it in Notepad:
```powershell
notepad .env
```

The most important lines you need to set:
```ini
SMTP_USER=yourname@gmail.com
SMTP_PASS=your-app-password-here
DEFAULT_FROM_EMAIL=Your Name <yourname@gmail.com>
```

Leave everything else as-is for now. The default values work for Bronze.

---

### Step 3 — Create the Vault Structure

```powershell
uv run python scripts\setup_vault.py
```

**What this does**: Creates all the folders in `AI_Employee_Vault/` plus two files:
- `Dashboard.md` — starts blank/zeroed
- `Company_Handbook.md` — pre-filled with the rules Claude must follow

**Expected output**:
```
Vault path: E:\humanoid-book\ai-employee-sdd\AI_Employee_Vault

--- Directories ---
  EXISTS   AI_Employee_Vault/
  EXISTS   Inbox/
  EXISTS   Needs_Action/
  ... (all folders)

--- Template Files ---
  SKIP  Dashboard.md (exists, use --force to overwrite)
  SKIP  Company_Handbook.md (exists, use --force to overwrite)

--- Summary ---
  Directories: 0 created, 17 existing
  Files: 0 created/updated
  Vault ready: E:\humanoid-book\ai-employee-sdd\AI_Employee_Vault
```

If you want to reset the vault files to defaults:
```powershell
uv run python scripts\setup_vault.py --force
```

---

## The Filesystem Watcher — What It Does

**File**: `scripts/watchers/filesystem_watcher.py`

**Plain English**: This script watches a folder called `drop/` (you can change this). When you put ANY file into `drop/`, the watcher automatically:
1. Detects the new file
2. Creates a task file (`.md` format) in `AI_Employee_Vault/Needs_Action/`
3. The task file has a timestamp, source info, and the content of your file

This means: **you drop a file → Claude gets a task**. No manual steps needed.

### How to Start the Watcher

You need **two terminal windows**.

**Window 1 — Start the watcher** (keep this running):
```powershell
cd E:\humanoid-book\ai-employee-sdd
uv run python scripts\watchers\filesystem_watcher.py AI_Employee_Vault drop
```

It will print:
```
Watching drop for vault AI_Employee_Vault (poll interval: 30s)
```

Leave this running in the background.

**Window 2 — Drop a test file**:
```powershell
cd E:\humanoid-book\ai-employee-sdd
"Test task: please check my emails" | Out-File drop\test.txt
```

**What "Out-File" means**: This command creates a text file called `test.txt` inside the `drop/` folder, with the content "Test task: please check my emails".

**Window 2 — Check the result** (wait 5 seconds first):
```powershell
timeout /t 5
dir AI_Employee_Vault\Needs_Action\*.md
```

**What `timeout /t 5` means**: Wait 5 seconds before running the next command. This gives the watcher time to detect the file.

**Expected output**:
```
Directory of E:\humanoid-book\ai-employee-sdd\AI_Employee_Vault\Needs_Action

02/23/2026  04:18 PM    158    20260223-161842-task.md
               1 File(s)            158 bytes
```

A `.md` file appeared! That means the watcher worked.

**See what's inside the task file**:
```powershell
type AI_Employee_Vault\Needs_Action\20260223-161842-task.md
```

It will look like:
```yaml
---
id: FILE_20260223_161842_abc123
source: filesystem
timestamp: 2026-02-23T16:18:42
status: pending
---

New file: drop\test.txt
```

**What the YAML frontmatter means** (the part between `---`):
- `id` — unique identifier for this task
- `source` — where it came from (filesystem, gmail, etc.)
- `timestamp` — when it was detected
- `status: pending` — means Claude hasn't processed it yet

---

## The 4 AI Skills (What Claude Can Do)

Skills are instructions for Claude. When you invoke a skill, Claude reads the instructions and follows them step by step.

### Skill 1: `task-processor`
**What it does**: Processes all files in `Needs_Action/` one by one.

For each file it:
1. Reads the task content
2. Creates a summary and action plan
3. Updates `Dashboard.md` with what it did
4. Moves the file to `Done/`

**How to invoke it**: In Claude Code, type `/task-processor` or ask Claude: *"Process tasks from Needs_Action"*

**Expected output from Claude**:
```
## Processed: 20260223-161842-task.md
Summary: File drop notification — "Test task: please check my emails"
Action Plan: No external action needed. Logging and archiving.
Status: Moved to Done/
```

---

### Skill 2: `test-to-vault-io`
**What it does**: Tests that Claude can actually read from and write to the vault. This is the Bronze Tier proof that the system works.

It:
1. Reads the most recent file in `Needs_Action/`
2. Summarizes it
3. Writes the summary to `Dashboard.md`
4. Moves the file to `Done/`

**How to invoke it**: In Claude Code, type `/test-to-vault-io`

**Why this exists**: Bronze Tier requires proof that Claude can do vault I/O. This skill is that proof.

---

### Skill 3: `file-classifier`
**What it does**: Looks at a file and decides where to put it based on content.

| If the file contains... | It gets moved to... |
|------------------------|---------------------|
| "invoice", amounts, "payment due" | `/Invoices/` |
| "order confirmation", transaction ID | `/Receipts/` |
| "agreement", "terms", signatures | `/Contracts/` |
| Guides, manuals, documentation | `/Reference/` |
| Old items | `/Archive/` |

**How to invoke it**: In Claude Code, ask: *"Classify the files in my Inbox"*

---

### Skill 4: `email-composer`
**What it does**: Writes professional emails using templates.

It supports three tones:
- **Formal** — for new contacts, complaints, legal matters
- **Professional** — for business partners, vendors, clients
- **Friendly** — for people you know

Templates built in: Invoice Request, Follow-up, Acknowledgment

**Important**: After composing an email, it routes through `approval-router` — you always approve before anything gets sent.

**How to invoke it**: Ask Claude: *"Write a follow-up email to John about the invoice from last week"*

---

## How to Test Everything (End-to-End)

This is the full Bronze Tier test. Follow these steps in order:

### Test 1: Vault Setup
```powershell
uv run python scripts\setup_vault.py
```
✅ Pass if: All folders show `EXISTS`, no errors

### Test 2: Dependencies
```powershell
uv run python -c "import watchdog, dotenv, yaml; print('OK')"
```
✅ Pass if: Prints `OK`

### Test 3: Filesystem Watcher
```powershell
# Window 1: Start watcher
uv run python scripts\watchers\filesystem_watcher.py AI_Employee_Vault drop

# Window 2: Drop a file
"My test task" | Out-File drop\test.txt

# Window 2: Check result
timeout /t 5
dir AI_Employee_Vault\Needs_Action\*.md
```
✅ Pass if: A `.md` file appears in `Needs_Action/`

### Test 4: Claude Vault I/O (inside Claude Code)
```
/test-to-vault-io
```
✅ Pass if: Claude reads from `Needs_Action/`, writes to `Dashboard.md`, moves file to `Done/`

### Test 5: Dashboard Updated
```powershell
type AI_Employee_Vault\Dashboard.md
```
✅ Pass if: Shows recent activity entry from the test above

### Test 6: File in Done
```powershell
dir AI_Employee_Vault\Done\*.md
```
✅ Pass if: The task file was moved here after processing

---

## Bronze Tier Compliance Matrix

| # | Requirement | Status | How to Verify |
|---|-------------|--------|---------------|
| 1 | Vault structure (all folders exist) | ✅ PASS | `uv run python scripts\setup_vault.py` |
| 2 | Watcher triggers on new files | ✅ PASS | Drop file in `drop/`, check `Needs_Action/` |
| 3 | Claude can read/write vault | ✅ PASS | Run `/test-to-vault-io` skill |
| 4 | Dashboard updates on activity | ✅ PASS | Check `Dashboard.md` after processing |
| 5 | Task processing (Needs_Action → Done) | ✅ PASS | Run `/task-processor` skill |
| 6 | End-to-end workflow works | ✅ PASS | Follow Test 1-6 above |
| 7 | No secrets hardcoded (uses `.env`) | ✅ PASS | Check `.env` exists, not in git |

**Bronze Status: 100% Complete ✅**

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `ModuleNotFoundError: No module named 'watchdog'` | Dependencies not installed | `uv add -r requirements.txt` |
| `'Start-Sleep' is not recognized` | You're in CMD not PowerShell | Use `timeout /t 5` instead |
| `mkdir drop` — "already exists" error | Folder already there | Ignore it, it's fine |
| No `.md` file in `Needs_Action/` after drop | Watcher not running | Start watcher in Window 1 first |
| `python` not found | Use `uv run python` instead | `uv run python scripts\watchers\...` |

---

## File Reference

| File | What It Does |
|------|-------------|
| `scripts/setup_vault.py` | Creates all vault folders and template files |
| `scripts/watchers/filesystem_watcher.py` | Watches `drop/` folder and creates tasks |
| `config/.env.example` | Template for your `.env` config file |
| `.env` | YOUR config (not in git, contains your secrets) |
| `requirements.txt` | List of Python packages to install |
| `AI_Employee_Vault/Dashboard.md` | Live status dashboard |
| `AI_Employee_Vault/Company_Handbook.md` | Rules Claude must follow |
| `.claude/skills/task-processor/SKILL.md` | Skill: process tasks |
| `.claude/skills/test-to-vault-io/SKILL.md` | Skill: test vault read/write |
| `.claude/skills/file-classifier/SKILL.md` | Skill: auto-sort files |
| `.claude/skills/email-composer/SKILL.md` | Skill: write professional emails |
