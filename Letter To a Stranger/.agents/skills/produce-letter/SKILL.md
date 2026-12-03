---
name: produce-letter
description: >-
  Portable end-to-end production runbook for creating a YouTube Short and
  Facebook Reel for "Letters to a Stranger" (Type 05 Whisprs Lo-Fi Anime style)
  using ElevenLabs soft British George narration (eleven_v3 + "[soft, calm, quiet]"
  @ speed 0.96), vintage 16mm flickering dark film specks ("flies") + tactile grain
  overlay, locked background music, Remotion Letter-WhisprsTemplate + Letter-Thumbnail
  (1080x1920 cover), auto-generated YouTube Shorts & Facebook Reels upload details
  (README.md), and organized per-letter outputs. Activate whenever the user
  says "start", asks to create a new letter/video/Short, or resumes production in
  any folder or on a new machine.
---

# Produce a New Letter — Portable Runbook

This skill uses relative paths only and works from any directory or OS where the project is located.

## 0. Locate Project & Preflight Check (Works on Any Machine)
1. Confirm the workspace root contains `letters/registry.json` and `video-engine/scripts/produce-letter.mjs`.
   - If the current workspace is NOT the project root, ask the user for the project folder path before making edits.
2. Verify prerequisites on a fresh/moved setup:
   - `video-engine/.env` exists and defines `ELEVENLABS_API_KEY` (never print or commit it; see `video-engine/.env.example` if missing).
   - `video-engine/node_modules/` exists; if missing, run `npm install` inside `video-engine/`.
   - `assets/music/everything-works-out-in-the-end.mp3` exists.
   - `produce-letter.mjs` automatically detects FFmpeg (`FFMPEG_PATH` → `PATH` → WinGet on Windows → Remotion's bundled compositor binary).

## 1. Check Next Episode Number
Read `letters/registry.json` to get `nextLetterNumber` (e.g., `7` → label `LETTER 07`, folder `letter-07`) and avoid repeating past titles/themes.

## 2. Script Guidelines & Approval Checkpoint
- Ask if the user has a topic/idea for `LETTER XX`, or propose 2–3 original 6-line monologue ideas immediately.
- **Format:** 100% English, intimate second-person or first-person philosophical reflection ("letter to a stranger"), **6 beats, ~45–55 words, ~22–26s total**.
- **Line 1:** ~10–12 words, spoken as ONE natural sentence (`tts`) and visually split on screen into `display` + `displaySecondHalf` (`splitRatio: 0.44`).
- **Lines 2–6:** 5–10 words each so centered italic `Kalam` text stays clean on 1–2 lines. Short, punchy contrast or reflection lines hit hardest.
- **Delivery cues:** `produce-letter.mjs` automatically prepends `[soft, calm, quiet]` on `eleven_v3` so every line is spoken softly from the chest. Use `...` sparingly in `tts` (mainly Lines 5–6 for unhurried cadence); do not put manual `[whispers]` tags inside `letter-XX.json` unless overriding a specific line.
- **Checkpoint:** Pause for the user's approval (or edits) on the 6-line script before moving on.

## 3. Image Prompt Style Guide (6 Prompts, 9:16 Vertical — `@Whisprs` Aesthetic)
Once the script is approved, output **6 numbered prompts** matching Scenes 1–6:
- **Required style suffix for every prompt:**
  `90s retro lo-fi anime aesthetic, vintage Korean manhwa cel-shaded illustration, clean ink lineart, faded matte analog color palette, subtle vintage film grain, quiet nostalgic atmosphere, clean uncluttered space in the center for text, 9:16 vertical portrait, no text, no watermark`
- **Color & Emotional Progression Across the 6 Scenes (learned from `@Whisprs`):**
  - Do NOT make all 6 scenes pitch-black; vary the matte sky/lighting across **moody slate-teal night → dusty indigo moonlight → warm amber bedside/train-window sunset → peaceful golden/sunrise horizon on Scene 6**. Faded matte midtones make the flickering dark vintage film specks ("flies") and analog grain pop naturally just like `@Whisprs`.
  - Alternate framing between **solitary relatable human silhouettes/profiles** (bus stop, train window, bicycle at sunset, bedroom lamp, walking away) and **quiet expansive places** (moonlit beach, twilight rooftop, peaceful hillside).
- **Checkpoint:** Wait for the user to provide the 6 images (uploaded files or a local folder path).

## 4. Place the 6 User Images
Copy the 6 images in scene order as `s1.<ext>`–`s6.<ext>` (matching their real `.png` or `.jpg` extension) into BOTH:
- `assets/letters/letter-XX/`
- `video-engine/public/letters/letter-XX/`

*(Note: `produce-letter.mjs` also auto-syncs missing `public/letters/letter-XX/` images from `assets/letters/letter-XX/` if needed.)*

## 5. Create Episode Config (`letters/letter-XX.json`)
Copy the structure from [examples/letter-template.json](./examples/letter-template.json) (or the latest `letters/letter-*.json`):
- Set `letterNumber`, `letterLabel` (`"LETTER XX"`), `slug`, `title`, and exact image extensions (`s1.png` / `s1.jpg`).
- Default `musicTrack`: `"assets/music/everything-works-out-in-the-end.mp3"` (or `"assets/music/whisprs-bed-01-vocal-hum.mp3"`) with `"musicStartOffsetSec": "auto"`.
- Default `pauseAfter` cadence across the 6 lines: `[0.85, 0.85, 1.45, 0.95, 1.65, 2.10]` (smooth reflective pauses between lines + lingering `2.10s` warm piano ring-out on the final frame).
- **Mandatory Packaging Fields (Thumbnail + YT/FB Upload Details):**
  - `thumbnail`: `{ "scene": 1, "headline": "Short 2-Line\nHook Title", "subline": "quiet emotional kicker..." }` — used by Remotion's `Letter-Thumbnail` composition to render `out/letter-XX-<slug>/thumbnail.png` (`1080×1920`).
  - `upload.youtube`: `{ "title", "description", "hashtags", "tags", "pinnedComment" }` — SEO + emotional hook tailored to the episode.
  - `upload.facebook`: `{ "caption", "hashtags", "firstComment" }` — scroll-stopping Facebook Reels caption + engagement comment.

## 6. Run the Universal One-Command Producer
Run from the project root using relative paths (use `BypassSandbox: true` when network access for ElevenLabs or system Node/FFmpeg is restricted by the sandbox):

- **PowerShell (Windows):**
  ```powershell
  cd video-engine; node scripts/produce-letter.mjs ../letters/letter-XX.json
  ```
- **Bash / Zsh (macOS / Linux):**
  ```bash
  cd video-engine && node scripts/produce-letter.mjs ../letters/letter-XX.json
  ```

### Helpful Iteration Options (0 Extra ElevenLabs Credits)
- **Audio-only preview:** Append `--audio-only` to generate/mix voice + music stems without rendering video yet.
- **Thumbnail & upload details only:** Append `--packaging-only` to regenerate `thumbnail.png` and `README.md` in seconds without re-rendering video or calling ElevenLabs.
- **Tweak pauses/music/text:** Re-run the command; cached raw MP3s in `video-engine/tmp-letter-XX/` are reused automatically (and auto-invalidated if `voiceId` or `speed` changes).
- **Re-roll one line's voice take:** Delete only `video-engine/tmp-letter-XX/sN.mp3` and re-run.

## 7. Verify, Update Registry & Deliver (Video + Thumbnail + YT/FB Details)
1. Confirm all outputs exist inside `out/letter-XX-<slug>/`:
   - Final MP4: `out/letter-XX-<slug>/letter-XX-<slug>.mp4`
   - Thumbnail PNG (`1080×1920`): `out/letter-XX-<slug>/thumbnail.png`
   - Upload Details Markdown: `out/letter-XX-<slug>/README.md`
   - Audio Stems: `out/letter-XX-<slug>/stems/`
2. Confirm producer output reports loudness `~-15.0 LUFS` and True Peak `<= -1.5 dBTP`, and visually inspect `thumbnail.png` to confirm clean framing and legibility.
3. Add the completed episode entry to `letters/registry.json` and increment `nextLetterNumber`.
4. Share clickable `file:///` links to the **Final MP4**, **Thumbnail PNG**, **Upload Details (`README.md`)**, and **Stems** — AND include the ready-to-copy **YouTube Shorts** (Title, Description, Tags, Pinned Comment) and **Facebook Reels** (Caption, First Comment) details directly in your final delivery reply.

## Locked Channel Rules (Reverse-Engineered from `@Whisprs` — Do NOT Break)
- **Heart-Hitting Voice (`@Whisprs` Soft British Profile, `~103–110 Hz`):**
  - **Default (100% Free-API Compatible):** ElevenLabs **George — Warm, Captivating Storyteller** (`JBFqnCBsd6RMkjVDRZzb`, British RP male), `eleven_v3`, automatic `"[soft, calm, quiet]"` prefix, `{ stability: 0.50, similarity_boost: 0.78, style: 0.00, use_speaker_boost: false, speed: 0.96 }`.
  - **Optional Paid-Plan Shared Library Twin (`voiceId` override):** **Oliver — Warm Neutral British** (`ESDuPqgyZIDDVZTlIrH7`) or **Adam Stone** (`NFG5qt843uXKj4pFvR7C`).
  - **Polish & Zero Warping:** **NEVER pitch-shift or tempo-warp.** Apply warm velvet close-mic EQ (`60 Hz HPF`, `+1.8 dB @ 145 Hz` chest warmth, `-1.2 dB @ 3.2 kHz` presence soften, `-3.2 dB @ 5.0 kHz` velvet lo-fi rolloff, gentle de-ess, `2.2:1` comp).
- **Music & Mix:** `assets/music/everything-works-out-in-the-end.mp3` (backup: `assets/music/whisprs-bed-01-vocal-hum.mp3`), warm enveloping balance (`-15.0 LUFS`, `LRA ~3.5 LU`, `<= -1.5 dBTP` True Peak).
- **Visuals (`LetterWhisprsTemplate.tsx`):**
  - Hard-cut 6-scene retro-90s anime with **cinematic Ken Burns motion** (alternating slow `1.055 ↔ 1.14` push-in/pull-out zoom + `±14–24px` smooth directional camera pan active immediately from Frame 0 with zero edge exposure), faded 90s celluloid matte lift, and `10fps` subtle lamp micro-flicker.
  - **Signature `@Whisprs` Vintage Film Dust & "Flies" Effect (`VintageFilmSpecksOverlay`):** Tactile `0.15` monochromatic celluloid grain + deterministic 10–15fps flickering dark organic film specks, winged lint flecks, soft out-of-focus projector smudges, and rare fine hairlines that dance across the frame (avoiding the center quote zone) so illustrations feel nostalgic and alive.
  - Centered italic `Kalam` text (`48px`, `#F8F7F4` + dark stroke), top-left `LETTER XX`, bottom `LETTERS TO A STRANGER` watermark inside Shorts safe zones.
