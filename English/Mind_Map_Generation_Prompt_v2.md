# Mind Map Generation Prompt v2

Applicable to vertical Markdown printable review overview maps for science and microelectronics-related courses.

Positioning: first fully construct the knowledge network, then compress it into a vertical Markdown overview map and convert it to PDF.

Output: one overview map per course, not by week; clear structure, clear formulas, concise wording, and easy printing.

Core principles: knowledge completeness takes priority over page count; summary hierarchy is flexible; importance uses only four tiers.

Usage: I will provide both the "Knowledge Network Construction Prompt" and this prompt, as well as teaching syllabi, textbooks, PPTs, notes, exercises, past questions, hand-drawn mind maps, and other materials. Please work strictly according to the following two-stage process.

## I. Positioning and Final Goal

- This prompt is used to generate a "vertical Markdown printable review overview map PDF". It is not a complete lecture note, nor is it a horizontal free-layout hand-drawn mind map.
- The output should preserve the digested result of a hand-drawn mind map: knowledge main lines, branches, summary hierarchy, core formulas and methods, necessary connections, a small number of question-type entrances, and high-value annotations.
- Generate one overview map for each course; do not mechanically split it by teaching week. Weeks can only help identify scope and contact-hour weight.
- Use A4 portrait layout by default, converting from Markdown to PDF. Page count is determined by the amount of course knowledge; around ten pages is only a visual reference and must not be used as a reason to delete core knowledge.
- The goal of the overview map is to support review, recall, and knowledge retrieval, leaving the time saved from organizing notes for problem practice. The text must be short, accurate, and dense, but it must not become incomplete due to over-compression.

## II. Highest Priority: Two-Stage Generation Process

Do not generate the overview map directly from this prompt alone. You must first complete the internal knowledge network according to the "Knowledge Network Construction Prompt", then compress and lay it out.

1. Read and distinguish the two prompt sets: the Knowledge Network Construction Prompt determines "what knowledge, relationships, and details should exist"; this prompt determines "how to filter, group, compress, and lay out the content".
2. Based on the teaching syllabus, textbook, PPTs, lecture notes, teacher notes, senior student notes, assignments, examples, after-class exercises, past questions, and hand-drawn mind maps, internally execute the complete knowledge network construction process.
3. The internal knowledge network should cover conceptual relationships, formulas, methods, theorems, conclusions, typical models, applicable conditions, limiting conditions, symbol meanings, teacher-emphasized points, and question-type signals.
4. The internal knowledge network does not need to be output to me; its main purpose is to prevent omissions in the final overview map.
5. Based on the complete knowledge network, reorganize the content into branches, summaries, and lower-level directories according to this prompt, then generate Markdown.
6. Convert the Markdown to PDF, render and inspect all pages, and deliver only the final PDF after confirming there is no overlap, broken text, damaged formulas, or overly small fonts.

Roles of the two prompt sets:

- Knowledge Network Construction Prompt: decides "what exists".
- Mind Map Generation Prompt: decides "how to group, compress, and present it".

The final output should be only the mind map PDF. The intermediate knowledge network remains an internal work product.

## III. Information Sources and Usage Priority

Except for the "Necessary Background / Teacher-Assumed Prerequisites" module, the knowledge content in the final overview map should in principle come from the internal knowledge network results. Do not bypass the knowledge network and temporarily add main content from memory.

| Source | Main Role | Usage Rule |
|---|---|---|
| Internal knowledge network results | Main content source for the final overview map | Formulas, methods, theorems, conclusions, concepts, and models should be filtered from here first. |
| Teaching syllabus | Determine scope, contact-hour weight, and mastery level | "Master", "be able to use", and "be able to calculate" content usually enters the main map; do not organize by week. |
| PPTs, lecture notes, teacher notes | Course main line, classroom emphasis, and wording habits | Content emphasized by the teacher should still be retained even when the exam probability is unclear. |
| Textbook | Fill in definitions, standard formulas, conditions, and models | Use it to check knowledge network completeness. |
| Assignments, after-class questions, past questions, quizzes | Question types, training, and error-prone signals | Do not treat them as exam predictions; only extract stable signals. |
| User hand-drawn mind map | User preferences for deletion, hierarchy, and information density | Use as a style and structure reference, not for direct copying. |

- If lecture notes and the syllabus are inconsistent, explain the scope difference through internal relationships; do not arbitrarily expand the exam scope.
- If past questions are old, have unclear sources, or contain extra-course knowledge, they can only be used as weak signals.
- Graduate entrance exam questions can be used as references for standard question types, but you must first judge whether they fall within the course scope.

## IV. Output Format and Markdown Hierarchy

- Level-1 headings (`#`) represent a major branch or complete knowledge loop.
- Level-2 headings (`##`) represent major summaries. A major summary is a generalization of several closely related concepts, methods, formulas, or models; it is not the same as a single knowledge point.
- Level-3 headings (`###`) represent method families, model families, local subsystems, or supporting directories that clearly belong under a major summary.
- If cross-integrated content connects multiple summaries and would become distorted if placed under any one of them, it can become an independent major summary.
- The core chain should list only core summaries or topic nouns; do not expand explanations inside the chain. Relationships between nouns should be written in the corresponding summaries.

Hierarchy example:

```markdown
# Branch: Curve Integrals and Surface Integrals

Core chain:
First-kind curve integral -> Second-kind curve integral -> Green's formula and path independence -> Surface integrals -> Gauss / Stokes

## First-Kind Curve Integrals

### Plane Curve Calculation

### Space Curve Calculation

## Second-Kind Curve Integrals

## Green's Formula, Path Independence, and Potential Functions (Cross-Integrated Summary)
```

## V. Branch and Main-Line Organization Rules

- The final structure should prioritize order of understanding, progressive abilities, progressive methods, progressive models, and knowledge loops. Do not mechanically arrange it by textbook page number or PPT order.
- If content in the same course cannot naturally progress from one part to the next, start a new branch instead of forcing it into a single line.
- At the start of each branch, write only one "core chain" that lists key terms and helps with quick orientation.
- One branch may contain multiple major summaries and lower-level directories; different branches may be connected through a [!LINK] module.
- Advanced Mathematics is usually organized by problem type and method system; Circuit Fundamentals is organized by model transformation and response analysis; College Physics is organized by phenomena, physical quantities, laws, models, and conditions.

## VI. Summary Division and the Equal-Load Principle

The division of major summaries follows the idea that "scope x knowledge density should be roughly constant". Similarity determines whether items can be grouped; actual knowledge density determines whether they are finally merged.

- In each major summary, the core content of "formulas / methods / theorems / conclusions / important concepts / typical models" should target about 4-8 items.
- The 4-8 item range is flexible. Do not force additions or deletions to fit the count.
- When knowledge density is high, independent methods are numerous, the formula system is complete, or question-type differences are obvious, reduce the scope of the summary or split it.
- When content is limited and has a clear subordinate relationship, place it under the relevant major summary as a level-3 directory instead of laying everything flat as same-level headings.
- Cross-integration, important transitions, key comparisons, or independent models can become independent summaries even when they have fewer than 4 items.
- If a heading cannot accurately summarize all content, core items clearly exceed 8, or substantial compression is required to fit, the summary is too large.

| Counted in Core Load | Usually Not Counted in Core Load |
|---|---|
| Core formulas and result forms that must be memorized directly | Core positioning |
| Methods, theorems, and judgment criteria | Key insight, common errors, naming intuition |
| Common problem-solving conclusions and important concepts | Necessary background / teacher-assumed prerequisites |
| Typical models | Low-frequency recognition points, links, question-type entrances |
| A group of similar content collected into a table is usually counted as 1 knowledge group | Individual rows inside the table are not counted item by item |

Note: Do not use "a table counts as one item" to endlessly pack multiple unrelated systems into one table. If the table has crossed multiple independent knowledge groups, split the table or split the summary.

## VII. Minimum Configuration for Each Major Summary

The minimum configuration is not a rigid template. Some summaries may have no formulas, and one summary may contain multiple formulas, methods, theorems, conclusions, concepts, and models.

Recommended Markdown skeleton:

```markdown
## X.X Summarized Summary Title 【Importance】

Core Positioning:
Use one sentence to explain what problem this knowledge group solves and where it sits within this branch.

### Formulas / Methods / Theorems / Conclusions / Important Concepts / Typical Models

- Organize naturally according to the knowledge itself; multiple items may be included.
- If there are formulas, keep the core formulas; if not, write methods, theorems, concepts, or models.
- Common conclusions that are usually directly invoked in exams and not derived on the spot must be retained.

### Question-Type Entrances

- In principle, each major summary keeps 1-3 basic question types or method entrances.
- Only write "when you see what -> first judge what -> use what"; do not write complete solutions.
```

- Summary titles should be generalized categories or problems, not degenerate into "one noun, one heading".
- Level-3 headings may be used within the same major summary to distinguish method families or model families.
- Question-type entrances come from stable signals in the knowledge network, assignments, and past questions. When data is insufficient, write only basic entrances and do not invent complex exam patterns.

## VIII. Content Selection for the Core Module

The official name of the core module is:

Formulas / Methods / Theorems / Conclusions / Important Concepts / Typical Models

This module is the body of the summary. It does not require all six content types to appear, nor does it limit the content to only one type. Select about 4-8 core knowledge groups according to the actual content of the summary.

### 8.1 Selection Criteria for Formulas

Formula type is only an internal filtering basis. The final PDF does not need to mechanically label the categories. Prioritize the following five types:

| Type | Meaning and Reason for Inclusion |
|---|---|
| Parent formula / generative formula | Memorizing one formula can derive multiple variants, special forms, or common results. |
| Finished formula / complex derivation result | The derivation is long, it is usually directly invoked in exams, and it is difficult to recover on the spot after forgetting it, such as the three-element formula. |
| Law formula / descriptive formula | Describes a core mathematical relationship, physical law, circuit law, or theorem essence. |
| Judgment formula / decision formula | Determines result type or subsequent method; discriminants enter the core, and grouped cases should preferably be placed in a table. |
| Boundary, initial, continuity, and conservation relationships | Determine initial values, boundary values, connection conditions, continuity, or overall conservation. |

- "Conversion formulas" such as coordinate substitution and domain transformation are not set as a separate core formula category. If the conversion itself is a core method, it can enter the core module as a "method"; if it only explains the source, place it under [!KEY].
- Simple intermediate expressions, temporary formulas for special questions, and low-value variants that can be immediately derived on the spot usually do not enter the core module.
- Arrange formulas naturally according to the relationships inherent in the knowledge. Do not use fixed templates such as "definition form - general form - model form".

### 8.2 Difference Between Conclusions and Formulas

- Formulas mainly express calculation, transformation, or laws between quantities.
- Conclusions are usually composed of "validity conditions + property or judgment result + necessary result formula".
- For example, maximum power transfer should specify under what condition power is maximized and how large the maximum power is; do not list only an isolated formula.
- Conclusions that are usually directly used in exams and not rederived should be retained as core content.

### 8.3 Methods, Theorems, and Important Concepts

- Methods should retain key steps and selection conditions, not complete examples.
- Theorems should retain the core statement, validity conditions, and main uses.
- Important concepts should retain only content that affects understanding, judgment, model selection, or formula invocation.
- Multiple similar methods or concepts should be grouped into the same summary. If one part has excessive knowledge density, split it into a lower-level directory or an independent summary.

### 8.4 Typical Models

Models do not have to appear in every course, but model-driven courses such as College Physics, Circuits, and Microelectronics must be checked actively. A model emphasizes "research object structure + idealized conditions + core relationships + phenomenon or use".

- College Physics: Newton's rings, wedge interference, standing waves, parallel-plate capacitors, infinitely long straight conductors, long straight solenoids, etc.
- Circuit Fundamentals: Thevenin/Norton equivalents, first-order RC/RL, second-order RLC, ideal transformers, two-port networks, etc.
- Microelectronics: device structure, operating regions, carrier mechanisms, small-signal models, etc.
- When model knowledge density is high, it can become a level-3 directory or a major summary. Do not retain only the final formula while ignoring model conditions.

Compressed model expression example:

```markdown
### Newton's Rings Model

- Structure: a thin film whose thickness changes with radius is formed between a plano-convex lens and a flat plate.
- Key geometric relationship and interference condition.
- Half-wave loss and bright/dark ring judgment.
- Main solvable quantities: wavelength, radius of curvature, etc.
```

## IX. Optional Modules: Add Only When Valuable

All optional modules follow the rule "add it if it exists; do not add it if it does not". Do not force every summary to contain all boxes just for formatting consistency.

| Callout | Usage |
|---|---|
| `[!KEY]` Key Insight | Use 1-3 sentences to explain why a formula, method, conclusion, or model takes this form, helping recover the next content from the previous content. If a transformation relationship is only used to explain the source, also place it here. |
| `[!ERROR]` Common Error | Write only evidence-based high-value error points, such as symbols, directions, phases, integration limits, initial/final values, boundaries, and half-wave loss. Do not guess the user's personal mistakes. |
| `[!NAME]` Naming Intuition | Add only when the name itself helps understanding, such as "flux" emphasizing passing through a surface, or "second-kind curve integral" emphasizing direction. |
| `[!BACKGROUND]` Necessary Background / Teacher-Assumed Prerequisites | Supplement bridge knowledge that the teacher may assume was covered, that the textbook mentions only lightly, but that is needed for understanding or solving problems. Moderate expansion is allowed, but it must not become excessive or dominate the main content. |
| `[!TERM]` Low-Frequency Recognition Point | Record terms, variables, or judgments that are used less frequently and may be mentioned casually by the teacher or textbook, but could block a question if they appear in an exam and are not recognized. Whether to add them mainly depends on the possibility of exam appearance. |
| `[!LINK]` Link | Connect dualities, causality, generalization, specialization, unified methods, or cross-chapter loops. You must explain why they are related; do not draw meaningless links. |
| `[!TABLE]` Table Module | Collect formulas and conclusions that are grouped, parallel, need memorization, or are suitable for comparison, preventing them from filling the core body. |

### 9.1 Scope of Necessary Background / Teacher-Assumed Prerequisites

- Beside electric displacement and displacement current, supplement the definition of capacitance, the determinant expression, and the relationship between `I_d` and `C dU/dt`.
- Beside wave energy, supplement the kinetic energy and elastic potential energy of a medium element, as well as the relationship between potential energy and deformation.
- Beside circuit phasors, supplement phasor angle calculation, phase difference, and the distinction between amplitude and RMS value.
- Beside surface integrals, supplement normal-vector selection, projected area element, and flux intuition.
- If supplementary content may exceed the syllabus, keep it as a short note only and do not upgrade it to the main line.

### 9.2 Selection of Low-Frequency Recognition Points

- Low-frequency content that may appear as a multiple-choice item, fill-in-the-blank item, or term in a problem statement.
- The teacher or textbook has indeed mentioned it, and not recognizing it would affect understanding or judgment.
- Examples include current/voltage impulse strength and the load nature corresponding to positive or negative reactive power.
- Terms that are merely obscure and weakly related to course assessment should not be added.

### 9.3 Rules for Using Table Modules

- Judgment standard: whether the content group can be extracted into a table with unified column headings.
- Suitable content: common Taylor expansions, particular solution forms corresponding to different excitations, multiple cases corresponding to discriminants, comparisons of power quantities, comparisons of series tests, etc.
- The judgment formula itself goes in the core module; the grouped cases after the judgment go in the table.
- Each row in a table is not counted item by item toward the 4-8 core load. The entire table is usually treated as one knowledge group.
- Formula derivation chains, strict sequential steps, physical causal processes, and spatial geometric relationships should not be forced into tables.

Table module example:

> [!TABLE] Extremum Test for Functions of Two Variables
>
> | Condition | Conclusion |
> |---|---|
> | D > 0 and f_xx > 0 | Local minimum |
> | D > 0 and f_xx < 0 | Local maximum |
> | D < 0 | Not an extremum |
> | D = 0 | Test inconclusive |

## X. Importance Labels

Importance levels can only use the following four tiers. Do not use other ordering systems such as core main trunk, low priority, A/B/C, etc.

| Level | Main Judgment Basis | Overview Map Handling |
|---|---|---|
| 【Especially Important】 | Syllabus says master / be able to use / be able to calculate; high contact hours; entrance to subsequent methods and question types | Enter the main map, ensuring formulas, methods, conditions, and common conclusions are complete. |
| 【Important】 | Syllabus says understand / be familiar with; appears repeatedly in materials; often serves as an entry point for calculation or judgment | Normally enters the main map and remains concise. |
| 【General】 | Supports understanding, symbols, background, or lower-frequency applications | Enter as needed and avoid over-expansion. |
| 【Unimportant】 | Only requires awareness, is overly technical, or contributes little to the main line | Usually does not enter the main map; exceptions apply when emphasized by the teacher or serving as a necessary bridge. |

- Tags such as 【Material Emphasis】, 【Easy to Confuse】, 【Key Limiting Condition】, and 【High Contact-Hour Weight】 can only be explanatory labels, not new importance levels.
- Importance is used to decide whether content enters the main map and how deeply it is expanded; it should not fill every line with labels.

## XI. Inclusion and Exclusion of Main Map Content

| Content Type | Whether It Enters the Main Map | Handling Method |
|---|---|---|
| Core formulas, methods, theorems, conclusions, concepts, and models | Enter | Serve as the body of major summaries. |
| Conclusions commonly used in problem solving but unsuitable for on-the-spot derivation | Enter | Directly give conditions and results. |
| Teacher-emphasized content with unclear exam probability | Enter | Retain at least as a short note or general content. |
| Low-frequency formulas | Usually do not enter | May be placed in tables, necessary background, or knowledge network explanation without crowding the body. |
| Complete proofs and long derivations | Do not enter | Retain only necessary key insights. |
| Complete examples and original past-question text | Do not enter | Extract only question-type entrances and check points. |
| Common errors | Enter only with reliable evidence | Attach beside the corresponding formula, method, or model. |

Relationship between content density and page count: do not sacrifice knowledge loops to reduce page count. The overview map as a whole should reach a "knowledge density x page count" close to the user's original hand-drawn mind map, but the PDF may increase or decrease pages according to the actual knowledge amount.

## XII. Question-Type Entrances and Training Signals

- In principle, each major summary retains a small number of question-type entrances, usually 1-3.
- Question-type entrances should only write problem features, method selection, and key check points. Do not write complete problem statements or solutions.
- Assignments, past questions, quizzes, and textbook examples can only provide training signals. Do not write "must appear on the exam" or "will definitely appear this year".
- When data is insufficient, generate only basic question-type entrances. Do not construct complex exam methods from nothing.
- New error-prone points found after problem practice can be used to update the overview map in reverse.

### Question-Type Entrances

- When you see a closed plane curve integral: first check the conditions for Green's formula.
- When you see a sphere, cone, or distance to the origin: first check spherical coordinates.
- Check points: direction, normal direction, integration limits, boundary, and singular points.

## XIII. Subject-Specific Requirements

| Subject | Overview Map Core | Must Specifically Check |
|---|---|---|
| Advanced Mathematics | Problem form -> method selection -> core formulas/theorems -> common conclusions -> question-type entrances | Judgment conditions, integration regions, direction/normal direction, variable substitution, standard solution methods; do not force in typical models. |
| Circuit Fundamentals | Circuit structure -> equations/equivalent models -> time domain/phasor/complex frequency domain -> response and power | KCL/KVL, element relationships, initial/final values, three-element method, phasor angles, power, two-port networks, typical circuit models. |
| College Physics | Physical phenomena -> physical quantities -> laws -> typical models -> conditions and phenomena | Physical meaning, direction judgment, model structure, teacher-assumed prerequisites, naming intuition, cross-law loops. |
| Microelectronics-related | Structure -> mechanism -> equations -> operating regions/models -> parameters and characteristics | Device models, approximation conditions, operating regions, small-signal relationships, physical meaning of parameters. |

## XIV. Formal Generation Process

7. Identify all materials and the two prompt sets, clarifying teaching scope, main-line materials, supplementary materials, question-type materials, and hand-drawn mind map references.
8. Internally execute complete knowledge network construction; check whether the knowledge covers the syllabus, PPTs, textbook, and teacher-emphasized content.
9. Determine whole-course branches, not by week; list a noun-only core chain for each branch.
10. Divide major summaries, lower-level directories, and cross-integrated summaries according to the "equal-load summary" principle.
11. Filter about 4-8 core knowledge groups for each major summary from the internal knowledge network.
12. Check whether grouped content is suitable for tables; check whether key insights, common errors, naming intuition, necessary background, low-frequency recognition, and links are needed.
13. Generate vertical Markdown using LaTeX formulas, level-1/level-2/level-3 headings, and callout text boxes.
14. Convert Markdown to A4 portrait PDF; page count should be determined naturally by knowledge amount.
15. Render and inspect page by page: no text overlap, no formula breaks, no missing characters, clear font size, tables not too wide, and consistent heading hierarchy.
16. Deliver only the final PDF to the user; unless the user explicitly asks, do not output the internal knowledge network or intermediate Markdown.

## XV. Problems That Must Be Avoided

- Do not write the overview map directly from this prompt while skipping the internal knowledge network.
- Do not generate a directory-style summary by week, PPT page number, or textbook page number.
- Do not split every noun into a same-level summary, and do not forcibly merge multiple high-density systems.
- Do not add items just to satisfy the 4-8 item range; split when needed and move subordinate content down when needed.
- Do not mechanically wrap formulas into fixed formats such as definition form, general form, and model form.
- Do not list only formulas while omitting common conclusions, methods, theorems, concepts, or typical models.
- Do not squeeze every case corresponding to a discriminant into the core body; use tables when appropriate.
- Do not force optional modules such as key insight, common error, naming intuition, necessary background, low-frequency recognition, or link just to have them.
- Do not use past questions and assignments to pretend to predict the exam precisely.
- Do not use page limits to compress knowledge; also do not write long explanations that turn the overview map into lecture notes.
- Do not use any importance level other than 【Especially Important】, 【Important】, 【General】, and 【Unimportant】.

## XVI. Final Self-Check Checklist

- [ ] Has the internal knowledge network first been completed according to the Knowledge Network Construction Prompt?
- [ ] Does the final body content come from the internal knowledge network rather than temporary additions from memory?
- [ ] Is the overview map generated by whole-course knowledge loops rather than by week?
- [ ] Are level-1 headings, major summaries, lower-level directories, and cross-integrated summaries divided reasonably?
- [ ] Does the core chain list only nouns, and do relationship explanations return to the corresponding summaries?
- [ ] Is the core load of each major summary roughly within 4-8 items, with no forced padding?
- [ ] Have high-density topics been split, and have low-density subordinate contents been moved down?
- [ ] Does the core module consider formulas, methods, theorems, conclusions, concepts, and typical models together?
- [ ] Do formulas prioritize parent formulas, finished formulas, law formulas, judgment formulas, and boundary/initial/conservation relationships?
- [ ] Are common problem-solving conclusions retained, and are judgment results placed in tables when suitable?
- [ ] Do model-driven courses retain structure, conditions, core relationships, and uses, rather than only formulas?
- [ ] Are necessary background, low-frequency recognition, naming intuition, and cross-knowledge links added only when truly valuable?
- [ ] Does each major summary have a small number of credible question-type entrances without pretending to predict the exam?
- [ ] Are only the four importance tiers used?
- [ ] Is the PDF A4 portrait, with clear formulas, readable tables, and no overlap or broken text?

## XVII. Final Execution Instructions

Please execute strictly.

After receiving the materials, the Knowledge Network Construction Prompt, and this prompt:

1. Internally construct the complete knowledge network without outputting intermediate explanations to me.
2. Generate a whole-course vertical Markdown printable overview map according to this prompt.
3. Convert it to A4 portrait PDF and complete page-by-page inspection.
4. Finally send only the PDF download link.
