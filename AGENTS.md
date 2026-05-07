# Suno Song Creator — Agent Instructions

This repository contains a browser automation skill for generating songs on [Suno.com](https://suno.com) using `agent-browser`.

## What This Skill Does

Automates the full song creation workflow on Suno:
1. Opens `https://suno.com/create` in the user's logged-in Chrome session
2. Fills in lyrics, style tags, and song title
3. Clicks Create and polls until generation completes
4. Returns the final song URL

## Prerequisites

- `agent-browser` installed: `npm i -g agent-browser`
- User logged in to suno.com in Chrome (Pro plan recommended)
- Chrome running (agent-browser uses `--auto-connect` to attach)

## Quick Start

```bash
# 1. Open Suno create page
agent-browser --auto-connect open https://suno.com/create
agent-browser --auto-connect wait --load networkidle

# 2. Get element refs (refs change each session — always snapshot first)
agent-browser --auto-connect snapshot -i

# 3. Fill in the form (use actual refs from snapshot output)
agent-browser --auto-connect fill @<lyrics-ref> "[Verse 1]\n小兔子蹦蹦跳..."
agent-browser --auto-connect fill @<style-ref> "children's song, mandarin chinese, upbeat, cheerful"
agent-browser --auto-connect fill @<title-ref> "我的歌曲標題"

# 4. Create
agent-browser --auto-connect click @<create-btn-ref>

# 5. Poll for completion (generation takes 30-120 seconds)
for i in 1 2 3 4 5 6; do sleep 15; agent-browser --auto-connect screenshot; done

# 6. Get song URL
agent-browser --auto-connect get url
```

See [SKILL.md](SKILL.md) for the complete reference including:
- Full workflow with exact element refs
- Style tag examples for different genres
- Song structure tags (`[Verse]`, `[Chorus]`, `[Bridge]`, etc.)
- Troubleshooting guide
- Archive of generated songs

## Key Conventions

- **Always snapshot before interacting** — element refs (`@e1`, `@e2`, …) are invalidated on each page load
- **Use `sleep` loops, not `agent-browser wait <ms>`** — agent-browser's default timeout is 25 seconds; use shell `sleep 15` loops to poll long-running generations
- **`--auto-connect`** attaches to the user's existing Chrome; no separate login step needed
- Suno always generates **2 versions** simultaneously

## Example: Children's Song (兒歌)

Generated 2026-05-07 — **小兔子的森林朋友**
- URL: https://suno.com/song/6a7c1deb-7ff9-4935-a01c-7edfee2393fc
- Style: `children's song, cute, playful, mandarin chinese, upbeat, glockenspiel, acoustic guitar`
