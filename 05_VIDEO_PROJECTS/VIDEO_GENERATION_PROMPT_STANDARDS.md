# Video Generation Prompt Standards — Future Minds

## Status and scope
These are mandatory production rules for all Future Minds educational video scenes unless the owner explicitly changes a requirement. Apply them to every static-image prompt and every video-generation prompt. Scene-specific requirements must be written explicitly in the prompt; do not rely on implication, visual guesswork, or prior prompts.

## Required workflow and approval gates
1. Review the learning objective, storyboard, approved reference assets, and scene continuity before drafting.
2. Create one complete static-image prompt first.
3. Wait for the user to generate and share the static image.
4. Critically inspect the image against the written prompt and subject-matter accuracy. Identify concrete defects and corrections.
5. Do not write the video-generation prompt until the user explicitly approves the static image.
6. Write the video prompt against the exact approved image. Specify duration, aspect ratio, resolution, camera, dialogue, timing, movement, object continuity, audio, text, branding, negative constraints, and final-frame requirements.
7. Wait for the generated video, inspect it critically, and identify errors before proceeding to the next scene.
8. Never assume approval, skip a gate, or claim that generated content followed the prompt without checking.

## Mandatory contents of every prompt
Include every applicable item directly in the written prompt:
- Scene ID, title, learning objective, duration, aspect ratio, target resolution, and frame rate when relevant.
- Exact approved reference assets and identity-preservation requirements.
- Character count, identity, clothing, pose, expression, gaze, hand placement, and allowed/prohibited movement.
- Classroom/background identity, camera angle, shot size, framing, perspective, lighting, furniture and prop constraints.
- Exact object geometry and physical dimensions, including width, height, length, thickness, section count, spacing, ratios, alignment, and shaded/selected regions.
- If measurements are part of the teaching objective, make the required measurement labels visibly present in the static image or explicitly schedule them as post-production overlays. Do not both require visible measurements and prohibit text in the same prompt. State exact label wording, units, placement, and which object/segment each label belongs to.
- Apply an explicit occlusion/visibility audit to every required label and object: no hand, arm, body, prop, border, watermark, UI badge, crop, or other element may cover any part of it. Keep labels in reserved clear zones, not merely near the correct object.
- For repeated labels (for example, one dimension label per section), specify the exact expected count and verify every instance individually. A label set is incomplete if even one required instance is missing or obscured.
- Specify character hand/arm placement relative to the diagram and labels. Keep pointing gestures in a separate clear area; never let a gesture overlap measurement brackets, text, section boundaries, or the model itself.
- Mathematical formulas and expected values where the scene teaches mathematics.
- Exact dialogue, language, pronunciation/delivery direction, audio constraints, and time-coded action/dialogue schedule. Use 500 ms beats when requested or useful; ensure the spoken line realistically fits the clip.
- On-screen text/captions policy, including what must not be generated and what will be composited in post-production.
- Logo and brand handling: use only the exact supplied asset; never redraw, approximate, misspell, or invent logos. State placement and whether compositing is required.
- Object continuity: what must remain unchanged, what may move, and what must never happen.
- Negative instructions for common generation failures.
- Explicit final-frame requirements and a measurable validation checklist.

Do not omit relevant requirements for brevity. If a critical detail is unknown or ambiguous, ask one focused question instead of assuming.

## Dialogue-to-action synchronization

For every speaking character, synchronize lip movement, facial expression, gaze, head movement and gestures to the exact spoken words—not merely to an independent timestamp track.

- Build one unified time-coded performance timeline. Each row must contain the exact spoken phrase, its mouth/lip action, gaze target, hand/arm action, and the start/end of that action.
- Anchor each gesture to a spoken keyword or phrase. Example: the hand begins indicating the upper object as the character says “twelve centimetres”, emphasizes its relevant feature on the key noun/number, and settles before the next phrase.
- Do not start a gesture early, continue it after the related phrase, or move to the next object before the dialogue introduces it.
- Use natural speech-rate timing and allow brief pauses. Do not force a long sentence into arbitrary 500 ms word slots or let a timestamp override the actual spoken phrase.
- Keep the voice track and body performance on one continuous timeline. Lip sync must match every spoken word; no silent mouth movement, delayed speech, premature gestures or unrelated hand movement.
- When exact phoneme-level lip synchronization is unreliable, prioritize accurate complete-phrase synchronization and restrained gestures over excessive choreography.
- Include a final sync audit: compare every spoken phrase with the corresponding gesture onset, emphasis and release. Reject clips where gesture meaning leads, lags or conflicts with the dialogue.

## Natural character performance and gesture direction

Every video prompt must describe purposeful, natural character behavior rather than only saying “move naturally” or freezing characters in place.

- Specify the exact character who moves, which hand/arm moves, the starting pose, target area, movement path, timing, and ending pose.
- Tie gestures to the spoken teaching point: indicate the relevant object first, emphasize the relevant feature, then return to a relaxed teaching pose.
- Use controlled shoulder, elbow, forearm, wrist, head, eye and facial movements appropriate to the action. Avoid robotic stillness and exaggerated acting.
- Keep gestures anatomically plausible, with stable hand shape, correct finger count, natural wrist angles and no duplicated or morphing limbs.
- Define the non-moving hand and body posture where needed; specify what students do while the teacher speaks.
- Maintain natural eye contact with learners for most of the explanation, with brief purposeful glances towards the teaching aid.
- Keep hands, arms, body and props outside reserved text, measurement-label, bracket and diagram zones. Gestures must never occlude critical instructional content.
- Include a time-coded gesture plan aligned with dialogue. Do not leave gesture timing to the video model's guess.
- State the final pose and ensure the final frame remains compositionally clear.
- If the approved still image contains a gesture that must change, explicitly describe a smooth transition from that exact starting pose; do not invent a different starting pose.

## Geometry and mathematical validation
- Write physical dimensions explicitly in the prompt; do not describe only relative sizes.
- Include calculations and derived dimensions, not just the final appearance.
- State the intended ratios and alignment.
- Keep camera perspective from distorting measurable comparisons; prefer straight-on views for geometry.
- Verify the generated result using measurable pixel proportions when possible. A prompt is not proof that the image model obeyed exact dimensions.
- For fraction models, keep the complete defined whole visible and divide it into equal parts. Never call unequal regions quarters.
- Separate source facts, calculations, and visual approximations. If image-generation tools cannot guarantee exact geometry, disclose that limitation and require inspection/correction.

## Brand, character, and asset fidelity
- Use only owner-approved Future Minds reference images for recurring teacher, students, classroom, and logo.
- Preserve recognizable character identity and approved clothing.
- Do not add people, furniture, props, logos, text, or decorative elements unless explicitly specified.
- If exact logo reproduction is unreliable, leave the logo area clean for post-production placement rather than generating an approximation.
- Keep student uniform logos out of generated output unless the exact supplied artwork can be placed reliably; otherwise leave the uniform unchanged for compositing.

## Technical and delivery checks
- Check actual output duration, resolution, aspect ratio, frame rate, visible artifacts, text, logo fidelity, audio/dialogue, character movement, and object continuity.
- Report actual properties, not requested properties, and distinguish verified observations from items that cannot be assessed.
- Never mark audio as correct from silent visual inspection.
- Do not proceed to the next scene until the current scene has passed the agreed review.

## Current Scene 3 geometry reference — Grade 5 Fractions
For the comparison scene in project `FM-MATH-G05-FRAC-001`:
- Long whole: 12 cm × 2 cm.
- Four equal sections: each 3 cm × 2 cm.
- Short whole: 8 cm × 2 cm.
- Four equal sections: each 2 cm × 2 cm.
- Both strips have the same height and are aligned at their left edges.
- Long-to-short total length ratio: 12:8 = 3:2 = 1.5:1.
- Long-strip shaded quarter: 3 cm × 2 cm.
- Short-strip shaded quarter: 2 cm × 2 cm.
- The long shaded quarter must be 1.5 times as wide as the short shaded quarter.
- Keep all strip boundaries and all eight sections visible; do not use perspective distortion.
- Add measurement labels and fraction notation in post-production if exact text generation is unreliable.

## Owner preference
The owner expects critical review before prompts, complete written specifications, explicit clarification rather than assumptions, and a static-image approval gate before any video prompt.


## Physical chalkboard teaching and handwritten takeaway
When the owner requests a teacher to erase, redraw, or write a takeaway on a chalkboard, these are physical on-camera actions—not digital transitions or generated overlays.

- Show the teacher physically holding and using a chalkboard duster to erase the specified chalk marks. Preserve the outer boundary or other elements explicitly designated to remain.
- Show the teacher physically drawing each new line with chalk contacting the board. Lines must appear progressively from the chalk tip; do not use automatic morphing, dissolves, instant replacement, or floating graphic animation.
- Keep the camera locked and frame the full teaching area and the teacher's writing hand. Do not let the teacher's body obscure the diagram or written content.
- If a takeaway must be written freshly, show the teacher writing every requested word on the board in chalk, in the correct order, with visible hand/chalk contact. Do not pre-place the text, animate it digitally, or substitute subtitles.
- Reserve a clearly visible board area for the takeaway before the scene starts. Keep the final mathematical model visible while the teacher writes the takeaway in a separate clear area.
- Specify exact board wording, line breaks, capitalization, punctuation, and writing order. Check spelling and mathematical accuracy.
- Keep the physical writing pace plausible and legible. If the requested amount of erasing, redrawing, explanation and handwriting cannot fit the clip duration, flag the timing conflict and request a longer duration or reduce the on-screen writing; never force implausibly fast handwriting.
- Synchronize speech and chalk actions in one unified timeline. The teacher should say the relevant phrase as she writes or indicates it; no independent dialogue and gesture tracks.
- Final audit: verify the unequal model was erased, the equal model was physically redrawn as exactly four equal parts, one part is shaded, all takeaway words were physically written, and the finished board is readable.
