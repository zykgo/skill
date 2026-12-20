---
name: uni-exam-prep
description: Structured university final exam review workflow for English-taught technical courses. Use when the user asks to review course slides, prepare for a final or midterm exam, triage and prioritize past exam papers against an exam scope, walk through past paper questions with bilingual English-Chinese answers, or generate standard exam review Word documents (core knowledge review outline, bilingual vocabulary and sentence toolkit, answer templates by question type, and chapter-by-chapter must-memorize summaries).
allowed-tools: client
---
# University Exam Prep

Guide students through a focused, time-efficient university exam review loop: lock the official scope, master concepts chapter by chapter with clear bridges, triage past papers by scope overlap, drill questions with verified calculations and exam-ready English answers, and produce four clean, high-yield Word review documents.

## When to Use

- The user starts reviewing a university course from lecture slides, syllabus files, or scope photos.
- The user asks which past exam papers to prioritize or wants a walkthrough of past paper questions.
- The user needs beginner-friendly Chinese explanations paired with exact English exam terminology and ready-to-write English short-answer templates.
- The user asks to generate exam review documents (review outline, bilingual vocabulary sheet, question-type answer templates, or chapter memorization summaries).

## Output File Tree

Store all generated exam review deliverables inside a dedicated review folder under the course directory so files stay tidy and easy to locate before the exam:

```text
<Course_Folder>/
└── Exam_Review/
    ├── 01_核心知识点复习提纲.docx
    ├── 02_必考英文词汇与万能句型表.docx
    ├── 03_按题型分类的答题模板.docx
    └── 04_各章节必须背的内容总结.docx
```

## Steps

### 1. Lock the Exam Scope First

- Locate and read any syllabus, exam scope document, or scope slide photo before reviewing chapters or past papers.
- Explicitly separate in-scope topics from excluded topics so limited study time goes strictly to tested material.
- Whenever an excluded topic appears in a past paper, flag it immediately as skippable instead of spending time on it.

### 2. Teach Chapters with Intuition and Bridges

- Explain each in-scope chapter in accessible Simplified Chinese while pairing every core concept with its exact English exam term.
- Start with the intuition (what problem the method solves) and explicitly connect each new concept to previously covered chapters.
- For quantitative or matrix-heavy mechanisms, walk through a tiny concrete numerical example step by step so dimensions and operations are crystal clear.
- Verify all numerical derivations and arithmetic with a quick script before presenting them so zero calculation mistakes slip into exam prep.

### 3. Triage and Prioritize Past Exam Papers

- Scan all past papers in the connected course folder. Extract text programmatically to map every question's topic and mark weight, and render specific pages as images to inspect visually whenever tables, diagrams, or matrices are mangled in raw text.
- Rank papers into three tiers based on overlap with the confirmed scope:

  - **Tier 1 (Must-do first):** Highest overlap with the current syllabus, with an explicit question-by-question DO vs. SKIP list.
  - **Tier 2 (Targeted gap-fill):** Pull only specific questions covering in-scope topics missing from Tier 1 papers.
  - **Tier 3 (Skip):** Outdated syllabus or different-instructor papers.

- Explicitly flag newly added in-scope topics that have not yet appeared in past papers so the student reviews those slides separately.

### 4. Drill Past Papers with Bilingual Answers and Writing Patterns

- When walking through a paper or topic, present:

  1. Original English question paired with a concise Chinese translation.
  2. Verified step-by-step calculation (plus a fast closed-book sanity-check shortcut when available) or core conceptual logic.
  3. Concise, full-mark English exam answers written in simple, memorable cause-and-effect sentences rather than overly complex prose.
  4. Reusable answer structures ("how to express it") that swap key terms into simple templates (for example, naming the old bottleneck, the mechanism, and the resulting benefit).

- When drilling across topics before an exam, pick one representative past-paper question per core syllabus topic to cover all major question types without repetition.

### 5. Produce the Four Standard Exam Review Documents (Word `.docx`)

Generate any or all of the four files listed in the **Output File Tree** above on request (or suggest them at the appropriate review stage), strictly excluding out-of-scope topics:

1. **`01_核心知识点复习提纲.docx` (Core Knowledge Review Outline):** Scope-filtered chapter hierarchy, core intuition ("what problem it solves"), cross-chapter connections, past-paper priority ranking (DO vs. SKIP per paper), and newly added topics not yet seen in past papers.
2. **`02_必考英文词汇与万能句型表.docx` (Bilingual Exam Vocabulary and Sentence Toolkit):** Organized into (0) math, statistics, and question-stem wording traps, (1-N) in-scope domain terms grouped by module with English, Chinese, and exam usage, and (Final) 15-20 reusable high-scoring verb phrases and sentence templates.
3. **`03_按题型分类的答题模板.docx` (Answer Templates by Question Type):** Grouped by recurring exam question types (e.g., step-by-step calculation/table problems with sanity-check shortcuts, comparison/trade-off questions, diagnosis/troubleshooting questions, and mechanism/architecture explanations). Include one representative bilingual past-paper question, a verified full-mark English answer, and the reusable expression pattern per type.
4. **`04_各章节必须背的内容总结.docx` (Must-Memorize Summary by Chapter):** Compact closed-book sprint sheet organized chapter by chapter: essential formulas, dimension/complexity rules, key pros/cons comparison tables, and exact grading keywords.

When exporting `.docx` files, keep formatting clean and minimal using native tables, true subscripts/superscripts instead of underscores, and complete standard OOXML parts (`styles.xml`, `settings.xml`, `fontTable.xml`) so files open reliably in Microsoft Word, WPS Office, and Pages.

## Gotchas

- **Never trust raw PDF text for matrices, tables, or diagrams:** Always render and visually inspect pages containing numerical tables or figures before solving.
- **Verify every number programmatically:** Closed-book exam answers (parameter counts, FLOPs, attention matrices, VRAM calculations) must be verified with code so the student never memorizes a wrong intermediate number.
- **Match exam language requirements:** Teach in Chinese for fast comprehension, but always supply exact English keywords and simple, ready-to-write English sentences when the exam is written in English.
- **Watch for wording traps:** Explicitly explain recurring English stem phrases (such as "by a factor of N", "zero-centred", "monotonic", or default stride/padding assumptions) whenever the student hesitates on a question.
