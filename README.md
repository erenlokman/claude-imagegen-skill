# Claude Code ImageGen Skill

> The only Claude Code skill that combines **DALL-E image generation**, **design system intelligence**, and **Pencil MCP integration** — no API key required.

Generate production-ready UI assets — hero images, OG images, thumbnails, banners, icons, illustrations — directly from Claude Code. The skill reads your project's design system, crafts optimized DALL-E prompts, and optionally inserts generated assets into Pencil designs.

<!-- Replace with actual demo video/gif after recording -->
<!-- https://github.com/user-attachments/assets/placeholder-demo-video -->

---

## Why Another ImageGen Skill?

There are several image generation tools for Claude Code. Here's why this one exists:

| | This Skill | [Codex-ImageGen](https://github.com/colin-automates/Codex-ImageGen--Claude-Code) | [claude-image-gen](https://github.com/guinacio/claude-image-gen) | [banana-claude](https://github.com/AgriciDaniel/banana-claude) | [claude-imagine](https://github.com/prenats/claude-imagine) |
|---|:---:|:---:|:---:|:---:|:---:|
| **No API key needed** | Yes | Yes | No (Gemini key) | No (Gemini key) | No (local GPU) |
| **Design Memory** | Yes (NotebookLM) | - | - | - | - |
| **Pencil MCP integration** | Yes | - | - | - | - |
| **Design-aware generation** | Yes | - | - | - | - |
| **UI/UX design intelligence** | Yes | - | - | Partial | - |
| **Auto prompt engineering** | Yes | - | - | Yes | - |
| **14 asset type specs** | Yes | - | - | - | - |
| **WCAG/HIG/MD rules** | Yes | - | - | - | - |
| **Cross-project style reuse** | Yes | - | - | - | - |
| **Reads project design tokens** | Yes | - | - | - | - |
| **Insert into design files** | Yes | - | - | - | - |

**TL;DR:** Most tools just generate images. This one acts as a **UI designer** — it understands your design system, applies professional composition and accessibility rules, and bridges the gap between your code and your design tool.

---

## What It Does

```
You type: /imagegen "create a hero for my wellness app"

    [0. Design Memory]        ── Recalls past styles, colors, prompts from NotebookLM
    [1. Context Analysis]     ── Reads Pencil design / project CSS / Tailwind config
    [2. Design Intelligence]  ── Applies WCAG, composition rules, asset specs
    [3. Prompt Engineering]   ── Crafts layered DALL-E prompt (informed by memory)
    [4. Codex CLI -> DALL-E]  ── Generates via your ChatGPT auth (no API key)
    [5. Post-Processing]      ── Verifies dimensions, quality, brand match
    [6. Delivery]             ── Saves to disk + inserts into Pencil design
    [7. Memory Commit]        ── Saves prompt, style, colors, feedback to NotebookLM
```

| Capability | Description |
|-----------|-------------|
| **Design Memory** | Remembers every generation across projects via NotebookLM |
| **AI Image Generation** | DALL-E 3 via Codex CLI — uses your ChatGPT account, no API key |
| **Design-Aware** | Reads your project's colors, typography, and style to match assets |
| **Pencil Integration** | Reads design context and inserts generated assets into `.pen` files |
| **UI/UX Best Practices** | WCAG contrast, safe margins, composition rules, platform sizing |
| **14 Asset Types** | OG, hero, thumbnail, icon, banner, illustration, and more |
| **Prompt Engineering** | Layered templates: subject + style + color + mood + quality |
| **Style Matching** | Knows which visual styles work for wellness, fintech, SaaS, etc. |

---

## Quick Start

### Prerequisites

```bash
# 1. Claude Code
npm install -g @anthropic-ai/claude-code

# 2. Codex CLI (the bridge to DALL-E)
npm install -g @openai/codex

# 3. Login with your ChatGPT account (Free/Plus/Pro all work)
codex login
```

> **No OpenAI API key needed.** The skill uses your ChatGPT subscription through Codex CLI's built-in OAuth. Your existing plan's image credits are used — no separate billing.

### Install the Skill

```bash
# One-liner install
mkdir -p ~/.claude/skills/imagegen && \
curl -o ~/.claude/skills/imagegen/skill.md \
  https://raw.githubusercontent.com/erenlokman/claude-imagegen-skill/main/.claude/skills/imagegen/skill.md
```

Or clone for easy updates:
```bash
git clone https://github.com/erenlokman/claude-imagegen-skill.git ~/claude-imagegen-skill
ln -sf ~/claude-imagegen-skill/.claude/skills/imagegen ~/.claude/skills/imagegen
```

### Generate Your First Image

Open Claude Code in any git project and type:

```
/imagegen Generate a hero image for my project.
Cinematic landscape at golden hour, warm amber tones.
Save to ./public/images/hero.png
```

That's it! The skill will analyze, prompt-engineer, generate, and save.

---

## Examples

### Wellness Platform OG Image
```
/imagegen A serene golden labyrinth pattern viewed from above
on a warm cream background. Lotus flowers integrated into the design.
Minimalist, elegant wellness brand. No text. Save to ./public/og.png
```
<img src="examples/og-labyrinth.png" alt="OG Image Example" width="400" />

### Cinematic Hero Image
```
/imagegen Cinematic meditation scene at golden hour.
Person in lotus position on cliff overlooking misty mountains.
Warm amber and gold palette. Save to ./public/hero.png
```
<img src="examples/hero-meditation.png" alt="Hero Image Example" width="600" />

### More Examples

```bash
# OG image for a SaaS product
/imagegen Create an OG image for a SaaS dashboard. Clean, modern,
blue gradient. Save to ./public/og-image.png

# Blog thumbnail
/imagegen Generate a thumbnail for a blog post about machine learning.
Minimalist illustration style. Save to ./public/blog/ml-thumb.png

# Brand-matched (auto-reads your project colors)
/imagegen Create a hero matching my project's design system.
Read colors from tailwind.config. Save to ./src/assets/hero.png

# Empty state illustration
/imagegen Friendly minimalist illustration of a person meditating.
Soft blue and white tones. No text. Save to ./assets/empty-state.png
```

See [docs/EXAMPLES.md](docs/EXAMPLES.md) for a full prompt gallery.

---

## How It Works

### Why Codex CLI?

You might wonder: why not call the OpenAI API directly?

| | Codex CLI Auth | OpenAI API Key |
|---|---|---|
| **Setup** | `codex login` (browser OAuth) | Create key on platform.openai.com |
| **Billing** | Uses ChatGPT plan credits | Separate API billing |
| **Token mgmt** | Auto-refresh, no expiry hassle | Manual key rotation |
| **Cost** | Included in your ChatGPT plan | Pay-per-image ($0.04-0.12) |

The skill runs `codex exec` in non-interactive mode, which triggers Codex's built-in DALL-E tool using your authenticated ChatGPT session.

### The 6-Phase Pipeline

**Phase 1 — Context Analysis**
- If Pencil is open: reads design variables, style guide, screenshots
- If in a codebase: scans `tailwind.config`, CSS custom properties, theme files
- Otherwise: infers from your description

**Phase 2 — Design Intelligence**
- Selects correct dimensions for asset type (OG = 1200x630, Hero = 1920x1080, etc.)
- Applies WCAG AA contrast rules for text overlay areas
- Applies composition rules (rule of thirds, safe margins, mobile-first)
- Matches visual style to product type (wellness = warm/organic, fintech = cool/clean)

**Phase 3 — Prompt Engineering**
- Structures prompt in layers: `[Subject] + [Style] + [Composition] + [Color] + [Mood] + [Quality] + [Exclusions]`
- Uses asset-type-specific templates (hero ≠ icon ≠ illustration)

**Phase 4 — Generation**
- Calls `npx @openai/codex exec` with the engineered prompt
- DALL-E 3 generates the image (30-60 seconds)

**Phase 5 — Post-Processing**
- Verifies file exists and checks dimensions
- Optimizes format if needed (WebP conversion, compression)

**Phase 6 — Delivery**
- Saves to specified path
- If Pencil is active: inserts into the design via `batch_design`
- Displays result for visual verification

---

## Asset Types

The skill knows the correct dimensions, format, and design rules for each type:

| Asset | Dimensions | Format | Best For |
|-------|-----------|--------|----------|
| OG Image | 1200x630 | PNG | Social sharing (Facebook, LinkedIn) |
| Twitter Card | 1200x628 | PNG | Twitter/X previews |
| Hero Image | 1920x1080 | PNG/WebP | Landing page heroes |
| Thumbnail | 400x300 | PNG/WebP | Blog posts, content cards |
| App Icon | 1024x1024 | PNG | iOS/Android app icons |
| Favicon | 512x512 | PNG | Browser tab icons |
| Banner | 1920x480 | PNG | Wide headers, parallax |
| Social Post | 1080x1080 | PNG | Instagram, social media |
| Illustration | Variable | SVG/PNG | UI illustrations, features |
| Background | 1920x1080+ | WebP | Subtle page backgrounds |
| Card Image | 600x400 | PNG/WebP | Content cards, previews |
| Empty State | 300x300 | PNG | "No data" screens |
| Onboarding | 375x667 | PNG | Mobile onboarding |
| Avatar | 400x400 | PNG | Profile pictures |

---

## Pencil MCP Integration

If you use [Pencil](https://pencil.evolveui.com/) for UI design, this skill becomes a design-aware asset generator.

### Read your design context
```
/imagegen Analyze the current Pencil design and generate
a matching hero image with the same color palette and style
```

The skill reads from Pencil:
- **Design variables** — exact color values, typography, spacing tokens
- **Style guide** — mood, visual direction, tag-based matching
- **Canvas layout** — where images need to go, available space
- **Screenshots** — visual reference for style matching

### Insert directly into designs
```
/imagegen Generate a placeholder hero and insert it
into the current Pencil canvas at the right position
```

Uses Pencil's `batch_design` to place the image at the correct coordinates.

### Replace existing images
```
/imagegen Replace the placeholder image in the current
Pencil design with a generated one that matches the style
```

---

## Design Memory (NotebookLM)

This is what makes this skill unique — **persistent memory across projects and sessions**.

### The Problem
Every time you generate an asset, the knowledge dies with the session:
- "What colors did I use for that hero image last week?"
- "Can you use the same style as my other project?"
- "I liked the warm amber tone from before, use that again"

Without memory, you start from scratch every time.

### The Solution

The skill uses **Google NotebookLM** as a persistent knowledge base. After every generation, it saves a structured design record. Before every new generation, it queries that memory.

```
Session 1: Generate hero for Labyrinth → saves style, colors, prompt
Session 2: Generate hero for CatsIO → queries memory → "use Labyrinth's warm style"
Session 3: "What colors did I use?" → queries memory → returns full history
```

### What Gets Remembered

| Data | Example |
|------|---------|
| **Prompts** | Exact DALL-E prompt that produced the accepted result |
| **Color palettes** | `#C4A235 (primary), #FDFBF7 (background)` per project |
| **Style decisions** | "User prefers photorealistic over illustration for heroes" |
| **User feedback** | "Accepted", "Too dark, needed warmer tones", "Perfect" |
| **Asset catalog** | What was generated, where saved, dimensions, format |
| **Cross-project patterns** | "Wellness brands: warm amber works 4/5 times" |

### Memory Queries (No Generation)

You can query your design history without generating anything:

```bash
# What did I use before?
/imagegen What style did I use for Labyrinth's hero image?

# Color history
/imagegen What color palettes have I used across all projects?

# Reuse a style
/imagegen Use the same style as my last OG image but in blue tones
```

### Setup

1. Create a NotebookLM notebook at [notebooklm.google.com](https://notebooklm.google.com)
2. Add the notebook ID to your `CLAUDE.md`:
```markdown
## Design Memory
- Notebook ID: <your-notebook-id-here>
```
3. The skill handles the rest — auto-saves after generation, auto-queries before.

> **No NotebookLM?** The skill falls back to local file storage at `~/.claude/design-memory/log.md` — still queryable within sessions, but without cross-session semantic search.

### Flow Example: Cross-Project Style Reuse

```
── Session 1 (March) ──────────────────────────────────────

  You: /imagegen Hero image for Labyrinth wellness app

  [0. Memory]  → No records yet (first use)
  [1. Context] → Reads tailwind: primary #C4A235, bg #FDFBF7
  [3. Prompt]  → "Meditation scene, golden hour, amber tones..."
  [4. DALL-E]  → Generates 1536×1024 hero ✅
  [7. Memory]  → Saves: Labyrinth / hero / #C4A235 / photorealistic / accepted

── Session 2 (April) ──────────────────────────────────────

  You: /imagegen create hero for CatsIO in Labyrinth's style

  [0. Memory]  → Recalls: "Labyrinth: photorealistic, amber #C4A235,
                 golden hour. User accepted. Reuse: HIGH."
  [3. Prompt]  → Adapts Labyrinth style → CatsIO colors (#FF6B35)
  [4. DALL-E]  → Generates matching hero ✅
  [7. Memory]  → Saves: CatsIO / hero / derived from Labyrinth style

── Session 3 (May) ────────────────────────────────────────

  You: What colors did I use?

  [0. Memory]  → Returns:
                 Labyrinth: #C4A235, #FDFBF7, #2D2A1E
                 CatsIO:    #FF6B35, #1A1A2E, #F5F5F5
                 (no generation needed)
```

---

## Design Intelligence

The skill applies professional UI/UX rules automatically:

### Color & Contrast (WCAG AA)
- 4.5:1 minimum contrast for text overlay areas
- Brand palette consistency across assets
- Dark mode compatibility consideration

### Composition
- Rule of thirds for focal elements
- 10-15% safe margins for platform cropping
- Designated text overlay zones
- Mobile-first: works at 375px width

### Style Matching by Product Type

| Product | Style | Colors |
|---------|-------|--------|
| Wellness/Health | Soft, organic, minimal | Warm amber, sage, cream |
| Fintech/Finance | Clean, trustworthy | Cool blue, navy, silver |
| E-commerce | Vibrant, lifestyle | Brand-led, balanced |
| SaaS/Tech | Modern, functional | Indigo, slate, neutral |
| Education | Friendly, accessible | Teal, orange, warm |
| Entertainment | Bold, immersive | High contrast, saturated |
| Food/Restaurant | Appetizing, warm | Red, orange, brown |
| Travel | Expansive, inspiring | Natural: sky, earth, water |

---

## Configuration

### Project-specific defaults

Add to your project's `CLAUDE.md`:
```markdown
## ImageGen Defaults
- Brand colors: #C4A235 (primary), #2D2A1E (secondary), #FDFBF7 (background)
- Style: minimalist, warm, organic
- Default format: WebP
- Default quality: HD
```

### Works with ui-ux-pro-max

This skill complements the [ui-ux-pro-max](https://github.com/ai-ux/ui-ux-pro-max-skill) plugin:
1. Use `ui-ux-pro-max` to generate a design system
2. Use `imagegen` to create assets matching that system

---

## Troubleshooting

<details>
<summary><strong>"codex: command not found"</strong></summary>

```bash
npm install -g @openai/codex
```
</details>

<details>
<summary><strong>"Not inside a trusted directory"</strong></summary>

The skill needs a git repo context. Either:
- Run Claude Code inside a git repo, OR
- Initialize one: `git init`
- The skill uses the `-C` flag to handle this automatically
</details>

<details>
<summary><strong>Auth errors / token expired</strong></summary>

```bash
# Re-authenticate
codex login

# Verify
cat ~/.codex/auth.json | python3 -c "
import json, sys
d = json.load(sys.stdin)
print(f'Auth mode: {d.get(\"auth_mode\", \"none\")}')
print(f'Has tokens: {bool(d.get(\"tokens\", {}).get(\"access_token\"))}')
"
```
</details>

<details>
<summary><strong>Image not generated / timeout</strong></summary>

DALL-E takes 30-60 seconds. The skill sets a 3-minute timeout.

If the image still doesn't appear, check:
```bash
ls -lt ~/.codex/generated_images/ | head -5
```
</details>

<details>
<summary><strong>Skill not loading</strong></summary>

- Verify file location: `ls ~/.claude/skills/imagegen/skill.md`
- Start a **new** Claude Code session (skills load at session start)
- Check permissions: `chmod 644 ~/.claude/skills/imagegen/skill.md`
</details>

See [docs/SETUP.md](docs/SETUP.md) for the full step-by-step setup guide.

---

## Contributing

Contributions welcome! Some ideas:

- [ ] Support for more models (Gemini Imagen, Stable Diffusion, Midjourney API)
- [ ] Figma MCP integration alongside Pencil
- [ ] Image editing (inpainting, outpainting)
- [ ] Batch generation from design system specs
- [ ] SVG/vector illustration generation
- [ ] A/B variant generation
- [ ] ComfyUI local generation fallback

---

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built by [Eren Lokman](https://github.com/erenlokman)

Powered by [Claude Code](https://claude.com/claude-code) + [Codex CLI](https://github.com/openai/codex) + [DALL-E 3](https://openai.com/dall-e-3) + [Pencil](https://pencil.evolveui.com/)
