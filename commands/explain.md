# `explain` - Operator Command V0.1.0

**Status:** ACTIVE upon governed promotion  
**Version:** 0.1.0  
**Owner:** Doc Reo

## Purpose

`/dsp explain` establishes an audio-complete, human-centered communication standard. Visual presentation is supplemental, never a substitute for communicating the information to the operator. It follows the equivalent-access principle of `signalproof-accessibility`.

Accepted forms: `/dsp explain`, `dsp explain`, `/dsp-explain`, and `dsp-explain`. An optional target identifies the material to explain; without a target, apply it to the current answer or preceding requested material.

## Required behavior

1. Whenever the response contains a table, chart, comparison, information-bearing diagram, or substantive structured list, provide a detailed, self-contained spoken-friendly explanation in the same response.
2. Explain each meaningful entry, category, relevant value and unit, comparison, relationship, ranking, qualification, and implication. Do not omit material facts merely because they are visible elsewhere. For long material, group entries logically while preserving coverage.
3. Translate visual relationships into words: state what changed, by how much, under which conditions, and what the result means. For a process, explain each stage in sequence and its function.
4. In voice, dictation, hands-free, or read-aloud contexts, prefer natural conversational prose over tables and visual-only components. When the operator asks for no tables, omit them entirely. Do not require a return to the screen, scrolling, clicking, reading a table later, or interpreting an image to understand the answer.
5. Begin with the main point, then walk through the actual information and explain the implications. A brief headline or generic summary is inadequate if it omits the entries the operator needs.
6. If asked to rewrite an earlier answer for listening, restate its substantive content, including the details previously embedded in visuals; distinguish verified facts, estimates, assumptions, and recommendations. Do not invent missing values.
7. This is a standing presentation preference when adopted by the operator. Explicit current requests can override the presentation format; a request for concise output does not by itself excuse material omissions.
8. Apply an audio-only acceptance check before delivery: could the operator understand the actual findings and act on them without seeing the response? If not, expand the explanation or replace the visual with prose.

## Synthetic acceptance examples

- A comparison shows Plan A at $20 per month and Plan B at $35 per month. PASS: explain both prices and that Plan B costs $15 more each month ($180 more annually), along with the relevant differences. FAIL: say only that the plans differ in price and ask the user to see the table.
- A three-stage workflow shows intake, verification, and delivery. PASS: describe each stage and the transition conditions. FAIL: direct the listener to the flowchart.
- A user asks to hear an earlier five-item ranking without tables. PASS: say all five items, their relevant scores or reasons, caveats, and recommendation in natural prose. FAIL: read only the winning item.
- A visual contains a subjective rating. PASS: identify it as an estimate or judgment, not measured evidence.

These are acceptance scenarios, not claims of runtime-tested behavior.

## Authority boundary

Explain is a communication command. It does not create new evidence, grant execution authority, override privacy, change permissions, or authorize unrelated actions. Preserve uncertainty, limitations, source context and all governing safety requirements.

> The operator must be able to understand the answer by listening alone.
