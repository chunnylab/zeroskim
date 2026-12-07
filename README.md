# zeroskim

![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![Node.js 18+](https://img.shields.io/badge/node-18%2B-brightgreen.svg)
![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)
![Category: AI Agents](https://img.shields.io/badge/Category-AI_Agents-purple.svg)

Stop AI agents from skimming skill files. zeroskim forces full reads, caches context per session, and hard-blocks execution if an agent tries to skip a required read or workflow step.

> zeroskim = Zero Tolerance for Skimming.

---

## Status: development stopped (October 6, 2026)

I stopped developing zeroskim. The project already does its real job: I run the two standalone scripts (`zeroskim.py` and `zeroskim_gate.py`) as hard gates and validation in my own AI agent workflows. `require_zeroskim` verifies the agent read the skill file within the time window; `require_step_done` verifies a required step actually appears in today's agent log. That is the whole project now.

The pip and npm packages stay at v2.0.0, the final release. I will fix a bug only when it breaks my own runs. No new features, no roadmap.

---

## Table of Contents

- [Status](#status-development-stopped-october-6-2026)
- [The Problem](#the-problem)
- [The Solution: 3-Layer Protection](#the-solution-3-layer-protection)
- [Architecture and How It Works](#architecture-and-how-it-works)
- [Installation](#installation)
- [One-Prompt Install for AI Agents](#one-prompt-install-for-ai-agents)
- [Quick Start and Usage](#quick-start-and-usage)
- [Safety and Auto-Maintenance](#safety-and-auto-maintenance)
- [zeroskim (ภาษาไทย)](#zeroskim-ภาษาไทย)

---

## The Problem

AI agents using skill-based architectures (OpenClaw, Claude, GPT, etc.) hit the same four failure modes whenever a new session starts:

| Failure mode | What goes wrong |
| :--- | :--- |
| Skip reading entirely | Misses required directives, causing invalid parameters, skipped steps, and broken workflows. |
| Read everything repeatedly | Burns thousands of tokens re-reading files that have not changed. |
| Partial reads (skimming) | Causes unpredictable failures from incomplete context. |
| Fake memory (hallucination) | The agent claims it remembers rules even after its session memory was cleared. |

Once a workspace grows to dozens of skills with long manuals, both token burn and failure rates climb fast.

## The Solution: 3-Layer Protection

### Layer 1: Soft Gate (Agent Discipline)

zeroskim sits as a session-aware cache between your agent and its skill files. On the first read, it outputs the full file content and records a SHA256 fingerprint. When the file has not changed, it outputs a 5-line metadata summary (~97% fewer tokens). Each session ID gets its own cache file, which stops agents from claiming stale memory after a chat reset.

### Layer 2: Hard Gate for File Reads (Script Enforcement)

If the agent tries to skim or skip zeroskim, the skill script blocks execution immediately:

```text
ZEROSKIM BLOCK: Skill not found in read-cache. Run zeroskim first.
 -> Run: npx zeroskim send-recording-line
```

### Layer 3: Hard Gate for Step Completion (`require_step_done`)

Even after reading `SKILL.md`, agents sometimes skip required workflow steps (such as reading comments before posting). `require_step_done` verifies that a step was actually performed by checking if the step name appears in today's agent log:

```python
from zeroskim_gate import require_zeroskim, require_step_done

# Layer 1+2: File read gate
require_zeroskim("my-skill")

# Layer 3: Step completion gate
require_step_done("my-skill", "read-comments")
```

```text
Step OK: 'read-comments' found in 2026-05-22.md
```

It auto-discovers the skill's log file with no extra config, reads today's log, and searches for the step name (matching hyphen, underscore, or space variants). If found, execution continues; if missing, the script blocks with a fix message:

```text
STEP BLOCK: Step 'read-comments' not found in today's logs (2026-05-22).
   Skill: my-skill
   Required step: read-comments
   Fix: Complete 'read-comments' and log it, then try again.
```

## Architecture and How It Works

zeroskim runs a 3-step hash-based read gate:

```text
┌─────────────────────────────────────┐
│  zeroskim <skill_name>              │
└─────────────┬───────────────────────┘
              ▼
┌─────────────────────────┐
│ 1. Find SKILL.md        │ -> Searches in workspace & app skills
└─────────────┬───────────┘    (Supports - and _ naming conventions)
              ▼
┌─────────────────────────┐
│ 2. Compute SHA256 Hash  │ -> Chunked read (8192 bytes), low memory
└─────────────┬───────────┘
              ▼
┌─────────────────────────┐
│ 3. Compare State        │ -> Loads session-specific state file
└─────────────┬───────────┘
              │
     ┌────────┴────────┐
  Unchanged         Fresh / Changed
     │                    │
     ▼                    ▼
┌──────────┐    ┌──────────────────┐
│ OUTPUT:  │    │ OUTPUT:          │
│ 5 Lines  │    │ Full Content     │
│ of Meta  │    │ + Update Hash    │
└──────────┘    └──────────────────┘
```

### 3 Reading States (Token Management)

zeroskim cuts token usage by sending full content only when the agent actually needs it:

| State | Condition | Output | Token Usage |
| :--- | :--- | :--- | :--- |
| FIRST READ | Never read in this session | Full Content | High (necessary) |
| ⚠️ CHANGED | Read before, but file hash changed | Full Content | High (necessary) |
| ✅ UNCHANGED | Read before, hash matched | Metadata only (5 lines) | Minimal |

### State Management

Read history is stored in `.zeroskim-state.json`, with one state file per session to isolate context windows:

```json
{
  "send-lesson-line": {
    "hash": "a3f2b8c8d9e...",
    "last_read": "2026-05-11T13:30:00",
    "path": "/home/node/.openclaw/workspace/skills/send-lesson-line/SKILL.md",
    "lines": 245
  }
}
```

State files are session-specific (for example, `.zeroskim-state-session-abc123.json`). When a new session starts, its cache is empty, forcing a fresh first read so context never bleeds across conversations.

## Installation

zeroskim can be installed as a package or downloaded as standalone scripts.

### Option A: Install as Package (Recommended)

Python (PyPI):

```bash
pip install zeroskim
```

```python
from zeroskim import zeroskim, require_zeroskim

zs = zeroskim(workspace_dir="/path/to/workspace")
result = zs.read("my-skill", session_id="abc123")

# Enforce the 15-Minute Rule in your skill scripts
# (pass the same workspace_dir you used for read())
require_zeroskim("my-skill", workspace_dir="/path/to/workspace")
```

Node.js (npm):

```bash
npm install zeroskim
```

```javascript
const { zeroskim, requirezeroskim } = require('zeroskim');

const zs = new zeroskim({ workspaceDir: '/path/to/workspace' });
const result = zs.read('my-skill', { sessionId: 'abc123' });

// Enforce the 15-Minute Rule in your skill scripts
// (pass the same workspaceDir you used for read())
requirezeroskim('my-skill', { workspaceDir: '/path/to/workspace' });
```

Full API documentation: [`PACKAGE.md`](./PACKAGE.md)

### Option B: Standalone Script (Direct Download)

If you prefer not to use package managers, download the two core scripts into your workspace with `curl`:

```bash
# Download the main script and the gate enforcement
curl -O https://raw.githubusercontent.com/chunnytechmate/zeroskim/main/zeroskim.py
curl -O https://raw.githubusercontent.com/chunnytechmate/zeroskim/main/zeroskim_gate.py
```

Then import the gate directly into your skill scripts:

```python
import sys, os
sys.path.insert(0, os.environ.get("OPENCLAW_SCRIPTS_DIR", "/your/path"))
from zeroskim_gate import require_zeroskim

require_zeroskim("your-skill-name", session_id=os.environ.get("OPENCLAW_SESSION_ID"))
```

### Option C: Docker Environments

When your AI agent runs inside a Docker container, configure zeroskim with environment variables and mounted volumes.

1. Set environment variables in your `Dockerfile` or `docker-compose.yml`:

```yaml
environment:
  - OPENCLAW_STATE_DIR=/app/workspace   # Where .zeroskim-state.json lives
  - OPENCLAW_SCRIPTS_DIR=/app/scripts   # Where zeroskim_gate.py lives
  # Optional: widen the gate window per skill (minutes). Default is 15.
  # Skill "my-skill" -> ZEROSKIM_MAX_AGE_MY_SKILL=60
  - ZEROSKIM_MAX_AGE_MY_SKILL=60
```

2. Mount your workspace and scripts so zeroskim can read `SKILL.md` files and keep its cache across container restarts:

```yaml
volumes:
  - ./local_workspace:/app/workspace
  - ./local_scripts:/app/scripts
```

## One-Prompt Install for AI Agents

Copy this snippet into your `AGENTS.md` or system prompt to enforce the rules:

```markdown
## zeroskim: Anti-Skimming Skill Read System

You MUST follow these rules. No exceptions. Skimming breaks workflows.

### Rule 1: Always use zeroskim before using any skill
Before executing ANY skill, run:
  zeroskim <skill_name> [--session <id>]

- NEVER read SKILL.md directly using standard read tools. Always route through zeroskim.
- If the output includes full content, read it completely before proceeding.
- If the output says UNCHANGED, you already have the required context in this session.

### Rule 2: The 15-Minute Enforcement
You must have called zeroskim within the last 15 minutes to run a skill. If you wait too long, the script will BLOCK you. Re-run zeroskim to refresh your context.

### Rule 3: No Shortcuts
Skill scripts will hard-block execution if Rule 1 and Rule 2 are not met. No shortcuts. Run zeroskim first.

### Rule 4: Complete Every Step
If your skill has a workflow with required steps (e.g., read comments before posting), use `require_step_done` to verify each step was actually performed:
  require_step_done("skill-name", "step-name")

- This checks today's agent log for evidence that the step was completed.
- If the step is not found, execution is blocked until the step is done.
- No skipping steps. Complete them in order.
```

## Quick Start and Usage

Command line usage (Python / Node CLI):

```bash
# Read a skill (auto-detects if content has changed)
zeroskim <skill_name>

# Force a full re-read regardless of cache
zeroskim <skill_name> --force

# Session-aware cache (prevents hallucination after chat clear)
zeroskim <skill_name> --session <session_id>

# List all discovered skills and their read status
zeroskim --list
```

Example output:

```text
$ zeroskim music-class-summarizer
UNCHANGED: already read (219 lines)
Path: /skills/music-class-summarizer/SKILL.md
Last read: 2026-05-08T12:45:11
Hash: f74e5050ca0cbc8a...
Action: ALREADY IN CONTEXT. Proceed with task.
```

Step completion gate (Layer 3):

```python
# Python (in your skill script)
from zeroskim_gate import require_step_done

# Verify a workflow step was actually performed
require_step_done("my-skill", "read-comments")
# Step OK: 'read-comments' found in 2026-05-22.md

require_step_done("my-skill", "fetch-data")
# STEP BLOCK: Step 'fetch-data' not found in today's logs
```

```javascript
// Node.js (in your skill script)
const { requireStepDone } = require('zeroskim');

requireStepDone('my-skill', 'read-comments');
// Step OK: 'read-comments' found in 2026-05-22.md
```

## Safety and Auto-Maintenance

zeroskim is built for unattended agent workflows that run for days or weeks:

### Atomic Writes

State files are saved using `tempfile.mkstemp()` followed by `os.replace()`. If the process crashes mid-write (OOM kill, signal, or power loss), the state file is never left half-written: you get either the previous complete file or the new one.

### Session-Aware Isolation

Context is bound to session IDs (`.zeroskim-state-session-xyz789.json`). Starting a new chat session starts with an empty cache, preventing agents from claiming they remember rules from an earlier conversation.

### Auto Garbage Collection (GC)

Every run calls `gc_stale_session_states(max_age_days=7)` to prune session state files older than 7 days, keeping the workspace clean even with hundreds of sessions.

### Path Traversal Protection

Session IDs are sanitized to `[a-zA-Z0-9_-]` only. Any other character is stripped so a session ID cannot write outside the state directory.

## License

MIT

---

# zeroskim (ภาษาไทย)

ระบบป้องกัน AI Agent อ่านไฟล์กฎ (`SKILL.md`) แบบลวกๆ (Skimming) บังคับให้อ่านให้ครบก่อนเริ่มงาน และบล็อกการทำงานทันทีถ้าข้ามขั้นตอนที่กำหนด

## สถานะ: หยุดพัฒนาแล้ว (October 6, 2026)

ผมหยุดพัฒนา zeroskim แล้ว ตัวโปรเจคทำงานตามหน้าที่จริงของมันครบแล้ว: ผมใช้สองสคริปต์ `zeroskim.py` กับ `zeroskim_gate.py` เป็น Gate (hard gate) และตัว validate ในงาน AI agent ของผมเอง `require_zeroskim` ตรวจว่า agent อ่านไฟล์ skill มาภายในกรอบเวลาที่กำหนด ส่วน `require_step_done` ตรวจว่า step ที่บังคับมีร่องรอยอยู่ใน agent log ของวันนี้จริง

Package บน pip และ npm คงอยู่ที่ v2.0.0 ซึ่งเป็น release สุดท้าย ถ้ามี bug ที่กระทบการใช้งานของผมเองผมจะแก้ แต่ไม่มี feature ใหม่และไม่มี roadmap

## ปัญหา

AI agent ที่ใช้ไฟล์ skill มักเจอปัญหาเดิม 4 ข้อทุกครั้งที่เปิด Session ใหม่:

| ปัญหา | ผลกระทบ |
| :--- | :--- |
| ข้ามการอ่านไปเลย | พลาดรายละเอียดสำคัญ ใส่ parameter ผิด หรือข้ามขั้นตอนการทำงาน |
| อ่านทุกอย่างซ้ำไปซ้ำมา | เสีย Token จำนวนมากกับไฟล์ที่ไม่ได้เปลี่ยน |
| อ่านลวกๆ (Skim) | เกิด error แบบหาสาเหตุยากเพราะได้ context ไม่ครบ |
| แกล้งจำได้ (Hallucination) | AI อ้างว่าจำกฎได้ทั้งที่เพิ่งล้างความจำไป |

## วิธีแก้: ระบบป้องกัน 3 ชั้น

### ชั้นที่ 1: Soft Gate (สร้างวินัย)

zeroskim ทำหน้าที่เป็น cache แยกตาม session รันครั้งแรกจะพิมพ์เนื้อหาเต็มและบันทึก SHA256 hash ถ้ารันซ้ำและไฟล์ไม่เปลี่ยนจะพิมพ์แค่สรุป 5 บรรทัด (ประหยัด Token ได้ ~97%) และแยก state ตาม session เพื่อไม่ให้สับสนระหว่างแชทเก่ากับแชทใหม่

### ชั้นที่ 2: Hard Gate สำหรับการอ่านไฟล์ (บล็อกในระดับโค้ด)

ติด `require_zeroskim` ไว้ในทุก Skill Script ถ้า AI ไม่ได้รัน zeroskim ภายใน 15 นาทีล่าสุด สคริปต์จะบล็อกการทำงานทันที ไม่มีทางลัดให้ข้าม Gate นี้ได้

### ชั้นที่ 3: Hard Gate สำหรับการทำ Step (`require_step_done`)

แม้อ่าน `SKILL.md` แล้ว AI ก็ยังอาจข้าม workflow step ที่บังคับ (เช่น ไม่อ่าน comments ก่อนโพสต์) `require_step_done` ตรวจว่า step นั้นถูกทำจริงโดยค้นหาชื่อ step ใน agent log ของวันนี้

```python
from zeroskim_gate import require_zeroskim, require_step_done

require_zeroskim("my-skill")  # ชั้นที่ 1+2
require_step_done("my-skill", "read-comments")  # ชั้นที่ 3
```

การทำงานแบ่งเป็น 4 ขั้น: หาไฟล์ log ของ skill อัตโนมัติ, อ่าน log ของวันนี้, ค้นหาชื่อ step (รองรับทั้ง hyphen, underscore และ space), ถ้าเจอให้ผ่าน ถ้าไม่เจอให้บล็อกทันที

## สถาปัตยกรรม (Architecture)

zeroskim ทำงานผ่าน Hash-based Read Gate 3 ขั้นตอน:

```text
┌─────────────────────────────────────┐
│  zeroskim <skill_name>              │
└─────────────┬───────────────────────┘
              ▼
┌─────────────────────────┐
│ 1. หาไฟล์ SKILL.md     │ -> ค้นหาใน workspace & app skills
└─────────────┬───────────┘    (รองรับทั้ง - และ _)
              ▼
┌─────────────────────────┐
│ 2. คำนวณ SHA256 Hash   │ -> อ่านแบบ chunked (8192 bytes)
└─────────────┬───────────┘
              ▼
┌─────────────────────────┐
│ 3. เปรียบเทียบ State    │ -> โหลดไฟล์ state ของ session นี้
└─────────────┬───────────┘
              │
     ┌────────┴────────┐
  ไม่เปลี่ยน          ใหม่ / เปลี่ยนแล้ว
     │                    │
     ▼                    ▼
┌──────────┐    ┌──────────────────┐
│ OUTPUT:  │    │ OUTPUT:          │
│ 5 บรท.   │    │ เนื้อหาเต็ม       │
│ Meta     │    │ + อัพเดต Hash    │
└──────────┘    └──────────────────┘
```

### 3 สถานะการอ่าน (Token Management)

| สถานะ | เงื่อนไข | Output | Token ที่ใช้ |
| :--- | :--- | :--- | :--- |
| FIRST READ | ยังไม่เคยอ่านใน session นี้ | เนื้อหาเต็ม | สูง (จำเป็น) |
| ⚠️ CHANGED | เคยอ่าน แต่ hash เปลี่ยน | เนื้อหาเต็ม | สูง (จำเป็น) |
| ✅ UNCHANGED | เคยอ่าน และ hash ตรง | Metadata 5 บรรทัดเท่านั้น | ต่ำมาก |

### State Management

ประวัติการอ่านถูกเก็บไว้ใน `.zeroskim-state.json` แยกตาม session:

```json
{
  "send-lesson-line": {
    "hash": "a3f2b8c8d9e...",
    "last_read": "2026-05-11T13:30:00",
    "path": "/workspace/skills/send-lesson-line/SKILL.md",
    "lines": 245
  }
}
```

## ความปลอดภัยและการบำรุงรักษาอัตโนมัติ

### Atomic Writes

บันทึกไฟล์ State ด้วยรูปแบบ Atomic Write (`mkstemp` แล้ว `os.replace`) หากสคริปต์ดับกะทันหัน (OOM kill, signal หรือไฟดับ) ไฟล์ State จะไม่เสียหาย จะได้ไฟล์เก่าที่สมบูรณ์หรือไฟล์ใหม่ที่สมบูรณ์เสมอ

### แยก State ตาม Session

Context ถูกแยกตาม Session ID (`.zeroskim-state-session-xyz789.json`) เมื่อ session ใหม่เริ่มขึ้น cache จะว่างเปล่า ป้องกัน AI ดึงความจำจาก session อื่นมาปนกัน

### Garbage Collection (GC)

ทุกครั้งที่ zeroskim รัน จะลบไฟล์ State ที่เก่าเกิน 7 วันทิ้งอัตโนมัติ ไม่เปลืองพื้นที่ Workspace แม้จะมี session เป็นร้อย

### Path Traversal Protection

Session ID ถูกกรองเหลือเฉพาะ `[a-zA-Z0-9_-]` เท่านั้น ป้องกันการเขียนไฟล์นอกโฟลเดอร์ที่กำหนด

## การติดตั้ง

ติดตั้งผ่าน package manager หรือดาวน์โหลดสคริปต์ตรงได้เลย

### Python (ผ่าน pip)

```bash
pip install zeroskim
```

```python
from zeroskim import require_zeroskim
require_zeroskim("my-skill")  # บล็อกทันทีถ้ายังไม่ได้อ่าน
```

### Node.js (ผ่าน npm)

```bash
npm install zeroskim
```

```javascript
const { requirezeroskim } = require('zeroskim');
requirezeroskim('my-skill'); // บล็อกทันทีถ้ายังไม่ได้อ่าน
```

หากไม่ต้องการติดตั้งผ่าน Package ใช้ `curl` ดึงสคริปต์ไปวางในโปรเจคได้เลย:

```bash
curl -O https://raw.githubusercontent.com/chunnytechmate/zeroskim/main/zeroskim.py
curl -O https://raw.githubusercontent.com/chunnytechmate/zeroskim/main/zeroskim_gate.py
```

### Docker

หาก AI Agent รันอยู่ใน Docker Container ตั้งค่า Environment Variables และ mount volume ดังนี้:

```yaml
environment:
  - OPENCLAW_STATE_DIR=/app/workspace   # ตำแหน่งเก็บ .zeroskim-state.json
  - OPENCLAW_SCRIPTS_DIR=/app/scripts   # ตำแหน่ง zeroskim_gate.py
  # ไม่บังคับ: ขยายหน้าต่าง gate ราย skill (นาที), default คือ 15
  # Skill "my-skill" -> ZEROSKIM_MAX_AGE_MY_SKILL=60
  - ZEROSKIM_MAX_AGE_MY_SKILL=60

volumes:
  - ./local_workspace:/app/workspace    # Mount เพื่อให้อ่าน SKILL.md ได้
  - ./local_scripts:/app/scripts        # Mount เพื่อให้ cache คงอยู่ข้าม restart
```

## Prompt สำหรับตั้งค่า AI Agent (One-Prompt Install)

คัดลอก Prompt ด้านล่างไปใส่ใน `AGENTS.md` หรือ System Prompt ของ AI:

```markdown
## zeroskim: ระบบ Anti-Skimming (คำสั่งบังคับ)

คุณต้องทำตามกฎเหล่านี้ทุกครั้ง ไม่มีข้อยกเว้น การอ่านแบบลวกๆ จะทำให้ระบบพัง

### กฎข้อที่ 1: ต้องใช้ zeroskim ก่อนใช้ Skill เสมอ
ก่อนที่จะใช้งาน Skill ใดๆ คุณต้องรันคำสั่งนี้ก่อนเสมอ:
  zeroskim <skill_name> [--session <id>]

- ห้ามอ่านไฟล์ SKILL.md โดยตรงเด็ดขาด ต้องอ่านผ่าน zeroskim เท่านั้น
- ถ้าผลลัพธ์แสดงเนื้อหาแบบเต็ม ให้คุณอ่านให้ละเอียดก่อนทำงาน
- ถ้าผลลัพธ์แสดงคำว่า UNCHANGED แปลว่าคุณมีข้อมูลนี้ในความจำของ session นี้แล้ว ทำงานต่อได้เลย

### กฎข้อที่ 2: กฎ 15 นาที (The 15-Minute Enforcement)
คุณต้องรัน zeroskim มาไม่เกิน 15 นาทีก่อนที่จะเรียกใช้ Skill หากคุณทิ้งช่วงนานเกินไป สคริปต์จะ BLOCK คุณทันที ให้คุณรัน zeroskim ใหม่อีกครั้งเพื่อรีเฟรชความจำ

### กฎข้อที่ 3: ห้ามแอบข้ามขั้นตอน
Skill Scripts ถูกเขียนไว้ให้บล็อกการทำงานทันทีหากคุณไม่ทำตามกฎข้อ 1 และ 2 ไม่มีทางลัด คุณต้องรัน zeroskim ก่อนเสมอ

### กฎข้อที่ 4: ทำทุก Step ให้ครบ
หาก Skill ของคุณมี workflow ที่บังคับ step (เช่น ต้องอ่าน comments ก่อนโพสต์) ให้ใช้ `require_step_done` ตรวจสอบว่าแต่ละ step ถูกทำจริง:
  require_step_done("skill-name", "step-name")

- ระบบจะตรวจว่า step ปรากฏใน agent log ของวันนี้หรือไม่
- ถ้าไม่เจอ การทำงานจะถูกบล็อกจนกว่าจะทำ step นั้นเสร็จ
- ห้ามข้าม step ทำตามลำดับให้ครบทุกขั้น
```

## License

MIT

---

Created by [Chunny](https://github.com/chunnytechmate) | Built for AI Agents & [OpenClaw](https://openclaw.ai/)
