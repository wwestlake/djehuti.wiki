# Djehuti Teacher — Curriculum Plan

Companion to [[Djehuti Teacher|Djehuti-Teacher]] and [[Djehuti Teacher Tech Spec|Djehuti-Teacher-Tech-Spec]]. Those pages cover product design and architecture; this page tracks actual course content — what's been authored, what's next, and the outline behind each course before it's written.

Each course is a single `lesson_plans` row (see `LessonPlanRepository.fs`) — one title/subject/description plus an ordered list of topics (`Title`, `ContentMarkdown`, optional `VideoUrl`) stored as `topics_json`. There's no separate topic table or quiz engine yet (see the Tech Spec's "Sequencing" section — quizzes are a later step), so v1 content is straight instructional Markdown per topic, rendered in the classroom board.

## Status

| Course | Status | Topics |
|---|---|---|
| Using Djehuti Teacher (meta/how-to) | Published | — |
| Algebra I: Foundations | Published | 10 |

## Algebra I: Foundations

First subject-matter course. Scoped to a self-paced "Algebra 1" foundation — the standard first-year algebra sequence taught in US middle/high schools, per typical scope-and-sequence documents (order of operations → linear equations → graphing → systems → an introduction to polynomials/factoring). Not a full year-long syllabus; a compact 10-topic pass covering the core skills, meant to be followed start to finish or dipped into by topic.

**Outline:**

1. **What Is Algebra? Variables, Expressions & Order of Operations** — variables as placeholders, evaluating expressions, PEMDAS.
2. **Properties of Real Numbers & Combining Like Terms** — commutative/associative/distributive properties, simplifying expressions.
3. **Solving One- and Two-Step Equations** — inverse operations, keeping an equation balanced.
4. **Solving Multi-Step Equations & Variables on Both Sides** — distributing, collecting terms, isolating the variable.
5. **Ratios, Proportions & Percent Change** — cross-multiplication, percent increase/decrease.
6. **Inequalities and Their Graphs** — solving and graphing on a number line, the flip-the-sign rule.
7. **The Coordinate Plane & Graphing Linear Equations** — plotting points, x/y-intercepts, graphing from a table.
8. **Slope and Slope-Intercept Form** — rise over run, `y = mx + b`, writing an equation from two points.
9. **Systems of Linear Equations** — solving by substitution and elimination, what an intersection point means.
10. **Exponents, Polynomials & an Introduction to Factoring** — exponent rules, adding/multiplying polynomials, factoring simple trinomials.

Each topic includes a worked example and at least one "try it yourself" practice problem with the answer given below it (no auto-grading yet — that's gated on the quiz-engine work in the Tech Spec's sequencing plan).

## Next candidates (not yet built)

Raised earlier, not yet confirmed or started — listed here so the idea isn't lost, not a commitment:

- Fractions for Beginners
- Personal Budgeting Basics
- How Compound Interest Works
- Photosynthesis Explained
- How LLMs Actually Work
- Reading Music Notation Basics

Geometry and Algebra II are natural sequels to Algebra I if that course lands well, but aren't scoped yet.
