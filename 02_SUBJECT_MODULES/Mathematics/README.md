# Mathematics Knowledge Base

**Coverage target:** Grades 1–10  
**Curriculum tracks:** CBSE, ICSE, Karnataka State Board  
**Primary teaching language:** English  
**Build status:** Framework established; grade-wise board mapping and topic evidence are being populated.

## Purpose
Maintain a reusable, accurate Mathematics knowledge base for Future Minds educational scripts, classroom explanations, worked examples, assessments, storyboards, and video prompts.

## Architecture
Use two layers:

1. **Shared mathematical knowledge:** definitions, principles, explanations, worked examples, representations, applications, vocabulary, and misconceptions.
2. **Board-specific curriculum evidence:** grade placement, learning expectations, prescribed terminology, sequence, depth, textbook references, and academic year for each board.

Never infer board or grade applicability from shared knowledge alone.

## Knowledge domains
The initial taxonomy is an organising framework, not a claim that every item appears in every board or grade.

- Number sense and numeration
- Whole numbers and integers
- Fractions, decimals and rational numbers
- Operations and properties
- Factors, multiples and divisibility
- Ratio, proportion and percentage
- Algebra and patterns
- Geometry and spatial reasoning
- Measurement and mensuration
- Data handling, statistics and probability
- Coordinate geometry and graphs
- Commercial / financial arithmetic

The exact topic list, order, and grade placement must be verified separately against each curriculum profile.

## File conventions
- One reusable concept per topic file.
- Topic IDs should be board-neutral, e.g. `FM-MATH-FRACTIONS`.
- Use `01_EDUCATION/topic_knowledge_template.md` for each topic record.
- Record evidence source, edition/year, page or section, URL/path, date checked, and evidence status.
- Use `Verified`, `Partially verified`, `Unverified`, or `Needs review` for curriculum claims.

## Teaching and video design
- Default language: clear, age-appropriate English.
- Follow the grade-band standards in `01_EDUCATION/teaching_and_assessment_standards.md`.
- Explain why a method works, not only the steps, where suitable for the grade.
- Verify every worked solution and answer key independently.
- Visual metaphors must preserve mathematical meaning; flag any analogy that could mislead.
- Include a check for understanding aligned to the learning outcome.

## Current build sequence
1. Establish source registry and curriculum evidence rules.
2. Build a board-neutral topic taxonomy.
3. Verify board-wise grade placement from official sources.
4. Populate topic records, starting with Number Sense and Fractions.
5. Review with Subject Expert and Pedagogy & Fact Checker.
6. Obtain human approval before marking any topic production-ready.

## Important status
This README does not certify any topic as prescribed for a particular grade or board. See `curriculum_source_register.md` for the sources checked and remaining gaps.
