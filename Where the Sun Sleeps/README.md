# Where the Sun Sleeps

Hand-painted Studio Ghibli-inspired relaxing anime video prompts (`10s`, `9:16` vertical, ambient environmental sound only — no generated music).

## Copy-Paste Master Prompt (For Any Chatbot)
- **Full v4.1 Ghibli Director Master Prompt:** [master-prompt.md](./master-prompt.md)

## Agent Skill & References
- **Skill (`ghibli-director`):** [.agents/skills/ghibli-director/SKILL.md](./.agents/skills/ghibli-director/SKILL.md)
- **8-Question Interview Guide:** [interview-questions.md](./.agents/skills/ghibli-director/references/interview-questions.md)
- **Prompt Templates, Negative Prompts & Settings:** [prompt-templates.md](./.agents/skills/ghibli-director/references/prompt-templates.md)
- **Standalone Master Prompt Mirror:** [master-prompt-v4.1-full.md](./.agents/skills/ghibli-director/references/master-prompt-v4.1-full.md)

## How It Works (Quick Reference)
1. **Interview:** the bot asks all 8 questions once (time, setting, people, activity, extras, people size %, people placement, camera position), or honors pre-supplied answers right away. Partial or "surprise me" replies are filled in and printed as `(assumed)` in a recap line.
2. **10 scene ideas:** one line each (who + where + doing what + one cinematic detail).
3. **Three prompts:** A (reference image), B (text-to-video), C (image-to-video, motion only), plus negative prompts and settings, each in its own code block.

## Prerequisites
None — 100% pure prompt-builder workflow; works in any AI agent or web chat on any machine.
