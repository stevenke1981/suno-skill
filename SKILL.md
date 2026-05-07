# Suno Song Creator Skill

Generate songs on Suno.com using agent-browser automation. The user must be logged in to Suno (Pro plan recommended for longer songs and more generations).

## Trigger

When the user asks to:
- Create/generate a song on Suno
- Make music with AI
- Generate a children's song / 兒歌 / any song on Suno
- Use Suno to create music

## Prerequisites

- `agent-browser` installed globally (`npm i -g agent-browser`)
- User logged in to suno.com in Chrome (the skill uses `--auto-connect` to attach to the running session)
- Chrome must be running with remote debugging enabled OR use `--auto-connect` which auto-discovers it

## Workflow

### Step 1 — Open Suno Create Page

```bash
agent-browser --auto-connect open https://suno.com/create
agent-browser --auto-connect wait --load networkidle
agent-browser --auto-connect screenshot
```

### Step 2 — Snapshot to Get Element Refs

```bash
agent-browser --auto-connect snapshot -i
```

Key elements in Advanced mode (tab `e46` selected by default):
- `@e225` — Lyrics textbox (`Write some lyrics or leave blank for instrumental`)
- `@e226` — Styles textbox (comma-separated style tags)
- `@e80`  — Song Title textbox
- `@e41`  — Create song button

> **Note:** Refs change each session. Always snapshot first to get fresh refs. The lyrics box ref is the first `textbox "Write some lyrics..."`, style box is `textbox` with placeholder showing existing style tags, title box is `textbox "Song Title (Optional)"`.

### Step 3 — Fill Lyrics

```bash
agent-browser --auto-connect fill @<lyrics-ref> "<lyrics with [Verse]/[Chorus]/[Outro] tags>"
```

Suno supports structural tags:
- `[Verse 1]`, `[Verse 2]`
- `[Chorus]`
- `[Bridge]`
- `[Outro]`
- `[Instrumental]`

### Step 4 — Fill Style Tags

```bash
agent-browser --auto-connect fill @<style-ref> "<comma-separated style tags>"
```

Style tag examples:
- Children's song: `children's song, cute, playful, mandarin chinese, upbeat, bright melody, glockenspiel, acoustic guitar, cheerful`
- Pop ballad: `pop, emotional, female vocals, piano, strings`
- Rock: `rock, electric guitar, drums, male vocals, energetic`
- Classical: `classical, orchestral, cinematic, strings, piano`

### Step 5 — Set Title

```bash
agent-browser --auto-connect fill @<title-ref> "<song title>"
```

### Step 6 — Click Create

```bash
agent-browser --auto-connect click @<create-btn-ref>
```

### Step 7 — Wait and Confirm

Suno generates 2 versions simultaneously. Generation takes 30-120 seconds.

```bash
# Poll every 15 seconds (agent-browser wait times out at 25s)
for i in 1 2 3 4 5 6; do sleep 15; agent-browser --auto-connect screenshot; done
```

Check if song groups appear in the right panel with full controls (Play, Like, Share buttons) — this means generation is complete.

### Step 8 — Get Song URL

```bash
# Click on the song link from the snapshot
agent-browser --auto-connect click @<song-link-ref>
agent-browser --auto-connect wait --load networkidle
agent-browser --auto-connect get url
```

## Complete Example — Children's Song (兒歌)

This example was used to successfully generate 小兔子的森林朋友:

```bash
# 1. Open create page
agent-browser --auto-connect open https://suno.com/create
agent-browser --auto-connect wait --load networkidle

# 2. Snapshot to get refs
agent-browser --auto-connect snapshot -i

# 3. Fill lyrics (use actual refs from snapshot)
agent-browser --auto-connect fill @e225 "[Verse 1]
小兔子蹦蹦跳 跳進了森林裡
蝴蝶姐姐飛過來 說聲你好啊
小鳥哥哥唱著歌 歌聲真好聽
大家一起玩耍吧 多麼快樂啊

[Chorus]
森林裡面真快樂
朋友多多真幸福
一起跳舞一起唱
永遠是好朋友

[Verse 2]
小兔子蹦蹦跳 找到了新朋友
青蛙弟弟呱呱叫 歡迎你來玩
松鼠妹妹跑過來 帶來了松果
大家圍坐在一起 分享好食物

[Chorus]
森林裡面真快樂
朋友多多真幸福
一起跳舞一起唱
永遠是好朋友

[Outro]
太陽下山了回家啦
明天再來玩
拜拜拜拜再見啦
好朋友再見"

# 4. Fill style
agent-browser --auto-connect fill @e226 "children's song, cute, playful, mandarin chinese, upbeat, fun, bright melody, glockenspiel, acoustic guitar, cheerful"

# 5. Set title
agent-browser --auto-connect fill @e80 "小兔子的森林朋友"

# 6. Click Create
agent-browser --auto-connect click @e41

# 7. Poll for completion (6 × 15s = 90 seconds)
for i in 1 2 3 4 5 6; do sleep 15; agent-browser --auto-connect screenshot; done

# 8. Get the song URL
agent-browser --auto-connect snapshot -i | grep -A3 "小兔子"
# Then click the song link ref and get url
```

**Result:** https://suno.com/song/6a7c1deb-7ff9-4935-a01c-7edfee2393fc

## Tips & Troubleshooting

| Issue | Solution |
|-------|----------|
| `Create song` button stays disabled | Make sure lyrics OR style is filled in; the button needs at least one field |
| Refs are wrong (e.g. @e225 not found) | Always re-snapshot; refs change each session |
| `wait 30000` times out | Use `sleep 15` in shell loop instead; agent-browser default timeout is 25s |
| Song stuck generating | Suno queue can be slow; wait up to 3 minutes; refresh and check workspace |
| `--auto-connect` fails | Make sure Chrome is running; try `agent-browser --cdp 9222 snapshot` |
| Songs generate but are empty | Style tags conflict; try simpler style like `children's song, mandarin, upbeat` |

## Advanced: Custom Prompt (Simple Mode)

For Simple mode (no custom lyrics), click the `Simple` tab first:

```bash
agent-browser --auto-connect click @e45  # Simple tab
agent-browser --auto-connect snapshot -i
# Fill in the song description prompt instead of lyrics
```

## Song Structure Tags Reference

```
[Intro]          - Opening section
[Verse 1]        - First verse
[Pre-Chorus]     - Pre-chorus build-up
[Chorus]         - Main hook
[Verse 2]        - Second verse
[Bridge]         - Bridge/contrast section
[Outro]          - Ending
[Instrumental]   - Instrumental break
[Solo]           - Instrument solo
[spoken]         - Spoken word section
```

## Generated Songs Archive

| Date | Title | URL | Style |
|------|-------|-----|-------|
| 2026-05-07 | 小兔子的森林朋友 | https://suno.com/song/6a7c1deb-7ff9-4935-a01c-7edfee2393fc | children's song, mandarin, upbeat |
