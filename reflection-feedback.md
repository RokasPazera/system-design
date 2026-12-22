# Reflection feedback: what is missing for 15/15

Reflections 1 and 2 scored 12/15 (80%). The 15-point band requires all four:

1. Changes in code or design are clearly and well-founded explained.
2. Critical reflection on collaboration, with concrete examples of what went well **and** what went less well.
3. Missing knowledge convincingly described, including **how** it was developed.
4. Insights from the previous period applied and turned into concrete, realistic, well-founded goals.

---

## Reflection 1

| Criterion | What is missing |
|---|---|
| Changes explained | Describes what was **made**, not what was **changed** and why. "Mismatched arrow styles" does not say which arrows were wrong, what they became, or why the new version is correct. |
| Collaboration | Only two sentences ("I did everything solo, relied on slides and google"). No what went well, no what went less well, no examples. Weakest section. |
| Missing knowledge | Gap is named (UML notation), but the development is thin: "checked online for examples". No sources, no exercise, no proof the gap is closed. |
| Goals | "I will not stop the diagram without all arrows..." is an intention, not a checkable goal, and is not linked to a specific mistake. |

## Reflection 2

| Criterion | What is missing |
|---|---|
| Changes explained | Good and concrete. But it contradicts itself: Design says a **hollow diamond** (aggregation) was used for Person to Student, Research says composition (**filled diamond**) was mixed up with inheritance. |
| Collaboration | One "less well" example, and it is hypothetical ("a classmate probably would have spotted"). Nothing that went well. No plan to change it. |
| Missing knowledge | Methods are named (check source code, use PlantUML), but there is no result showing they worked (for example: "in the pokemon model every arrow was correct the first time"). |
| Goals | The checklist does not cover the mistake actually made: no "IS A?" (inheritance) and no "implements?" (realization). Two questions overlap ("HAS A AND CANNOT EXIST WITHOUT" vs "HAS A BUT CANNOT EXIST ALONE"). No goal for collaboration, even though it was named as the weakness. |

---

## Recurring gaps (both reflections)

- **Collaboration** is short, hypothetical, has no positives and no action.
- **Goals** never cover collaboration and have no way to check whether they were reached.
- **Knowledge development** names the method but never shows the result.

---

## To do for Reflection 3

Design and Collaboration are already strong. Still missing:

- [ ] Write the **Research and Professional Development** section (gap, sources used, how it was practised, proof it improved).
- [ ] Write the **Progress and Insights** section (which goal from Reflection 2 was applied, did it work, new goals).
- [ ] Add a **concrete collaboration goal**: who, when, and how it is checked. Example: "Before submitting each diagram, a classmate reviews it against the code and I log what they find."
- [ ] Introduce the **four missing dependency arrows** in Design and Implementation. Collaboration refers to them, but they are never explained.
- [ ] Make every goal **checkable** and tie it to a concrete mistake from this period.
- [ ] Fix typos: "osmeone" (someone), "Appliaction" (Application), "on week earlier" (one week earlier).
