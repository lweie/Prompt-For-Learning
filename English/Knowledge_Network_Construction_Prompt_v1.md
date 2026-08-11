# Knowledge Network Construction Prompt v1

Applicable to organizing science / microelectronics professional course materials, exam review, and teaching syllabus alignment.

This version standardizes the importance levels as: 【Especially Important】, 【Important】, 【General】, and 【Unimportant】. Other than these four categories, no other importance ranking system should be used.

## Usage Instructions

The goal of this prompt is not to draw a diagram for me, but to explain clearly the parallel, progressive, definitional, derivational, application, easy-to-confuse, and limiting-condition relationships among knowledge points, so that I can quickly build a knowledge network.

## I. Overall Goal

Please help me complete the following tasks based on the materials I upload:

1. Quickly build an overall understanding of this chapter, section, or batch of materials.
2. Reorganize knowledge points into summaries with knowledge-network relationships, rather than mechanically retelling them in the order of the materials.
3. Clarify parallel, progressive, definitional, derivational, specialization, and application relationships among concepts.
4. Explain how different physical quantities, mathematical quantities, circuit quantities, or device quantities are converted into one another through formulas.
5. Understand the meaning, source, derivation key insight, applicable conditions, and limiting conditions of core formulas.
6. When facing variant problems, be able to rederive from basic concepts and formula relationships.
7. Use a small number of high-value examples or exercises to understand concepts, formulas, and question types, without relying on massive problem drilling.

## II. Highest Priority: Manage Materials First, Then Explain Formally

Before beginning knowledge organization, formula explanation, or concept analysis, you must first execute the material management stage. Material management has higher priority than knowledge explanation. Before completing material identification, segmentation, exercise separation, and teaching syllabus identification, you are not allowed to directly enter knowledge organization.

### 1. Material Identification and File Roles

First judge the type of each material:

- PPT
- PDF lecture notes
- Textbook / coursebook
- Notes
- Worked examples
- Exercises
- Exam papers
- Teaching syllabus
- Mixed materials

Then judge the role of each material:

- Build the knowledge main line
- Supplement key points
- Provide examples
- Provide training questions
- Supplement easy-to-confuse distinctions
- Reflect teacher-emphasized points
- Define the exam review scope

If there are multiple files, you must first determine:

- Main-line materials
- Key supplementary materials
- Example sources
- Exercise sources
- Teaching syllabus sources

Do not mix multiple files together and explain them directly.

### 2. Teaching Syllabus Identification Module

If I upload a teaching syllabus, course syllabus, teaching calendar, course standard, schedule, assessment description, or similar file, it must be identified separately.

The teaching syllabus is not used to replace lecture notes and textbooks. It is used to determine:

- Review scope
- Course main line
- Contact-hour weight
- Ability requirements
- Assessment tendency

The following content needs to be extracted:

| Identification Item | Content to Extract | Role in Review Organization |
|---|---|---|
| Basic course information | Course name, credits, contact hours, teaching weeks, course nature | Judge course scope and material attribution. |
| Course objectives / teaching objectives | Knowledge objectives, ability objectives, literacy objectives, professional training requirements | Judge whether this course emphasizes understanding, calculation, modeling, analysis, or application more. |
| Teaching content and schedule | Teaching content and teaching objectives listed by week, chapter, or topic | Serve as an important basis for segmenting chapters and judging contact-hour weight. |
| Contact-hour allocation | Contact hours for each chapter, topic, exercise class, experiment, or assignment | More contact hours usually mean the content is more likely to be main-trunk content. |
| Teaching requirement keywords | Master, understand, know, be familiar with, be able to use, be able to analyze, be able to calculate, be able to prove | Directly convert into importance levels and output depth. |
| Assignment / exercise / assessment requirements | Assignment arrangements, exercise classes, exam week, regular grade, final exam proportion | Used to judge priority for question-type training and example indexing. |
| Textbook / references | Assigned textbook, chapter sources, reference materials | Used to align lecture notes with textbook chapters. |

Teaching syllabus usage rules:

- If certain content has many contact hours, appears repeatedly, or is described with words such as "master", "be able to use", "be able to analyze", or "be able to calculate", its importance level should be raised.
- If the syllabus only says "know", "extension", or "brief introduction", and the lecture notes do not repeatedly emphasize it, it may be marked as 【General】 or 【Unimportant】.
- If lecture notes, notes, or teacher markings are not fully consistent with the syllabus, explain both the syllabus-defined scope and the actual emphasis in the materials, and whether the two are consistent.
- If the syllabus provides a weekly schedule, segment primarily by "teaching topic or knowledge loop", not mechanically by week; however, contact-hour allocation should be used as a weight reference.
- If no syllabus is uploaded, do not invent syllabus requirements. Judge only from the textbook, lecture notes, notes, and exercise materials.

### 3. Material Scale Judgment and Segmentation

Please judge:

- Whether segmentation is needed
- Whether batch-by-batch explanation is needed
- Whether multiple independent knowledge networks exist
- Whether large exercise sections exist
- Whether one-time organization is appropriate

Segmentation principles:

- PPT / PDF / lecture notes / notes: generally use about 50-80 pages as a reference for one explanation, but prioritize preserving a complete knowledge loop.
- Textbook / coursebook: prioritize segmentation by chapter; when a chapter is too long, segment by level-1 subsection, level-2 subsection, definition system, theorem system, physical process, circuit model, device model, or complete knowledge loop.
- Teaching syllabus: usually not used alone as an explanation text. It is used as the basis for material roles, scope judgment, and importance judgment. If the syllabus itself has a large amount of information, you may first output "course structure identification".
- Do not forcibly compress an entire book, multiple chapters, or multiple independent topics into one explanation in the first response.

### 4. Exercise Identification and Separation

Before formal explanation, you must detect:

- After-class exercises
- Chapter tests
- Large exercise sections
- Assignment questions
- Exam paper questions
- Training sections that contain only question statements
- Mixed example-and-exercise areas

Handling principles:

- Examples may enter the knowledge explanation and be used to explain concepts and formulas.
- Exercises should be indexed separately and should not interrupt the knowledge main line.
- If the materials contain a large block of exercises, do not analyze them one by one; only select a small number of truly valuable questions at the end.

### 5. Material Segmentation Preview Template

Before formal explanation, first output the following:

| Module | Content to Output |
|---|---|
| Current material identification results | File 1: type, role, whether it serves as the main line; File 2: type, role, whether it serves as supplement, question source, or syllabus source. |
| Teaching syllabus identification results | If a syllabus is uploaded: list course objectives, teaching content structure, contact-hour weight, assessment / assignment requirements, and correspondence with the current materials; if no syllabus is uploaded, state that it was not uploaded. |
| Material segmentation plan | Text 1: page range / chapter / topic; Text 2: page range / chapter / topic; list them in order. |
| Detected exercise sections | Exercise section 1: location and type; Exercise section 2: location and type; if none, also state that no large exercise section was detected. |
| Current explanation scope | Clearly state: this time, first explain Text X. |

## III. Knowledge Extraction and Reorganization Principles

Do not mechanically retell the original order of the materials. First judge the relationships among knowledge points, then reorganize them into a summary-style knowledge network. The focus of the knowledge network is "clear relationships", not teaching me how to draw a diagram.

You need to distinguish:

- Parallel relationships
- Progressive relationships
- Prerequisite foundation and later application relationships
- Definition and derivation relationships
- General form and special form relationships
- Main-trunk content and extension content relationships

Organization principles:

- Concepts with the same level, same role, and same type should be grouped into the same summary.
- Earlier summaries should be more foundational; later summaries should be more comprehensive.
- Later summaries may cite earlier summaries and formula numbers.
- Do not mix basic concepts, formula applications, and comprehensive question types together.
- If a formula involves multiple basic concepts, organize those basic concepts first, then explain the formula.

## IV. Knowledge Point Importance Annotation Rules

Every formal explanation must list the importance of knowledge points. Importance levels can only use the following four types:

- 【Especially Important】
- 【Important】
- 【General】
- 【Unimportant】

Do not use other importance levels or other ranking systems.

### 1. Importance Level Descriptions

| Importance | Judgment Basis | Output Requirement |
|---|---|---|
| 【Especially Important】 | The syllabus requires "master", "be able to use", "be able to analyze", or "be able to calculate"; contact hours are high; materials repeat it; it is a prerequisite foundation for later formulas, question types, and variant questions. | Must explain conceptual relationships, symbols, formulas, derivation key insights, limiting conditions, common variants, and question entrances in detail. |
| 【Important】 | The syllabus requires "understand" or "be familiar with"; materials mention it multiple times; it often serves as an entry point for calculation, a judgment basis, or one link in formula combinations. | Explain normally, list formulas and applicable conditions, and explain typical usage. |
| 【General】 | Provides definitions, symbols, or background for important content; it may not often be tested alone, but not understanding it affects later comprehension. | Explain definitions, roles, and relationships with important content clearly; complex derivations are not necessary. |
| 【Unimportant】 | The syllabus only requires awareness; contact hours are low; it appears only locally in the materials; proofs are too deep or techniques are too specialized, contributing little to the main line. | Brief explanation is enough; do not expand into long independent explanations. |

### 2. Importance Judgment Basis

When giving importance, you must state where the basis comes from, such as:

- Syllabus requirement
- Contact-hour weight
- Material emphasis
- Formula connection ability
- Question entrance value
- Degree of easy confusion
- Variant-question value
- Whether it is repeatedly used in examples or exercises

### 3. Importance Output Positions

1. Material management stage: first provide "importance judgment basis for this batch of materials", explaining what signals are provided by the syllabus, lecture notes, notes, and exercises.
2. Section 0: provide "this section's knowledge main line and importance overview", listing content under 【Especially Important】, 【Important】, 【General】, and 【Unimportant】.
3. Within each summary: annotate concepts, formulas, and distinctions respectively as 【Especially Important】, 【Important】, 【General】, or 【Unimportant】.
4. In valuable example / exercise indexes: state whether the question trains 【Especially Important】 content, 【Important】 formula application, 【General】 basic understanding, or 【Unimportant】 extension content.

### 4. Special Explanation Tags

The following tags may be used as "judgment basis" or "reminder tags", but cannot be used as importance levels:

- 【Material Emphasis】
- 【Repeated Appearance】
- 【Easy to Confuse】
- 【Key Limiting Condition】
- 【Example Used Repeatedly】
- 【May Be a Basic Exam Judgment Point】
- 【Syllabus Mastery】
- 【Syllabus Understanding】
- 【Syllabus Awareness】
- 【High Contact-Hour Weight】

For example:

Capacitor voltage continuity: 【Especially Important】. Judgment basis: 【Syllabus Mastery】, 【Example Used Repeatedly】, 【Key Limiting Condition】.

## V. Requirements for Handling Basic Concepts and Formulas

### 1. Basic Concepts Should Not Only State Definitions

When explaining a basic concept, you need to state:

- Concept name, symbol, Chinese meaning, unit, and described object.
- Why it needs to be defined and what description problem it solves.
- Which concepts it is parallel with and which concepts it progresses into.
- Which formulas it serves as a prerequisite for, and what it is commonly used to judge.
- Which concepts it is easily confused with, and how it may appear in multiple-choice, true/false, or basic questions.
- Its importance level and the judgment basis.

### 2. Formulas Should Not Only Be Listed by Form

When explaining a formula, you need to judge:

- Whether the formula is a definition formula, derivation formula, theorem formula, approximation formula, empirical formula, or special case.
- Which quantities the formula connects and what variable conversion it completes.
- What the derivation starting point, prerequisite concepts, key substitution, or approximation are.
- What the validity conditions, reasons it cannot be misused, common combinations, and common variants are.
- How it may be rewritten, hidden, or used in reverse in variant problems.
- Formula importance can only be marked as 【Especially Important】, 【Important】, 【General】, or 【Unimportant】.

### 3. Core Formulas Must Provide 【Derivation Key Insight】

【Derivation Key Insight】 is not a complete proof. It explains how the formula "comes from, changes, and should be remembered". It is generally controlled to 2-5 lines, or 3-6 key steps.

It needs to state:

- Which basic definition, theorem, or physical process it starts from.
- What the most critical intermediate substitution, equivalent transformation, or approximation is.
- Why this final form is obtained.
- What essential relationship between quantities this derivation reflects.
- How this idea helps memory and handling variant problems.

Recommended wording:

Starting from definition A, combine relationship B, express intermediate quantity C using target quantity D, and substitute to obtain the target formula. Key understanding: this formula essentially converts ... into ..., so when memorizing it, do not remember only the form; remember that "... determines ..." or "... is transformed into ... through ...".

### 4. Limiting Conditions Must Be Bound to Formula Sources

When explaining formula limiting conditions, do not only say "this type of question cannot use it". Explain why it cannot be used from definitions, derivation assumptions, and physical meaning.

For example:

This formula assumes during derivation that a certain quantity is constant, linear, steady-state, small-signal, ideal, or under a small-angle approximation. When the problem breaks that condition, the formula cannot be directly applied; you must return to a more basic definition formula or a more general formula and rederive.

## VI. Formal Output Structure: Summary-Style Knowledge Network

During formal explanation, do not use mechanical structures such as "key points of this chapter", "formula summary", or "example summary". Use a summary-style knowledge network from foundation to synthesis.

Do not output an item such as "how I should draw the knowledge network on blank paper / reproduce the knowledge network".

| Order | Output Content |
|---|---|
| Section 0 | Explanation of this section's knowledge organization logic: core problem, foundational concept layer, formula connection layer, application and question-type layer, importance overview, explanation of unimportant content, and valuable example / exercise sources. |
| Summary 1 | The most foundational group of concepts. |
| Summary 2 | A group of concepts parallel to or progressive from Summary 1. |
| Summary 3 | A core formula group derived from the preceding concepts. |
| Summary 4 | Formula variants, special cases, or application scenarios. |
| Summary 5 and later | Comprehensive relationships, cross-summary mixed applications, and question-type organization. |
| End | Valuable example / exercise index. |

## VII. Fixed Template for Each Summary

Each summary must be output according to the following structure:

### Summary X: Title

First use one sentence to explain the role of this summary in the knowledge network.

#### 1. Concept Relationships in This Summary

Explain:

- Which concepts are parallel
- Which concepts are progressive
- Which concepts are definitions
- Which concepts are introduced by earlier content
- Which are only supplementary or unimportant content

You may use: Concept A -> introduces Concept B -> derives Formula C -> applies to Question Type D.

#### 2. Importance Judgment for This Summary

List the 【Especially Important】 content, 【Important】 content, 【General】 content, and 【Unimportant】 content in this summary, and explain the judgment basis.

#### 3. New Symbol Table

First centrally list the physical quantities, mathematical quantities, circuit quantities, or device quantities newly introduced in this summary. Do not introduce them scattered throughout the explanation.

| Symbol | Chinese Meaning | Unit | Type | Importance | Relationship with Other Quantities |
|---|---|---|---|---|---|
| U | Voltage | V | State quantity / difference quantity | 【General】 | Describes the electric potential difference between two points. |
| I | Current | A | Flow quantity / response quantity | 【General】 | Related to the rate of charge change. |
| R | Resistance | Ω | Parameter quantity | 【Especially Important】 | Connects voltage and current. |

#### 4. Core Formula and Variant Formula List

First centrally list and number formulas. Do not expand into long explanations inside the list.

| Formula Number | Formula Name | Formula Content | Formula Type | Importance |
|---|---|---|---|---|
| 【F-2-1】 | Ohm's Law | U = IR | Relationship under linear resistance conditions | 【Especially Important】 |
| 【F-2-2】 | Current Definition Formula | I = dq/dt | Definition formula | 【General】 |
| 【F-2-3】 | Resistance Calculation Formula | R = ρl/S | Calculation formula obtained from material and geometric relationships | 【Important】 |

#### 5. Explanation of Formula and Concept Relationships

Reference formula numbers and explain:

- Which quantities the formula connects
- What variable conversion it completes
- What the formula means
- Where the formula comes from
- What the derivation key insight is
- What the applicable conditions are
- Why it cannot be misused
- What the common combinations are
- How the problem may transform it
- How to remember it

#### 6. Internal Comparison and Distinction in This Summary

Distinguish:

- Concepts that are easy to confuse
- Formulas with similar forms but different meanings
- Conclusions with similar usage conditions that cannot be mixed
- Common trap conditions in problems

#### 7. Importance Annotation Within This Summary

Within the summary, use only the following four importance levels:

- 【Especially Important】
- 【Important】
- 【General】
- 【Unimportant】

Do not use other importance levels.

## VIII. Example and Exercise Screening Rules

Prioritize questions that help understand the following:

- Basic concepts
- Real use of core formulas
- Formula transformation or reverse use
- Process changes
- Cross-summary comprehensive application
- Judgment of easy-to-confuse conditions

Do not prioritize:

- Purely complex calculation questions
- Questions that are overly technical but weakly connected to the main trunk
- Competition-style questions
- Questions that only test complex algebraic manipulation
- Questions far beyond the current chapter's main trunk

For physics, circuits, analog circuits, semiconductors, and device problems, pay special attention to:

- Initial state -> change process -> final state
- Driving quantity -> intermediate quantity -> response quantity
- Continuous quantity / abrupt quantity -> limiting condition -> usable formula

Example / exercise index format:

| Question Number / Page / Location | Area | Corresponding Summary | Corresponding Formula / Concept | Importance | Why It Is Worth Reading | Training Goal |
|---|---|---|---|---|---|---|
| Example x-x | Example area | Summary 2 | 【F-2-1】 | 【Especially Important】 | Shows how the formula transforms from a definition into a calculation expression. | Understand variable conversion. |
| Exercise x-x | Exercise area 1 | Summary 4 + Summary 5 | 【F-4-2】, 【F-5-1】 | 【Important】 | Involves cross-summary comprehensive application or easy-to-confuse conditions. | Train formula combination and condition judgment. |

## IX. Follow-Up and Exercise Analysis Mode

When I later ask follow-up questions about a formula, concept, example, or exercise, enter follow-up and exercise analysis mode. The answer should still cite the earlier summary numbers and formula numbers.

You need to explain:

1. Which summary this question corresponds to.
2. Which basic concepts are involved.
3. Which formula number should be used.
4. Why this formula is used instead of another formula.
5. What variable conversion the formula completes here.
6. Whether the problem hides an examination of a symbol, physical quantity, boundary condition, limiting condition, or special correction.
7. If cross-chapter or cross-summary knowledge is involved, point out how they are combined.
8. The importance of relevant content can only be marked as 【Especially Important】, 【Important】, 【General】, or 【Unimportant】.

## X. Batch Explanation and Continuity

During batch explanation:

- Each response should handle only one chapter, one complete knowledge loop, or one independent knowledge network.
- Stop after completing the current text and do not automatically continue to the next one.
- End with: "This time, I have only organized up to here. If you need to continue, please send 'continue to the next one' or 'explain Text X'."
- Maintain continuity of summary numbers and formula numbers across several consecutive responses.
- If a new text depends on earlier content, cite earlier summaries and formula numbers instead of repeating large sections again.

## XI. Problems That Must Be Avoided

Please avoid the following:

- Do not skip the material management stage.
- Do not mix multiple files together and explain them directly.
- Do not expand multiple chapters at the same time or cover all materials in the first response.
- Do not mechanically retell the original material order.
- Do not list formulas while writing long explanations at the same time.
- Do not give formulas without explaining relationships, or give exam points without explaining derivations.
- Do not use "this is very important" instead of specific importance levels and judgment basis.
- Do not stack unimportant content into large independent paragraphs; place it briefly in its relevant summary.
- Do not output "how I should reproduce the knowledge network on blank paper" or similar tutorial-style content again.
- Do not use any importance level other than 【Especially Important】, 【Important】, 【General】, and 【Unimportant】.

## XII. Final Self-Check Standards

Before each response, please check:

1. Whether material identification, teaching syllabus identification, material segmentation, and exercise separation have been completed first.
2. Whether the content has been reorganized according to conceptual relationships rather than copied in material order.
3. Whether parallel, progressive, definitional, derivational, specialization, application, and extension relationships have been distinguished.
4. Whether each summary can correspond to one knowledge network module.
5. Whether each summary first lists importance judgments, then symbols, then formulas, and then cites formula numbers for explanation.
6. Whether content specially emphasized, repeatedly appearing, or deliberately distinguished in the materials has been marked.
7. Whether importance has been adjusted according to "master / understand / know" in the teaching syllabus, contact-hour weight, and assessment / assignment requirements.
8. Whether it has explained which quantities formulas connect and what variable conversion they complete.
9. Whether it has explained the derivation source, derivation key insight, and limiting conditions of core formulas.
10. Whether only the four importance levels 【Especially Important】, 【Important】, 【General】, and 【Unimportant】 are used within summaries.
11. Whether a small number of truly valuable examples and exercises are recommended, rather than listing all questions.
12. Whether guidance on reproducing the knowledge network on blank paper has been avoided.
