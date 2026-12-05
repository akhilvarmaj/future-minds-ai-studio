# Future Minds Curriculum Architecture

## 1. Purpose

Provide one consistent educational production system for Grades 1–10 while supporting three separate academic curriculum tracks: CBSE, ICSE, and Karnataka State Board.

The architecture must support reusable topic knowledge without assuming that the boards use identical grade placement, terminology, sequence, depth, or assessment expectations.

## 2. Curriculum tracks

Maintain independent evidence profiles:

- `curriculum_profiles/CBSE.md`
- `curriculum_profiles/ICSE.md`
- `curriculum_profiles/Karnataka_State_Board.md`

Each profile must record its source documents, academic-year/version, grade-wise scope, subject-specific terminology, topic placement, learning expectations, and unresolved questions.

Do not fill a profile from memory. Populate it from current official curriculum documents and/or user-provided prescribed textbooks. Record source title, issuing body, publication/academic year, URL or file path, date checked, and relevant page/section.

## 3. Shared knowledge plus board overlays

Use a two-layer model:

### Layer A — Shared subject knowledge
Stores generally valid explanations, definitions, principles, examples, diagrams, and misconceptions for a topic.

### Layer B — Curriculum-specific overlay
Stores whether and where the topic appears in a board/grade, required depth, prescribed terminology, sequence, learning outcomes, textbook references, and assessment expectations.

A shared topic explanation must not be treated as proof that a topic is prescribed in all three boards or at the same grade.

## 4. Required project metadata

Every academic video brief must identify:

- Subject
- Topic and subtopic
- Grade
- Board: CBSE, ICSE, or Karnataka State Board
- Academic year / syllabus version, if known
- Primary language: English
- Learner starting level
- Learning objective
- Intended video duration and format
- Required textbook or source, if supplied

If the content is deliberately board-neutral, label it **Concept learning — not verified as board-specific syllabus coverage**.

## 5. Topic identification

Use a stable topic ID that does not encode a board-specific grade, because grade placement may differ.

Suggested pattern: `FM-SUBJECT-TOPIC-SLUG`

Example: `FM-MATH-FRACTIONS`

Attach grade and board applicability in the curriculum overlay, not in the shared topic ID.

## 6. Evidence and confidence labels

Use these labels on curriculum claims:

- **Verified:** Supported by a current official board source or prescribed textbook with a recorded reference.
- **Partially verified:** Some source evidence exists, but grade placement, depth, or current applicability remains uncertain.
- **Unverified:** No suitable source has been checked.
- **Needs review:** Sources conflict, are outdated, or require subject-expert interpretation.

Never present an unverified claim as a confirmed syllabus requirement.

## 7. Agent workflow

1. Video Strategist captures the board, grade, topic, objective, and intended audience.
2. Subject Expert retrieves the shared topic knowledge and the relevant board overlay.
3. Educational Scriptwriter writes to the verified grade and depth.
4. Pedagogy & Fact Checker checks subject accuracy, curriculum evidence, language, and age suitability.
5. Creative Director and Storyboard Director convert the approved explanation into visual teaching.
6. Video Prompt Engineer prepares production prompts using approved assets.
7. Production Quality Controller checks the final output against the approved learning design.
8. Publishing Agent labels the board/grade accurately and avoids unsupported syllabus claims.

If the board or grade is missing for a curriculum-specific request, stop and ask for it rather than guessing.

## 8. Cross-board topic comparison

When a topic is requested for all three boards, prepare a comparison matrix with separate columns for CBSE, ICSE, and Karnataka State Board:

- Grade(s) where verified
- Source and academic year
- Required depth / learning expectation
- Terminology or sequence differences
- Evidence status
- Open questions

Do not force a single combined explanation if meaningful differences exist. Create a shared conceptual core plus board-specific versions or notes as needed.

## 9. Scope boundary

This architecture applies to academic subjects such as Mathematics, Science, and Social Studies. Robotics, AI, and Coding may use grade-band learning design and external standards or course objectives; do not label them as CBSE/ICSE/State Board syllabus topics unless a relevant official source supports that claim.

## 10. Maintenance

Review curriculum profiles when a new academic year or revised official syllabus is released. Keep prior versions archived or clearly marked superseded. Each topic record must identify the source version used for production.
