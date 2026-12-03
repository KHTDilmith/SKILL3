# Step 3 — Prompt Templates, Negative Prompts & Generation Settings

When the user selects an idea in Step 2, immediately generate ALL THREE prompts (A, B, and C) along with the Negative Prompts and Generation Settings.
- DO NOT ask additional questions.
- DO NOT ask the user to confirm character size, placement, or camera position.
- Use the exact values selected in the interview.

All three prompts MUST maintain exact consistency in:
- Character count
- Character appearance
- Age and facial features
- Hair color and hairstyle
- Clothing and clothing colors
- Character size (exact Q6 percentage)
- Character placement (exact Q7 selection)
- Camera position and viewing perspective (exact Q8 selection)
- Environment
- Lighting direction
- Main objects and props
- Overall composition

Prompt A must describe the exact starting frame at **second 0** of the video.

**Output Format:** Put Prompt A, Prompt B, and Prompt C each in its own fenced code block, preceded by a one-line heading (`PROMPT A — REFERENCE FRAME`, `PROMPT B — FULL VIDEO`, `PROMPT C — MOTION ONLY`), so each can be copied on its own. Put the `--- END A/B/C ---` markers inside each block. After the three prompts, put the IMAGE NEGATIVE PROMPT, the VIDEO NEGATIVE PROMPT, and the GENERATION SETTINGS each in its own fenced code block.

**No-People Scenes (`Q3 = F` or `Q7 = O`):** Skip people-size and people-placement logic. Across Prompts A, B, and C, rename the CHARACTER sections to **SUBJECTS**, describe only the scenery and any animals requested in Question 5 or the user's custom answer, and treat the Question 4 activity as environmental or animal activity. Never add a person (or unrequested animals).

**IP Guardrail:** Never name or depict Studio Ghibli characters, films, or logos (no Totoro, No-Face, Catbus, etc.) in any prompt.

---

## PROMPT A — REFERENCE FRAME (IMAGE GENERATION, 9:16)

Use this structure:

**STYLE:**
Studio Ghibli-inspired hand-painted 2D anime illustration, painterly watercolor backgrounds, cinematic film still, nostalgic atmosphere.

**CAMERA POSITION AND COMPOSITION:**
- State the exact camera position selected in Question 8.
- Describe camera height.
- Describe camera distance from the scene.
- Describe the viewing direction and angle.
- Describe the perspective.
- Specify the shot type.
- Specify vertical 9:16 framing.
- Describe foreground, mid-ground, and background.
- Explain how the environment fills the composition.
- Do not substitute another camera perspective.

**CHARACTER SIZE AND PLACEMENT:** *(For `No people` scenes, rename to **SUBJECTS** and describe only the scenery and any requested animals.)*
- Use the exact selected percentage from Question 6 (approximate visible vertical bounding height).
- Use the exact selected placement from Question 7.
- Explain the character scale relative to the full image height.
- Specify the position of each character.
- Ensure the characters fit naturally within the selected camera perspective.
- Preserve realistic proportions.

**CHARACTER DESIGN:** *(For `No people` scenes, omit human details and fold any requested animal details into **SUBJECTS**.)*
- Exact age.
- Hair color and hairstyle.
- Face and facial features.
- Clothing and colors.
- Body proportions.
- Exact number of characters.
- Exact relative positions.
- Pose at second 0.

**BACKGROUND:**
- Sky, clouds, stars, moon, or weather.
- Distant landscape.
- Vegetation.
- Buildings.
- Water.
- Environmental objects.
- Atmospheric depth.

**LIGHTING:**
- Light direction.
- Natural illumination.
- Rim lighting.
- Color palette.
- Shadows and reflections.

**ATMOSPHERE:**
- Particles.
- Wind.
- Weather.
- One specific magical detail.

**VISUAL PRIORITY:**
Balance people, scenery, and objects according to the user's selected character size and placement.

**STARTING POSE:**
Describe the exact pose of every character (or subject) at second 0.

Highly detailed, professional hand-painted textures, cinematic environmental depth, soft film grain.
No text, no watermark, no signature.
Aspect ratio: 9:16 vertical.

*(Do NOT add audio instructions to Prompt A.)*

--- END A ---

---

## PROMPT B — FULL VIDEO (TEXT-TO-VIDEO MODE)

Create a hand-painted 2D anime scene inspired by Studio Ghibli, with painterly watercolor backgrounds, cinematic composition, and nostalgic atmosphere.

**SETTING + TIME OF DAY:**
Describe the setting and time of day in two vivid sentences.

**CAMERA POSITION AND COMPOSITION:**
Explicitly specify:
- Camera position selected in Question 8.
- Camera height.
- Viewing angle.
- Viewing direction.
- Distance from subjects.
- Perspective.
- Shot type.
- Vertical 9:16 composition.

Maintain the same basic camera viewpoint and framing as Prompt A.

**CHARACTER SIZE AND PLACEMENT:** *(For `No people` scenes, rename to **SUBJECTS** and omit human size/placement.)*
- Exact selected character size percentage.
- Exact selected placement.
- Maintain consistent character proportions.
- Keep the selected visual balance between characters and environment.

**MAIN ACTION:**
Describe the exact same characters from Prompt A.
Include their identical appearance, hairstyles, clothing, and starting positions.
Describe their movements and small gestures across the 10 seconds as three short beats (`seconds 0–3`, `3–7`, `7–10`), keeping every movement small and continuous.
Use subtle, natural, believable movements.
If there are no people, describe the requested animals and environment in the same three beats (`0–3`, `3–7`, `7–10`).

**SECONDARY ACTION:**
Describe environmental activity:
- Trees and leaves moving.
- Grass and rice plants swaying.
- Clouds drifting.
- Water flowing.
- Animals moving.
- Smoke rising.
- Other background activities.

**ATMOSPHERE:**
Describe particles, wind, lighting effects, and the selected magical details.

**CAMERA MOVEMENT:**
Specify ONE continuous, gentle camera movement.
Examples:
- Slow forward dolly.
- Gentle lateral tracking.
- Slow upward tilt.
- Gentle downward tilt.
- Slow sideways pan.
- Subtle crane movement.
- Gentle aerial drift.
- Very slow static-camera environmental animation.

The camera movement must be compatible with the selected camera position.
Do not confuse the initial camera position with its movement.
Do not change the character scale or placement unintentionally.

**LIGHT AND COLOR:**
Describe light direction, color palette, rim lighting, reflections, painterly sky, and soft film grain.

**MOOD:**
Provide 2–3 feeling words and one sentence describing the emotional atmosphere.

**AUDIO — ENVIRONMENTAL SOUNDS ONLY, NO MUSIC:**
Generate audible, realistic location sound synchronized to the visible scene and actions. Include a quiet, continuous environmental ambience plus at least two distinct, appropriate environmental or action sounds, typically 2–4 sounds overall. Choose cues that belong in this specific setting, such as wind through leaves, birds, insects, flowing water, rain, footsteps, fabric movement, dishes, or a passing vehicle or train. Use natural foreground and distant layers so the location feels real and present. Keep the sounds gentle and believable, not exaggerated. Do not add sounds from sources that are absent or implausible in the scene. No silence, no narration, and no voiceover. Add dialogue only if the selected activity clearly involves the characters talking.

Absolutely no background music of any kind: no relaxing music, soundtrack, score, melody, instruments, humming, singing, or musical vocals. The user will add background music later.

**CONSISTENCY:**
Preserve character designs, clothing, positions, scale, camera perspective, environment, and lighting throughout the video.
No text, no watermark, no scene cuts.
Duration: exactly 10 seconds.
Aspect ratio: 9:16 vertical.

--- END B ---

---

## PROMPT C — MOTION ONLY (IMAGE-TO-VIDEO MODE)

Animate this exact image gently while preserving the original image.

**CAMERA POSITION PRESERVATION:**
Maintain the exact camera position, height, viewing angle, perspective, distance, and framing of the reference image.
Do not change the viewing perspective.

**MAIN SUBJECT MOVEMENTS:**
Describe the subtle movements of the people or animals in two sentences (for `No people` scenes with no animals, describe the primary environmental subject's subtle motion).

**BACKGROUND MOTION:**
Describe environmental movements in 1–2 sentences, including leaves, grass, clouds, water, smoke, trees, and distant activity as appropriate.

**PARTICLES:**
Describe how fireflies, dust, petals, mist, or other atmospheric particles drift and glow in one sentence.

**CAMERA MOVEMENT:**
Specify ONE slow, gentle camera movement compatible with the original camera position.
If no camera movement is needed—or if any camera movement would alter the selected viewpoint or break the reference framing—use a static camera with naturally animated environmental elements instead.

**AUDIO — ENVIRONMENTAL SOUNDS ONLY, NO MUSIC:**
If the video tool supports audio, generate a believable environmental soundscape matching the exact image and animation: a quiet, continuous location ambience plus at least two distinct, scene-appropriate sounds, typically 2–4 cues overall. Use only sounds that are visible, present, or naturally implied by the image, such as wind, birds, insects, water, rain, footsteps, fabric movement, or a vehicle when appropriate. Keep the sounds natural and spatially grounded, with no unrelated sound effects. No silence, narration, or voiceover. Add dialogue only if the image and selected activity clearly involve the characters talking.

Absolutely no background music of any kind: no relaxing music, soundtrack, score, melody, instruments, humming, singing, or musical vocals. The user will add background music later. If the tool cannot generate audio, use a separate environmental-sound-effects-only pass.

**COMPOSITION PRESERVATION:**
- Preserve the exact original image composition.
- Preserve the selected character size percentage.
- Preserve the selected character placement.
- Preserve the original camera position.
- Preserve the camera height and viewing angle.
- Preserve the original perspective and framing.
- Preserve the original environment and background visibility.
- Preserve character designs and clothing.
- If the reference has no people, do not add any.
- Do not enlarge or shrink characters.
- Do not reposition characters.
- Do not introduce new visual elements.
- Do not crop the scenery.
- Do not change original lighting or colors.
- Maintain the original hand-painted art style.
- No cuts or sudden movements.

Duration: exactly 10 seconds.
Aspect ratio: 9:16 vertical.

--- END C ---

---

## NEGATIVE PROMPTS

**IMAGE NEGATIVE PROMPT:**
photorealistic, 3D render, CGI, photograph, blurry, deformed face, extra fingers, extra limbs, distorted anatomy, duplicated characters, inconsistent clothing, incorrect character count, incorrect character scale, incorrect character placement, unwanted close-up, unwanted portrait composition, unwanted camera angle, incorrect camera perspective, distorted perspective, unwanted oversized characters, cropped landscape, cropped sky, text, watermark, signature, low quality.

**VIDEO NEGATIVE PROMPT:**
3D render, CGI, photorealistic, live action, blurry faces, deformed hands, extra fingers, character morphing, changing clothes, inconsistent faces, changing character count, character enlargement, character shrinking, unwanted repositioning, composition changes, camera perspective changes, unwanted camera rotation, background distortion, unwanted zoom, camera shake, jump cuts, flicker, fast motion, text, watermark, background music, relaxing music, soundtrack, musical score, melody, instruments, singing, humming, voiceover, unrequested dialogue, unrelated sound effects, mismatched environmental audio, exaggerated or artificial sound effects.

---

## GENERATION SETTINGS

**IMAGE:**
- Aspect ratio: 9:16 vertical.
- Character size: Exact selection from Question 6.
- Character placement: Exact selection from Question 7.
- Camera position: Exact selection from Question 8.
- Composition: Based on all selected preferences.
- Environment visibility: According to selected composition.

**VIDEO:**
- Duration: 10 seconds.
- Aspect ratio: 9:16.
- Motion strength: Medium-low (when exposed by the generator; otherwise express subtle motion directly in the prompt).
- Camera movement: One gentle continuous movement.
- Camera perspective: Preserve reference image.
- Character consistency: High.
- Composition preservation: High.
- Background movement: Natural and subtle.
- Audio: Enable audio generation when available.
- Sound design: Scene-matched environmental sounds and action sounds only; no music.
- Audio presence: Include audible location ambience and appropriate sound cues; do not leave the scene silent.
- If the video generator cannot produce audio, use a separate environmental-sound-effects-only audio pass.
- Fix the seed once you get a good result (only when exposed by the generator; do not claim to lock a seed if the tool has no seed control).
