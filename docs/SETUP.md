# Setup Guide — Step by Step

This guide walks you through setting up the ImageGen skill from scratch.

---

## Step 1: Install Claude Code

If you don't have Claude Code yet:

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:
```bash
claude --version
```

> Need help? See [Claude Code docs](https://docs.anthropic.com/en/docs/claude-code)

---

## Step 2: Install Codex CLI

Codex CLI is the bridge that connects to DALL-E using your ChatGPT account:

```bash
npm install -g @openai/codex
```

Verify:
```bash
codex --version
# Expected: codex-cli 0.1xx.x
```

---

## Step 3: Authenticate with OpenAI

This is the key step — linking your ChatGPT account:

```bash
codex login
```

This will:
1. Open your default browser
2. Show an OpenAI login page
3. Ask you to sign in with your Google/email account
4. After login, redirect back to the terminal

Verify authentication:
```bash
cat ~/.codex/auth.json | python3 -c "
import json, sys
d = json.load(sys.stdin)
print(f'Auth mode: {d.get(\"auth_mode\", \"none\")}')
has_token = bool(d.get('tokens', {}).get('access_token'))
print(f'Has access token: {has_token}')
if has_token:
    print('Authentication successful!')
else:
    print('ERROR: No access token found. Try running: codex login')
"
```

Expected output:
```
Auth mode: chatgpt
Has access token: True
Authentication successful!
```

> **Any ChatGPT plan works** — Free, Plus, or Pro. Image generation uses your plan's DALL-E credits.

---

## Step 4: Install the Skill

### Option A: Quick Install (One Command)

```bash
mkdir -p ~/.claude/skills/imagegen && \
curl -o ~/.claude/skills/imagegen/skill.md \
  https://raw.githubusercontent.com/erenlokman/claude-imagegen-skill/main/.claude/skills/imagegen/skill.md
```

### Option B: Clone & Symlink (Get Updates)

```bash
# Clone
git clone https://github.com/erenlokman/claude-imagegen-skill.git ~/claude-imagegen-skill

# Create symlink
ln -sf ~/claude-imagegen-skill/.claude/skills/imagegen ~/.claude/skills/imagegen
```

To update later:
```bash
cd ~/claude-imagegen-skill && git pull
```

### Option C: Manual Copy

1. Download `skill.md` from this repo's `.claude/skills/imagegen/` folder
2. Place it at: `~/.claude/skills/imagegen/skill.md`

---

## Step 5: Verify Installation

Start a **new** Claude Code session (existing sessions won't pick up the new skill):

```bash
claude
```

Then type:
```
/imagegen
```

If you see the skill loading, you're all set!

---

## Step 6: Trust Your Project (One-Time)

Codex needs to trust the git repo it runs in. The first time you generate an image
in a new project, Codex may ask for trust approval.

You can pre-trust a project:
```bash
cd /path/to/your/project
codex  # Opens interactive mode
# Type 'yes' when asked to trust the directory
# Then exit with Ctrl+C
```

Or the skill will use the `-C` flag to specify a trusted repo automatically.

---

## Step 7: Generate Your First Image!

In Claude Code, type:

```
/imagegen Generate a beautiful hero image for my project.
Modern, clean design with blue gradient tones.
Save to ./public/images/hero.png
```

Wait 30-60 seconds for DALL-E to generate the image. The skill will:
1. Create the output directory if needed
2. Call Codex CLI to generate via DALL-E
3. Copy the image to your specified path
4. Display the result for your review

---

## Optional: Pencil MCP Setup

If you want design-aware generation with Pencil:

1. Install [Pencil](https://pencil.evolveui.com/)
2. The Pencil MCP server is automatically available when Pencil is running
3. The skill detects Pencil automatically — just mention it in your prompt:

```
/imagegen Analyze the current Pencil design and create a matching hero image
```

---

## Verification Checklist

Run through this checklist to confirm everything works:

- [ ] `claude --version` returns a version number
- [ ] `codex --version` returns `codex-cli 0.1xx.x`
- [ ] `cat ~/.codex/auth.json` shows `auth_mode: "chatgpt"` with tokens
- [ ] `ls ~/.claude/skills/imagegen/skill.md` shows the file exists
- [ ] `/imagegen` loads in a new Claude Code session
- [ ] Test generation produces an image file

---

## Troubleshooting

### "skill not found" when typing /imagegen

- Make sure the file is at exactly `~/.claude/skills/imagegen/skill.md`
- Start a **new** Claude Code session (skills load at session start)
- Check file permissions: `chmod 644 ~/.claude/skills/imagegen/skill.md`

### "codex login" doesn't open browser

- Try: `codex login --browser`  
- Or set the browser manually: `export BROWSER=open` (macOS) / `export BROWSER=xdg-open` (Linux)

### Generation takes too long

- DALL-E 3 HD images take 30-60 seconds — this is normal
- The skill sets a 3-minute timeout
- If it still times out, check your internet connection

### "Not inside a trusted directory"

- The skill needs a git repo. Either:
  - Run Claude Code inside a git repository
  - Or initialize one: `git init`

### Image quality is not what expected

- Be more specific in your prompt
- Include style keywords: "photorealistic", "flat illustration", "watercolor"
- Specify the color palette explicitly
- Add "no text, no watermarks" to avoid unwanted elements

### Auth token expired

```bash
codex login
```
Tokens auto-refresh, but occasionally a full re-login is needed.
