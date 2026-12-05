# Future Minds — Video Production Lessons Learned

**Scope:** Consolidated production lessons from the Grade 5 Maths *Fractions* episode, its image/video review cycles, chalkboard corrections, and the initial planning of *Angles as Turns*.

**Purpose:** Use this as a practical checklist for future Future Minds educational videos. These are lessons from the work and owner feedback to date; scene-specific requirements must still be written explicitly for each new project.

---

## 1. Production workflow: do not skip approval gates

1. Start with the learning objective and a raw script in clear bullet points.
2. Establish the episode structure before writing detailed timing: opening hook, concept explanation, learner interaction or example, recap/takeaways, and branded outro where appropriate.
3. Agree on the raw script before converting it into a detailed scene timeline.
4. Work one scene at a time.
5. Create the static reference image first. Do not write the video-generation prompt until the owner has reviewed and explicitly approved that image.
6. Inspect the generated still against the prompt, approved assets, educational accuracy, framing, proportions, visibility and text. Report concrete defects; do not assume the model followed the prompt.
7. After approval, write one complete video master prompt based on that exact still.
8. Review the generated clip before moving to the next scene. Check visual performance and audio separately.
9. Keep the scene, prompt, approved still, generated clip, review notes and final decision traceable in the project files.

**Never:** skip a gate, assume approval, jump from a raw idea straight to a complex generation prompt, or proceed to the next scene before the current one is reviewed.

## 2. Script and lesson design

- Write the raw script first in concise bullet points. Do not begin with a dense 500 ms timeline when the story and teaching sequence are not yet agreed.
- Give the episode a clear beginning and ending. The opening should create a familiar question or situation; the ending should reinforce the learning and close with the intended Future Minds brand/CTA.
- Keep one main learning objective per short episode. Avoid adding adjacent concepts just because they are related.
- Use language suitable for the target grade. Explain the idea before introducing notation or terminology.
- Use concrete objects, visible actions and familiar examples to make an abstract idea understandable.
- Make takeaways short enough to read on a mobile screen and remember.
- Check every mathematical statement, calculation, label and diagram before image generation.
- Distinguish what the teacher says from what appears visually and what will be added in post-production.
- Do not overload an 8-second scene with too much dialogue, too many physical actions or long handwritten text.

## 3. Scene duration and timing

- The established short-scene production constraint is often **8 seconds per generated clip**. Treat the available generation duration/credits as a hard constraint unless the owner changes it.
- Plan the action realistically before assigning timestamps. A timeline cannot make an impossible amount of work fit into 8 seconds.
- Use 500 ms beats when useful for precision, but do not force every word into a separate half-second slot.
- Speech must remain natural, intelligible and realistically paced. Do not solve an overloaded script by unnaturally accelerating the voice.
- If the scene cannot fit, simplify the action or reduce the amount of on-screen writing. Do not silently extend the duration or fake completion with instant digital reveals.
- Leave a stable, readable final frame for editing.

## 4. One unified performance timeline

For every speaking character, dialogue, lip movement, facial expression, gaze, head movement and gestures must be described together in one timeline.

- Tie each gesture to the exact spoken phrase or keyword that motivates it.
- State who moves, which hand moves, the starting pose, movement path, target, timing and ending pose.
- The gesture should begin with the relevant phrase, emphasize the relevant object/feature, and settle before the next teaching action.
- Specify what the other hand and the students are doing.
- Keep gestures anatomically plausible and restrained. Avoid robotic stillness, exaggerated choreography, extra fingers, duplicated limbs and hand morphing.
- If exact phoneme-level lip sync is unreliable, prioritize correct phrase-level sync and simple, meaningful gestures.
- Do not use separate independent dialogue and gesture timelines that can contradict one another.

## 5. Approved assets and visual continuity

- Use only the owner-approved reference assets for the recurring teacher, two student characters, classroom and Future Minds logo.
- Preserve the approved identities: face, hairstyle, age appearance, proportions, clothing and defining details. Do not substitute generic characters or invent additional people.
- Preserve the approved classroom layout and furniture. Do not invent new props, furniture or background elements unless requested.
- Reuse the actual approved classroom and character references for every relevant scene. Do not rely on a previous generated clip as the only source of continuity.
- Keep camera angle, lighting, framing, clothing, furniture, colour treatment and object placement consistent across independently generated clips.
- Character poses and expressions may change when needed, but identity-defining features must not.
- Use the exact original Future Minds logo as a supplied asset. Never ask an image/video model to redraw, approximate or recreate it. Place the original logo in post-production when exact reproduction is uncertain.
- If a logo or small text cannot be reproduced reliably, reserve clean space for compositing rather than accepting a false approximation.

## 6. Educational animation inside the real classroom

The owner has approved exploring clean 2D educational animations that appear within the same classroom scene alongside the teacher and students.

- Keep the real approved classroom, teacher and students as the continuous scene context.
- Let the educational animation pop up beside the teacher or in a clearly reserved area of the classroom; it should not replace the classroom with a separate full-screen cutaway.
- Do not cover the teacher's face, students, hands, teaching aid or essential labels.
- Keep the animation simple, clean, age-appropriate and visually consistent with Future Minds' navy, blue, gold and white palette.
- Define the animation's geometry and motion explicitly: starting position, pivot/anchor, direction, angle/amount of movement, speed, path and final position.
- For a rotating arrow, keep one fixed pivot and constant arrow size. The arrow must rotate around that pivot rather than slide, stretch or redraw.
- Ensure the animation demonstrates the exact concept being spoken about. It must not introduce a different or ambiguous motion.
- Keep decorative effects restrained. No random sparkles, extra objects, watermarks or unnecessary UI.

## 7. Mathematical diagrams, measurements and labels

- Specify exact geometry, dimensions, ratios, section counts, spacing, alignment and shaded regions in writing.
- State calculations as well as the intended visual result. For example, in the Fractions comparison: 12 cm ÷ 4 = 3 cm per part; 8 cm ÷ 4 = 2 cm per part.
- Keep the complete defined whole visible. Never crop its outer boundary.
- For fraction models, only equal regions can be described as equal fractional parts. Unequal regions must not be called quarters.
- Use straight-on views for measurable comparisons. Avoid perspective distortion.
- State the exact wording, units, placement and expected count of every required label.
- Audit every repeated label individually. A missing or obscured label means the image is not ready.
- Reserve clear zones for text, brackets and labels. Teacher hands, arms, bodies and props must not cover them.
- If exact typography or measurement labels are unreliable in generation, create clean space and add the exact labels in post-production.
- A written prompt is not proof of correct geometry. Inspect the generated image and, where possible, verify measurable pixel proportions.

### Fractions episode — validated reference facts

- A 12 cm whole divided into four equal parts gives four 3 cm parts.
- An 8 cm whole divided into four equal parts gives four 2 cm parts.
- Both strips have the same height and are aligned at their left edges.
- The shaded quarter of the 12 cm strip is wider than the shaded quarter of the 8 cm strip.
- The whole matters: the same fraction can represent different-sized amounts when the wholes differ.

## 8. Physical chalkboard actions are physical actions

The Fractions Scene 4 correction cycle established that chalkboard actions must look physically performed on camera.

- If the teacher is asked to erase, show a real duster touching the board and removing only the specified marks.
- Preserve any boundary or content that must remain. For the corrected fraction model, erase only the internal lines and old shading; preserve the outer rectangle.
- If the teacher is asked to redraw, show chalk contact and progressive line formation from the chalk tip.
- Specify exact line count, orientation, endpoints, spacing and order. For four equal vertical sections, draw exactly three straight, parallel vertical dividers at 25%, 50% and 75% of the internal width, each meeting the top and bottom borders.
- Explicitly prohibit unwanted horizontal lines, extra dividers, partial lines, line extensions and changes to the outer shape.
- If shading is required, specify exactly which region and how many regions.
- If takeaways must be handwritten, show every word being written by hand in chalk, in the correct order and in a reserved board area.
- Keep the completed diagram visible while the teacher writes the recap separately.
- Do not substitute digital text animation, automatic morphing, dissolves or pre-existing writing for a requested physical action.
- Check whether erasing, redrawing, shading and handwriting can realistically fit the clip. If not, simplify or flag the conflict rather than pretending the actions are complete.

## 9. Audio and dialogue quality

- Specify the exact dialogue and the intended voice, language, pronunciation and delivery.
- Keep the voice natural and intelligible; avoid rushed speech and unrequested filler.
- Do not add student speech, narration or extra dialogue unless specified.
- Lip movement must correspond to the spoken words.
- Review audio, voice clarity, timing and lip sync as separate checks from visual frame inspection.
- Never claim audio is correct if only silent frames or screenshots were inspected.

## 10. Branding, text and post-production

- Decide which text belongs physically in the scene, which text is an animation, and which text will be composited in editing.
- Do not ask the generation model to create subtitles if subtitles/captions will be added later.
- Keep the original Future Minds logo out of generated artwork unless the exact asset can be placed reliably; post-production placement is preferred.
- Keep final branding and CTA legible, correctly spelled and inside mobile-safe margins.
- Use restrained transitions and avoid filler footage.
- Do not add visual effects that compete with the teaching point.

## 11. Review and quality-control checklist

Before accepting a still image:
- [ ] Correct approved teacher, students and classroom references.
- [ ] Character identity and clothing preserved.
- [ ] Learning concept and all mathematical details correct.
- [ ] Correct object count, geometry, proportions and shading.
- [ ] All required labels present, correctly worded and unobstructed.
- [ ] Hands and props do not cover key instructional content.
- [ ] Composition works in the intended mobile aspect ratio.
- [ ] No invented logo, watermark, extra people or unwanted objects.
- [ ] Image matches the written prompt; defects are recorded and corrected before approval.

Before accepting a generated video:
- [ ] Actual duration, aspect ratio, resolution and frame rate checked where available.
- [ ] Teacher and student identities remain consistent.
- [ ] Dialogue, lip movement, gaze and gestures are synchronized.
- [ ] Gestures are natural, purposeful and do not obscure diagrams or labels.
- [ ] Animated objects follow the specified geometry and motion.
- [ ] Physical actions (including chalk contact) are visibly performed when required.
- [ ] Mathematical objects and labels remain correct throughout the clip.
- [ ] Audio quality, dialogue, pronunciation and timing checked independently.
- [ ] No unwanted text, logo approximations, watermarks or visual artifacts.
- [ ] Final frame is stable, complete and readable.
- [ ] Only verified properties are reported; unverified items are clearly identified.

## 12. Generation-credit and iteration discipline

- Treat generation credits and clip duration as scarce production resources.
- Catch script, geometry, asset and composition problems at the raw-script and still-image stages before spending video-generation credits.
- Do not recommend regenerating an almost-correct clip for a minor defect that can be fixed cleanly in editing.
- Separate critical defects from cosmetic preferences. Regenerate only when the defect materially affects learning, identity, continuity, branding or usability.
- When reviewing a clip, describe the exact defect, its impact and the lowest-cost correction path.
- Do not claim a correction has been made until the corrected output has been inspected.

## 13. Project-specific application: Angles as Turns

For the planned Grade 5 *Angles as Turns* episode, apply the following concept checks:

- Quarter turn = 90°.
- Half turn = 180°.
- Full turn = 360° and returns to the starting direction.
- Clockwise is the direction of clock hands; anticlockwise is the opposite direction.
- Explain that an angle tells us how much something has turned.
- For a rotating arrow animation, use one fixed centre/pivot and keep the arrow's length and shape constant.
- Verify the rotation direction and final orientation. For an arrow initially pointing up, a 90° clockwise turn points right; a 180° clockwise turn points down; a 360° turn returns it to pointing up.
- Keep the animated demonstration inside the same classroom composition with teacher and students, not as an unrelated full-screen cutaway.
- Keep the opening hook and final recap/outro in the episode structure. Do not treat the lesson as a sequence of definitions only.

---

## Operating rule

**Write it explicitly, stage it realistically, inspect it critically, and only then move forward.** A prompt is an instruction, not evidence that the generated result is correct.
