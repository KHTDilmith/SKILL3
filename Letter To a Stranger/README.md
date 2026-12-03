# Letter To a Stranger

Type 05 Whisprs lo-fi 90s anime YouTube Shorts using ElevenLabs raw Brian narration, locked background music, and the Remotion `Letter-WhisprsTemplate`.

## Copy-Paste Master Prompt (For Any Chatbot)
- **Letters to a Stranger Script & Prompt Builder:** [master-prompt.md](./master-prompt.md)
  - Flow: approved 6-line script (`45–55` words) → 6 image prompts (`9:16`, verbatim style suffix) → validated `letter-XX.json`.

## Agent Skill & Templates
- **Skill (`produce-letter`):** [.agents/skills/produce-letter/SKILL.md](./.agents/skills/produce-letter/SKILL.md)
- **Episode JSON Template:** [letter-template.json](./.agents/skills/produce-letter/examples/letter-template.json)

## Prerequisites (Any OS)
- The separate **Letters to a Stranger** production workspace (`letters/registry.json`, `video-engine/scripts/produce-letter.mjs`, and `assets/music/everything-works-out-in-the-end.mp3`)
- **Node.js** + `npm install` inside `video-engine/`
- **`ELEVENLABS_API_KEY`** defined in `video-engine/.env` (never commit this file or paste the key into chats)
- **FFmpeg** (auto-detected via `FFMPEG_PATH`, `PATH`, WinGet, or Remotion's bundled binary)

## Before You Render (Quick Checklist)
- `letters/letter-XX.json` is valid JSON with exactly 6 lines (`s1`–`s6`) and `display` text that matches `tts` word for word (allowing `\n` line breaks and optionally omitting `...` or trailing `.`).
- Six images saved as `s1.<ext>`–`s6.<ext>` (`.png` or `.jpg`, `9:16`, no readable text in the artwork) in `assets/letters/letter-XX/` (auto-synced to `video-engine/public/letters/letter-XX/` by `produce-letter.mjs`), with JSON `"image"` fields pointing to `"letters/letter-XX/s1.<ext>"` … `"letters/letter-XX/s6.<ext>"`.
- `ELEVENLABS_API_KEY` is set and the music file exists at the path in `musicTrack`; if either is missing, fix it first instead of rendering a partial video.
