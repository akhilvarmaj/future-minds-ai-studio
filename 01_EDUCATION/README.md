# Education Standards

This folder defines the teaching, curriculum-alignment, language, assessment, and source-verification standards used by all Future Minds educational agents.

## Confirmed operating choices

- **Curricula:** CBSE, ICSE, and Karnataka State Board.
- **Primary teaching language:** English.
- **Grade coverage:** Grades 1–10.
- **Curriculum handling:** Maintain three distinct curriculum profiles. Never merge board-specific requirements into one assumed syllabus.
- **Coverage rule:** A topic is marked applicable to a board and grade only after its current official curriculum/textbook source has been checked.

## Architecture documents

- `curriculum_architecture.md` — how the three curricula are represented and used.
- `topic_knowledge_template.md` — standard structure for every topic record.
- `teaching_and_assessment_standards.md` — common learning-design rules.
- `curriculum_profiles/` — separate CBSE, ICSE, and Karnataka State Board evidence records.

## Grade-band guidance

### Grades 1–3
- Use familiar words and short sentences.
- Explain one new idea at a time.
- Prefer concrete examples, stories, demonstrations, and visible actions.
- Avoid unexplained technical vocabulary.

### Grades 4–5
- Introduce subject vocabulary with simple definitions.
- Use diagrams, examples, comparisons, and guided steps.
- Check understanding before moving to a more difficult idea.

### Grades 6–8
- Explain the concept, the reason behind it, and practical applications.
- Use worked examples and meaningful visual models.
- Distinguish rules, exceptions, assumptions, and common misconceptions.

### Grades 9–10
- Support deeper reasoning and multi-step explanations.
- Use precise terminology and show working where relevant.
- Confirm board, syllabus version, and academic year before making curriculum-specific claims.

## Mandatory checks

- Identify grade, board, academic year, and learner starting level for prescribed academic content.
- Define measurable learning outcomes before writing the script.
- Check terminology, examples, calculations, diagrams, and expected depth.
- Avoid presenting uncertain or disputed information as settled fact.
- Include a short understanding check when suitable.
- Route unresolved curriculum conflicts to the Subject Expert and Pedagogy & Fact Checker.

## Source discipline

Record references for factual or syllabus-specific claims. Prefer current official board curriculum documents and prescribed textbooks. If no reliable source has been supplied or verified, flag the claim for review rather than inventing a citation.

## Language standard

English is the default language for narration, on-screen text, worksheets, and scripts. Preserve correct subject terminology. Do not translate technical terms unnecessarily or mix languages unless a project explicitly requests it.
