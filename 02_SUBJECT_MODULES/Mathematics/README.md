# Mathematics Knowledge Base

**Coverage target:** Grades 1–10  
**Curriculum tracks:** CBSE, ICSE, Karnataka State Board  
**Primary teaching language:** English  
**Current pilot:** Grade 5, CBSE  
**Build status:** Shared framework established; Grade 5 CBSE source-backed pilot in progress.

## Architecture
Maintain two separate layers:
1. **Shared mathematical knowledge:** definitions, principles, explanations, worked examples, representations, applications, vocabulary, and misconceptions.
2. **Board-specific curriculum evidence:** grade placement, learning expectations, sequence, depth, textbook references, and academic year.

Never infer board or grade applicability from shared knowledge alone.

## Grade 5 CBSE pilot domains
The CBSE SAFAL Mathematics Assessment Framework identifies five Grade 5 domains:
- Algebra
- Geometry
- Measurement
- Number & Operations
- Statistics & Probability

It identifies Grade 5 competencies in whole numbers, fractions, decimals, patterns, estimation, shapes, measurement, time, currency, and data interpretation. SAFAL is an assessment framework; do not mislabel it as the complete prescribed annual syllabus.

## NCERT Grade 5 textbook reference
NCERT's 2026 Grade 5 textbook `गणित मेला` (Ganita Mela), ISBN 978-93-5729-872-8, identifies Grade 5 topics including whole numbers and operations, fractions, shapes and spatial relationships, measurement, and data management. The source inspected in this pilot is the Hindi edition. Do not assume English-edition wording or page numbers without checking that edition.

## Grade 5 chapter library

- `grade_5_cbse_chapter_index.md` lists the 15 *Maths Mela* chapters and their evidence status.
- `Grade_5_CBSE_Chapters/` contains one research record per chapter.
- Chapter titles are provisionally cross-checked; chapter content, page references, and exact learning outcomes remain pending direct inspection of the official English chapter PDFs.
- `Topics/fractions_grade_5_cbse.md` remains a draft topic record and must be reconciled against the actual Chapter 2 text before approval.

## File conventions
- One reusable concept per topic file.
- Topic IDs are board-neutral, e.g. `FM-MATH-FRACTIONS`.
- Use `01_EDUCATION/topic_knowledge_template.md` for topic records.
- Record source title, issuer, year/version, page/section, URL/path, date checked, and evidence status.
- Status labels: Verified, Partially verified, Unverified, Needs review.

## Teaching and video design
- Default language: clear, age-appropriate English.
- Teach for conceptual understanding, reasoning, estimation, representation, and problem-solving.
- Use concrete materials, diagrams, and contextual problems when mathematically valid.
- Verify every worked solution and answer key independently.
- Submit educational content for human approval before production.

## Current build sequence
1. Grade 5 CBSE pilot: Number Sense / Whole Numbers.
2. Fractions.
3. Decimals.
4. Geometry and spatial reasoning.
5. Measurement.
6. Patterns and algebraic thinking.
7. Data handling.
8. Expand to other grades and verify ICSE and Karnataka State Board independently.

## Important status
The Grade 5 CBSE SAFAL competencies are source-backed. This does not certify full syllabus coverage or automatically establish NCERT textbook prescription for every CBSE school. See `curriculum_source_register.md` and `grade_5_cbse_pilot.md`.
