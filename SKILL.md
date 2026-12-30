# Zelva-Style Animated Shorts

Plan and produce original vertical (9:16) animated story Shorts and reels using
the "Zelva grammar": flat, hand-drawn 2D characters living inside a painted,
3D-lit world, edited fast, narrated, with word-by-word captions.

> **Originality rule.** This skill teaches a general visual grammar — timing,
> camera behaviour, composition. It is not affiliated with Zelva Studio.
> Always invent your own characters, stories, dialogue and artwork. Never copy
> another channel's characters, frames, scripts or style text.

## When to use this skill

- The user wants a narrated animated story reel/Short (roughly 20–100 seconds).
- Genres that fit best: Hindi moral stories, family emotion (maa–beta,
  papa–beti), romantic mini-stories, true-story / strange-fact / what-if Shorts.
- The user asks for a "Zelva style" video, a beat sheet, shot list, or prompts
  for an AI video model in this look.
- For still illustrations or sketchbook reveals, use the DreamVerse anime
  illustration skill instead. Combine both when a story opens on a sketchbook
  page and then dives into the animated world.

## The look (summary)

Full reusable wording lives in [Style block](references/style-block.md).
In short:

- Characters are flat 2D: clean hand-inked outlines, flat colour fills, simple
  expressive faces, slightly wobbly line quality so it feels drawn by hand.
- The world behind them is painted and dimensional: soft gradients, one clear
  light source, long shadows, atmospheric depth (haze, dust, light shafts).
- One strong colour accent per scene (a red umbrella, a yellow lamp) so the
  eye lands instantly at phone size.
- No text, watermark or logo inside generated frames. Captions are added in
  editing, where the words stay correct.

## The grammar (timing and camera)

These numbers are the heart of the style. Respect them.

- **New composition every 2–3 seconds.** If a shot sits still longer, cut,
  punch in, or change angle. Energy comes from cutting, not from drifting.
- **Camera: hold → burst → hold.** The camera rests, makes ONE fast move
  (push-in, whip pan, arc, tilt), then rests again. A burst crosses a room in
  about 3–5 seconds; a whip lasts a fraction of a second.
- **Never drift.** Slow constant zooms and floating pans kill the style. If the
  camera moves, it moves with intent, then stops.
- **First second is the hook.** Open on the most emotional or strange image,
  with narration starting at 0.0s. No logos, no slow fade-ins.
- **End on a held reaction.** The last 1–2 seconds hold a face or a wide shot
  so the moral/emotion lands and the loop feels clean.

## Workflow

Work in this order. Show the user each stage briefly; do not skip to video
prompts before the beat sheet exists.

### 1. Story beat (one sentence)

Reduce the idea to: *who* wants *what*, what goes wrong, what changes.
One protagonist, one emotional turn. If it needs two turns, it is two Shorts.

### 2. Narration script

- Write for the ear: short sentences, spoken Hindi (or Hinglish) for Ravi's
  audience, one idea per sentence.
- Roughly 150–160 words per minute of narration. A 40-second Short needs
  about 100 words; a 90-second Short about 230.
- Sentence 1 is the hook: a question, a shock, or the ending shown first.
- End with one line the viewer can repeat — the moral or the emotional punch.
- Keep dialogue rare; the narrator carries the story, characters react.

### 3. Beat sheet with timings

Use [Beat sheet template](references/beat-sheet-template.md).

- One row per shot: time range, narration line, shot size, camera behaviour,
  what is on screen, emotion.
- Shot sizes rotate: wide (place) → medium (action) → close-up (feeling).
  Never three of the same size in a row.
- Mark every camera burst with its direction and duration.
- Total the timings and check against the target length before prompting.

### 4. Character and set references

Before any video prompt, lock the look with still images:

- **Character sheet** per character: front, side, three expressions, one
  identity detail (a scarf colour, a hairpin, a patched kurta) reused in
  every shot so the audience recognises them instantly.
- **Set sheet** per location: the empty room/street/field in the scene's
  lighting, no characters.
- **Look frames**: 2–3 finished frames from key beats (hook, turn, ending).
- Generate these with `media.image_gen`, vertical, using the style block.
  Reuse them as references for every clip so faces and places stay consistent.

### 5. Per-clip video prompts

Use [Video prompt template](references/video-prompt-template.md). One prompt
per beat-sheet row (or per merged pair of very short rows). Each prompt states,
in order: the action, the camera behaviour (hold/burst/hold with timing), the
style block, the light, and what to avoid (extra fingers, morphing faces,
text, watermark, camera drift, 3D-render look for characters).

Generate clips with `media.generate_video`, vertical 9:16, passing the
character/set reference images. Keep each clip 3–6 seconds; long clips drift.

### 6. Captions, music, SFX

- **Word-by-word captions**, bottom third, bold, high contrast, 2–4 words on
  screen at a time, the spoken word highlighted. Hindi in Roman script for
  Ravi's audience unless he asks for Devanagari.
- Music: one simple emotional loop under everything, ducked under narration.
  Piano/flute for family and romance; a soft pulse for strange-fact stories.
- SFX as punctuation only: a door, rain, a heartbeat at the turn. Silence for
  half a second before the final line makes it land harder.

### 7. Assembly checklist

- [ ] Narration starts at 0.0s, hook image on screen in the first second.
- [ ] No shot longer than ~3s without a cut or a camera burst.
- [ ] Character identity detail visible in every shot.
- [ ] Captions match narration word for word.
- [ ] Final reaction held 1–2s; last frame loops cleanly to the first.
- [ ] Export vertical 1080×1920, cover frame saved beside the video.

### 8. Title, caption, hashtags

- Title: 5–9 words, the hook or the moral, one emoji at the end.
- Caption: one line retelling the turn, one easy question for comments.
- 5–8 specific hashtags (e.g. #hindimoralstory #animatedshorts #maabeta
  #storyreels #dreamverse). Avoid generic #viral/#explore.
- Offer posting only after the user approves the exact video and caption.
  Never post to @dreamverse_2013 without explicit approval.

## Quality checklist (before presenting)

- Look at frames from the hook, the turn and the ending. Check faces, hands,
  the identity detail, and that no unwanted text appeared.
- If a beat is missing or a face changed, call it a draft, name the problem,
  and offer one clear fix instead of presenting it as finished.
- Keep each Short's files together: script, beat sheet, references, clips,
  final video, cover, caption — one folder per story.

## Story recipes

Genre-specific structures and original example beats are in
[Story recipes](references/story-recipes.md). A complete worked example —
a 30–45s Hindi moral mini-story with full beat sheet — is in
[Example: The Last Roti](examples/example-last-roti.md).
