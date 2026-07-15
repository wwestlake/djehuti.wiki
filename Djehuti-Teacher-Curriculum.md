# Djehuti Teacher — Curriculum Plan

Companion to [[Djehuti Teacher|Djehuti-Teacher]] and [[Djehuti Teacher Tech Spec|Djehuti-Teacher-Tech-Spec]]. Those pages cover product design and architecture; this page tracks actual course content — what's been authored, what's next, and the outline behind each course before it's written.

Each course is a single `lesson_plans` row (see `LessonPlanRepository.fs`) — one title/subject/description plus an ordered list of topics (`Title`, `ContentMarkdown`, optional `VideoUrl`) stored as `topics_json`. There's no separate topic table or quiz engine yet (see the Tech Spec's "Sequencing" section — quizzes are a later step), so v1 content is straight instructional Markdown per topic, rendered in the classroom board.

## Status

| Course | Status | Topics |
|---|---|---|
| Using Djehuti Teacher (meta/how-to) | Published | — |
| Algebra I: Foundations | Published | 10 |
| Calculus I: Foundations | Published | 10 |
| Newtonian Mechanics: Foundations | Published | 9 |
| Music Theory Basics | Published | 10 |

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

## Calculus I: Foundations

Second math course, natural sequel to Algebra I (assumes that level of algebra fluency — functions, graphing, factoring). Scoped to a standard single-variable "Calculus I" first pass, per typical university syllabi (e.g. MIT 18.01SC): limits → derivatives and their rules/applications → an introduction to integrals, stopping at the Fundamental Theorem of Calculus rather than continuing into techniques of integration, series, or multivariable calculus.

**Outline:**

1. **What Is a Limit? Intuition and Notation** — the idea of "approaching" a value, one- and two-sided limits, reading limit notation.
2. **Computing Limits: Laws, Algebraic Tricks & Continuity** — limit laws, factoring/rationalizing to resolve indeterminate forms, what continuity means.
3. **The Derivative as a Rate of Change** — the difference quotient, the derivative as instantaneous slope, connecting back to Algebra I's slope work.
4. **Derivative Rules: Power, Product & Quotient** — mechanical differentiation rules and when to use each.
5. **The Chain Rule** — differentiating compositions of functions, the rule most beginners find hardest to spot.
6. **Implicit Differentiation & Related Rates** — differentiating equations not solved for y, real-world rate problems.
7. **Applications of Derivatives: Extrema & Optimization** — critical points, the first derivative test, optimization word problems.
8. **Antiderivatives and Indefinite Integrals** — reversing differentiation, the `+C`, basic integration rules.
9. **The Definite Integral & Riemann Sums** — area under a curve, sums as an approximation, notation.
10. **The Fundamental Theorem of Calculus** — why differentiation and integration are inverses, evaluating definite integrals directly.

Same content shape as Algebra I: worked examples plus "try it yourself" problems with answers inline, no auto-grading yet.

## Newtonian Mechanics: Foundations

First science course. Deliberately kept **algebra-based**, not calculus-based (the AP Physics 1 / intro-conceptual-mechanics tradition, not the calculus-based Physics C tradition) — its only prerequisite is Algebra I, so it doesn't force students through Calculus I first. Calculus connections (e.g. velocity as the derivative of position) are called out as asides where natural, not required to follow the course.

**Outline:**

1. **Vectors: The Language of Motion** — scalars vs. vectors, components, adding vectors.
2. **Kinematics in One Dimension** — position, velocity, acceleration, the constant-acceleration equations.
3. **Vectors & Kinematics in Two Dimensions (Projectile Motion)** — independence of horizontal/vertical motion, range and max height.
4. **Newton's Three Laws of Motion** — inertia, F=ma, action-reaction, free-body diagrams.
5. **Applying Newton's Laws: Friction & Circular Motion** — static/kinetic friction, centripetal force.
6. **Work and Energy** — work as force times displacement, kinetic energy, the work-energy theorem.
7. **Conservation of Energy** — potential energy, conservative forces, solving problems via energy instead of forces.
8. **Momentum and Collisions** — momentum, impulse, elastic vs. inelastic collisions.
9. **Rotational Motion & Torque (Introduction)** — angular analogues of linear kinematics, torque, moment of inertia at a conceptual level.

## Music Theory Basics

First course to use the [[Djehuti Teacher Music Theory|Djehuti-Teacher-Music-Theory]] section — deliberately mixes topic kinds (plain text, notation, piano, fretboard, circle of fifths) so it exercises every interactive tool the section supports, not just staff notation. Standard beginner sequence: pitch → keyboard → staff/clef → rhythm → scales → intervals → key signatures/circle of fifths → chords → guitar → reading a full melody.

**Outline:**

1. **What Is Music Theory? Pitch and the Musical Alphabet** (text) — the 12 notes, sharps/flats, why theory is just vocabulary for what you already hear.
2. **The Piano Keyboard: Half Steps and Whole Steps** (piano diagram) — white/black key pattern, half vs. whole steps, clickable keyboard.
3. **The Staff, Clefs, and Note Names** (notation) — lines/spaces, treble clef, reading note names off the staff.
4. **Rhythm and Note Duration** (text + notation) — whole/half/quarter/eighth notes, time signatures.
5. **Major Scales** (notation) — the whole-whole-half-whole-whole-whole-half pattern, C major scale on the staff.
6. **Intervals** (text) — distance between two notes, naming intervals, why they're the building blocks of scales and chords.
7. **Key Signatures and the Circle of Fifths** (circle of fifths diagram) — what a key signature means, how the circle organizes every key.
8. **Triads and Basic Chords** (notation) — stacking thirds, major vs. minor triads.
9. **The Guitar Fretboard: Notes and Basic Shapes** (fretboard diagram) — where notes live on the neck, open-position chord shapes.
10. **Putting It Together: Reading a Melody with Lyrics** (notation) — a full simple tune, notes and lyrics together, review of everything above.

## Next candidates (not yet built)

Raised earlier, not yet confirmed or started — listed here so the idea isn't lost, not a commitment:

- Fractions for Beginners
- Personal Budgeting Basics
- How Compound Interest Works
- Photosynthesis Explained
- How LLMs Actually Work
- Reading Music Notation Basics

Geometry and Algebra II are natural sequels to Algebra I if that course lands well, but aren't scoped yet.
