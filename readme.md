# Ship It 🚀

> One command. GitHub release created. Slack notified. Notion updated.

```bash
swytchcode exec shipit.release \
  --body '{"version":"v1.2.0","message":"Fixed the bug everyone hated"}'
```

That one command does all of this:

```
▶  Starting release workflow...
✔  GitHub release created  →  v1.2.0
✔  Slack notified          →  #releases
✔  Notion page created     →  Release Log v1.2.0
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅  Shipped in 3.2s
```

No SDKs. No boilerplate. Zero direct API calls in the codebase.
Built entirely on [Swytchcode](https://swytchcode.com) as the API execution layer.

---

## The old way vs Ship It

**What you used to write:**

```javascript
const { Octokit } = require('@octokit/rest')
const { WebClient } = require('@slack/web-api')
const { Client } = require('@notionhq/client')

const octokit = new Octokit({ auth: process.env.GITHUB_TOKEN })
const slack = new WebClient(process.env.SLACK_TOKEN)
const notion = new Client({ auth: process.env.NOTION_TOKEN })

async function release(version, message) {
  const rel = await octokit.repos.createRelease({
    owner: process.env.GITHUB_OWNER,
    repo: process.env.GITHUB_REPO,
    tag_name: version,
    body: message,
  })
  await slack.chat.postMessage({
    channel: process.env.SLACK_CHANNEL,
    text: `🚀 ${version} shipped — ${rel.data.html_url}`,
  })
  await notion.pages.create({
    parent: { database_id: process.env.NOTION_DB_ID },
    properties: {
      Name: { title: [{ text: { content: version } }] },
    },
  })
}
```

3 SDKs. 5 env vars. 40+ lines. Breaks when APIs update.

**What you write now:**

```bash
swytchcode exec shipit.release \
  --body '{"version":"v1.2.0","message":"Fixed the bug everyone hated"}'
```

Done.

---

## How it works

```
CLI command  or  Dashboard button
         ↓
  Next.js API route  /api/ship
         ↓
  swytchcode exec  ← the only place APIs are called
         ↓
  ┌─────────────────────────────────────┐
  │  Workflow: shipit.release           │
  │  Step 1 → github.create_release    │
  │  Step 2 → slack.post_message       │
  │  Step 3 → notion.create_page       │
  └─────────────────────────────────────┘
         ↓
  Live feed streamed back to Dashboard
```

---

## Stack

- **Frontend** — Next.js 14, Tailwind CSS
- **API execution** — Swytchcode CLI (zero direct API calls)
- **Integrations** — GitHub, Slack, Notion via Swytchcode
- **Deployment** — Vercel

---

## Run it locally

**Prerequisites:** Node.js 18+, Swytchcode CLI

```bash
# 1. Clone
git clone https://github.com/umeshxkataria/shipit.git
cd shipit

# 2. Install Swytchcode CLI
curl -fsSL https://cli.swytchcode.com/install.sh | sh

# 3. Initialize
swytchcode init

# 4. Fetch integrations
swytchcode get github
swytchcode get slack
swytchcode get notion

# 5. Register tools
swytchcode add github.create_release
swytchcode add slack.post_message
swytchcode add notion.create_page

# 6. Install dashboard dependencies
cd dashboard
npm install

# 7. Set up environment
cp .env.local.example .env.local
# → Add your GitHub, Slack, and Notion tokens

# 8. Run
npm run dev
```

Open `http://localhost:3000`

---

## Try without credentials

```bash
swytchcode exec shipit.release --demo \
  --body '{"version":"v0.0.1","message":"Testing demo mode"}'
```

Returns a real-shaped simulated response. No tokens needed.

---

## CLI only (no dashboard)

```bash
./cli/ship.sh v1.2.0 "Fixed the bug everyone hated"
```

For developers who live in the terminal.

---

## Environment variables

```bash
# GitHub
GITHUB_TOKEN=ghp_xxxxxxxxxxxx
GITHUB_OWNER=your-username
GITHUB_REPO=your-repo-name

# Slack
SLACK_TOKEN=xoxb-xxxxxxxxxxxx
SLACK_CHANNEL=#releases

# Notion
NOTION_TOKEN=secret_xxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxx
```

Swytchcode auto-injects these — no manual flag passing needed.

---

## Want to add more integrations?

Ship It is built to be extended. Adding a new step to the workflow takes minutes:

```bash
# Find what you want to add
swytchcode discover "create a linear issue"

# Fetch and register it
swytchcode get linear
swytchcode add linear.create_issue

# Add it to the workflow in the Swytchcode app
# → shipit.release now has 4 steps
```

Ideas for more steps:
- Linear / Jira — create a ticket on ship
- Discord — notify your community
- Resend — email stakeholders
- Datadog — tag the deployment

---

## Project structure

```
shipit/
├── dashboard/
│   ├── app/
│   │   ├── page.tsx               # Main dashboard
│   │   └── api/ship/route.ts      # Calls swytchcode exec
│   ├── components/
│   │   ├── ShipButton.tsx
│   │   ├── ShipFeed.tsx           # Live terminal log
│   │   ├── ShipForm.tsx
│   │   └── StatusBadge.tsx
│   └── lib/
│       └── exec.ts                # swytchcode exec wrapper
├── cli/
│   └── ship.sh                    # Pure CLI version
└── .swytchcode/
    └── tooling.json               # Registered tools
```

---

## Built in public

Built over 14 days. Every step documented live on X.

Follow the journey → [@umeshxkataria](https://x.com/umeshxkataria)

Part of the [Swytchcode](https://github.com/umeshxkataria/Swytchcode) build-in-public series.

---

## License

MIT — clone it, fork it, make it yours.

---

*Shipping should take seconds. Not hours.*