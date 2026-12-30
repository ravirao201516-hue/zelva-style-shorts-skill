# Video prompt template

One prompt per beat-sheet row (merge two very short rows into one clip only if
the camera behaviour stays identical). Keep clips 3–6 seconds. Pass the
character sheet, set sheet and look frame as reference images with every clip.

## Template

> Vertical 9:16 animated clip, [duration] seconds.
> **Action:** [who does what, one clear action, starting and ending pose].
> **Camera:** hold still, then one fast [push-in / whip pan left / arc right /
> tilt up] lasting about [0.5–1] second, then hold still again. No drifting.
> **Style:** [paste the style block from style-block.md, with this scene's
> light source and colour accent filled in].
> **Character:** [name + identity detail, unchanged].
> **Light:** [where the light comes from, what it touches].
> **Avoid:** text, watermark, logo, photorealism, 3D-rendered characters,
> extra fingers, morphing faces, busy background, slow zoom.

## Worked micro-example (original)

> Vertical 9:16 animated clip, 4 seconds.
> **Action:** A small boy with a mustard scarf stops at a puddle, sees a lost
> red wallet half-sunk in the water, and crouches toward it.
> **Camera:** hold on the puddle, then one fast push-in to the wallet,
> then hold.
> **Style:** flat 2D hand-drawn character with clean ink outlines and flat
> colour fills inside a softly painted dimensional street; warm evening
> light from a street lamp, long soft shadows, gentle haze; one strong
> colour accent: the red wallet.
> **Character:** Chotu, 8, mustard scarf, patched blue kurta, large
> expressive eyes.
> **Light:** amber street-lamp glow reflecting in the puddle.
> **Avoid:** text, watermark, photorealism, extra fingers, morphing face,
> slow zoom.

## Consistency rules

- Same identity detail, same outfit colours, same face in every clip.
- Same light direction within one location.
- If a clip comes back with a changed face or extra fingers, regenerate that
  clip only; do not rebuild the whole Short.
- Generate the hook clip and the final held reaction first — they carry the
  video. Fill the middle after.
