# Ship It — Full Documentation

> One command. GitHub release. Slack notified. Notion updated. Done.
> Built entirely on Swytchcode as the API execution layer.

---

## Table of Contents

1. [What is Ship It?](#what-is-ship-it)
2. [The Problem It Solves](#the-problem-it-solves)
3. [How It Works](#how-it-works)
4. [Architecture](#architecture)
5. [Tech Stack](#tech-stack)
6. [Project Structure](#project-structure)
7. [Swytchcode Integration](#swytchcode-integration)
8. [API Routes](#api-routes)
9. [Frontend Components](#frontend-components)
10. [Environment Setup](#environment-setup)
11. [CLI Usage](#cli-usage)
12. [Workflow Definition](#workflow-definition)
13. [Running Locally](#running-locally)
14. [Deployment](#deployment)
15. [Contributing](#contributing)

---

## What is Ship It?

**Ship It** is an open-source developer tool that automates your entire release workflow with a single CLI command or button click.

When you're ready to ship:

```bash
swytchcode exec shipit.release --body '{"version":"v1.2.0","message":"Fixed the bug everyone hated"}'
```

That one command:
- Creates a GitHub release with your changelog
- Posts a Slack message to your team channel
- Creates a Notion page documenting what shipped

No SDKs. No boilerplate. No scattered API calls across your codebase.

**Ship It is a proof of concept built entirely on [Swytchcode](https://swytchcode.com) — the API execution layer that replaces direct API calls with a single, reliable interface.**

---

## The Problem It Solves

Every developer knows this moment:

You just merged to main. Now you have to:

1. Go to GitHub → create a release → write changelog
2. Open Slack → find the right channel → write an update
3. Open Notion → find the right page → document what changed

That's 3 tools, 3 logins, 15 minutes of manual work, every single time.

Or you wire it up yourself:

```javascript
// The old way — what developers actually write
const { Octokit } = require('@octokit/rest')
const { WebClient } = require('@slack/web-api')
const { Client } = require('@notionhq/client')

const octokit = new Octokit({ auth: process.env.GITHUB_TOKEN })
const slack = new WebClient(process.env.SLACK_TOKEN)
const notion = new Client({ auth: process.env.NOTION_TOKEN })

async function release(version, message) {
  try {
    // GitHub
    const release = await octokit.repos.createRelease({
      owner: process.env.GITHUB_OWNER,
      repo: process.env.GITHUB_REPO,
      tag_name: version,
      name: version,
      body: message,
    })

    // Slack
    await slack.chat.postMessage({
      channel: process.env.SLACK_CHANNEL,
      text: `🚀 ${version} shipped!\n${message}\n${release.data.html_url}`,
    })

    // Notion
    await notion.pages.create({
      parent: { database_id: process.env.NOTION_DB_ID },
      properties: {
        Name: { title: [{ text: { content: version } }] },
        Notes: { rich_text: [{ text: { content: message } }] },
      },
    })
  } catch (err) {
    console.error('Something broke:', err)
  }
}
```

That's **3 SDKs**, **5 environment variables**, **50+ lines** — and it breaks every time one API changes.

**The Ship It way:**

```bash
swytchcode exec shipit.release --body '{"version":"v1.2.0","message":"Fixed the bug"}'
```

One line. Same result. Zero maintenance.

---

## How It Works

```
You → CLI command or Dashboard button
        ↓
  Next.js API route
        ↓
  swytchcode exec (the only place APIs are called)
        ↓
  ┌─────────────────────────────────┐
  │  Swytchcode Workflow: shipit.release  │
  │  Step 1: github.create_release  │
  │  Step 2: slack.post_message     │
  │  Step 3: notion.create_page     │
  └─────────────────────────────────┘
        ↓
  Streamed back to Dashboard (live feed)
```

No direct API calls anywhere in the codebase. Swytchcode handles auth injection, retries, error formatting, and execution order.

---

## Architecture

### Core Principle

> Your code doesn't call APIs. Swytchcode executes them.

Ship It's backend has **zero direct API integrations**. Every external call — GitHub, Slack, Notion — goes through `swytchcode exec`. This means:

- **No SDK maintenance** — APIs update, Swytchcode handles it
- **Consistent error handling** — every failure looks the same
- **Deterministic execution** — same inputs always produce same behavior
- **One audit trail** — all executions visible in Swytchcode analytics

### Component Map

```
┌─────────────────────────────────────────────────────┐
│                    Ship It                          │
│                                                     │
│  ┌──────────────┐      ┌───────────────────────┐   │
│  │  Dashboard   │      │   CLI (ship.sh)        │   │
│  │  (Next.js)   │      │   One bash command     │   │
│  └──────┬───────┘      └──────────┬────────────┘   │
│         │                         │                 │
│  ┌──────▼─────────────────────────▼────────────┐   │
│  │         Next.js API Route /api/ship          │   │
│  └──────────────────────┬───────────────────────┘   │
│                         │                           │
│  ┌──────────────────────▼───────────────────────┐   │
│  │            swytchcode exec                   │   │
│  │         (the only execution layer)           │   │
│  └──────┬──────────────┬──────────────┬─────────┘   │
│         │              │              │             │
│    GitHub API     Slack API     Notion API          │
└─────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Frontend | Next.js 14 (App Router) | Fast, easy to deploy, great DX |
| Styling | Tailwind CSS | Dark terminal aesthetic quickly |
| API execution | Swytchcode CLI | The whole point |
| GitHub integration | via Swytchcode | No SDK needed |
| Slack integration | via Swytchcode | No SDK needed |
| Notion integration | via Swytchcode | No SDK needed |
| Deployment | Vercel | One click, works with Next.js |
| Package manager | npm | Standard |

---

## Project Structure

```
shipit/
│
├── dashboard/                    # Next.js frontend
│   ├── app/
│   │   ├── layout.tsx            # Root layout, dark theme
│   │   ├── page.tsx              # Main dashboard page
│   │   └── api/
│   │       └── ship/
│   │           └── route.ts      # POST /api/ship — calls swytchcode exec
│   │
│   ├── components/
│   │   ├── ShipButton.tsx        # The big "Ship It" button
│   │   ├── ShipFeed.tsx          # Live terminal-style log feed
│   │   ├── ShipForm.tsx          # version + changelog input
│   │   └── StatusBadge.tsx       # GitHub / Slack / Notion status indicators
│   │
│   ├── lib/
│   │   └── exec.ts               # Wrapper around swytchcode exec subprocess call
│   │
│   └── .env.local.example        # Environment variable template
│
├── cli/
│   └── ship.sh                   # Pure CLI version — one bash script
│
├── .swytchcode/
│   ├── tooling.json              # Registered tools (github + slack + notion)
│   └── integrations/             # Fetched integration bundles
│
└── README.md                     # Public-facing docs (abbreviated version of this)
```

---

## Swytchcode Integration

### Step 1 — Initialize

```bash
swytchcode init
```

Creates `.swytchcode/` directory and `tooling.json`. Also wires up your editor (Cursor or Claude Code) with MCP automatically.

### Step 2 — Fetch Integrations

```bash
swytchcode get github
swytchcode get slack
swytchcode get notion
```

Downloads the integration bundles locally. Does not modify `tooling.json`.

### Step 3 — Register the Tools

```bash
swytchcode add github.create_release
swytchcode add slack.post_message
swytchcode add notion.create_page
```

Adds each tool to `tooling.json`. Only registered tools can be executed — this is the allow-list.

### Step 4 — Verify

```bash
swytchcode list tooling
```

Should show all 3 tools registered and ready.

### Step 5 — Test in Demo Mode

```bash
swytchcode exec github.create_release --demo
swytchcode exec slack.post_message --demo
swytchcode exec notion.create_page --demo
```

No credentials needed. Swytchcode returns a real-shaped simulated response.

---

## Workflow Definition

The `shipit.release` workflow chains all 3 tools in sequence. Defined and published via the Swytchcode web app.

**Workflow name:** `shipit.release`

**Steps in order:**

| Step | Tool | What it does |
|---|---|---|
| 1 | `github.create_release` | Creates a tagged GitHub release with changelog |
| 2 | `slack.post_message` | Posts release notification to team channel |
| 3 | `notion.create_page` | Creates a release log page in Notion DB |

**Fetch and run the workflow:**

```bash
swytchcode get shipit
swytchcode add shipit.release
swytchcode plan shipit.release          # preview steps before running
swytchcode exec shipit.release \
  --body '{"version":"v1.2.0","message":"Fixed the bug everyone hated"}'
```

---

## API Routes

### POST `/api/ship`

Triggers the full release workflow via `swytchcode exec`.

**Request body:**

```json
{
  "version": "v1.2.0",
  "message": "Fixed the bug everyone hated",
  "channel": "#releases"
}
```

**Response:** Streamed JSON — each step result arrives as it completes.

```json
{ "step": "github.create_release", "status": 201, "data": { "html_url": "..." } }
{ "step": "slack.post_message", "status": 200, "data": { "ok": true } }
{ "step": "notion.create_page", "status": 200, "data": { "id": "..." } }
```

**Implementation (`app/api/ship/route.ts`):**

```typescript
import { exec } from '@/lib/exec'

export async function POST(req: Request) {
  const body = await req.json()

  const result = await exec('shipit.release', {
    version: body.version,
    message: body.message,
    channel: body.channel ?? '#releases',
  })

  return Response.json(result)
}
```

**The exec wrapper (`lib/exec.ts`):**

```typescript
import { spawn } from 'child_process'

export async function exec(toolId: string, args: Record<string, unknown>) {
  return new Promise((resolve, reject) => {
    const payload = JSON.stringify({ tool: toolId, args })

    const proc = spawn('swytchcode', ['exec'], { stdio: ['pipe', 'pipe', 'pipe'] })

    proc.stdin.write(payload)
    proc.stdin.end()

    let stdout = ''
    let stderr = ''

    proc.stdout.on('data', (d) => (stdout += d))
    proc.stderr.on('data', (d) => (stderr += d))

    proc.on('close', (code) => {
      if (code !== 0 && code !== null) {
        reject(JSON.parse(stderr || '{"error":"unknown error"}'))
      } else {
        resolve(JSON.parse(stdout))
      }
    })
  })
}
```

---

## Frontend Components

### `ShipForm.tsx`

Input fields for:
- Version tag (e.g. `v1.2.0`)
- Changelog / release message
- Slack channel (optional, defaults to `#releases`)

### `ShipButton.tsx`

The main CTA. On click:
- Disables itself
- Shows "Shipping..." state
- Calls `POST /api/ship`
- Passes result to `ShipFeed`

### `ShipFeed.tsx`

Terminal-style live log. Shows each step as it completes:

```
▶ Starting release workflow...
✔ GitHub release created → v1.2.0
✔ Slack notified → #releases
✔ Notion page created → Release Log v1.2.0
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Shipped in 3.2s
```

### `StatusBadge.tsx`

Shows live status for each integration:
- `●` green = success
- `●` yellow = running
- `●` red = failed

---

## Environment Setup

### Required Environment Variables

Create a `.env.local` file in the `dashboard/` directory:

```bash
# GitHub
GITHUB_TOKEN=ghp_xxxxxxxxxxxx
GITHUB_OWNER=your-username
GITHUB_REPO=your-repo

# Slack
SLACK_TOKEN=xoxb-xxxxxxxxxxxx
SLACK_CHANNEL=#releases

# Notion
NOTION_TOKEN=secret_xxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxx
```

> Swytchcode auto-injects credentials from your environment.
> You don't pass them manually to exec — just set the env vars and they're picked up automatically.

### Setting Up Swytchcode Auth

```bash
# Store your credentials with Swytchcode
swytchcode login github
swytchcode login slack
swytchcode login notion
```

---

## CLI Usage

For developers who prefer the terminal over a dashboard:

```bash
# Basic release
./cli/ship.sh v1.2.0 "Fixed the bug everyone hated"

# With custom Slack channel
./cli/ship.sh v1.2.0 "Fixed the bug" "#engineering"

# Demo mode (no credentials needed)
./cli/ship.sh v1.2.0 "Testing" --demo
```

**`cli/ship.sh`:**

```bash
#!/bin/bash
VERSION=$1
MESSAGE=$2
CHANNEL=${3:-"#releases"}
DEMO=${4:-""}

FLAGS=""
if [ "$DEMO" = "--demo" ]; then
  FLAGS="--demo"
fi

echo "🚀 Shipping $VERSION..."

swytchcode exec shipit.release $FLAGS \
  --body "{\"version\":\"$VERSION\",\"message\":\"$MESSAGE\",\"channel\":\"$CHANNEL\"}"
```

---

## Running Locally

```bash
# Clone the repo
git clone https://github.com/yourusername/shipit.git
cd shipit

# Install CLI
curl -fsSL https://cli.swytchcode.com/install.sh | sh

# Initialize Swytchcode
swytchcode init

# Fetch integrations
swytchcode get github
swytchcode get slack
swytchcode get notion

# Register tools
swytchcode add github.create_release
swytchcode add slack.post_message
swytchcode add notion.create_page

# Install dashboard dependencies
cd dashboard
npm install

# Set up environment
cp .env.local.example .env.local
# → Fill in your tokens

# Run the dashboard
npm run dev
```

Open `http://localhost:3000` — the dashboard is live.

To test without real credentials:

```bash
swytchcode exec shipit.release --demo \
  --body '{"version":"v0.0.1","message":"Testing demo mode"}'
```

---

## Deployment

### Deploy Dashboard to Vercel

```bash
cd dashboard
npx vercel
```

Add environment variables in Vercel dashboard → Settings → Environment Variables.

> Note: Swytchcode CLI must be available in your deployment environment.
> For serverless deployments, use the Swytchcode runtime library instead of subprocess exec.

### Using the npm Runtime (for Vercel/serverless)

```bash
npm install swytchcode-runtime
```

```typescript
import { exec } from 'swytchcode-runtime'

const result = await exec('shipit.release', {
  version: 'v1.2.0',
  message: 'Fixed the bug everyone hated',
})
```

---

## Contributing

Ship It is open source and built in public over 14 days.

**Want to add a new integration?**

1. Fork the repo
2. Run `swytchcode discover "<your integration>"` to find the canonical ID
3. Add it to `tooling.json` via `swytchcode add`
4. Wire it into the workflow
5. Open a PR

**Possible integrations to add:**
- Linear (create issue on ship)
- Jira (update ticket status)
- Discord (post to server)
- Email via Resend (notify stakeholders)
- Datadog (tag deployment)

---

## Built by

**Umesh Kataria** — DevRel advocate, ecosystem builder.

Built this in 14 days to prove that API integrations don't need to be painful.

Follow the build journey: [@umeshxkataria](https://x.com/umeshxkataria)

Powered by [Swytchcode](https://swytchcode.com) — the execution layer for API integrations.

---

*Ship It — because shipping should take seconds, not hours.*