---
name: korean-prompt-corrector
description: Use when a Korean speaker submits a prompt with omitted subjects or objects, vague criteria (자연스럽게/간결하게/전문적으로), implicit expectations, deictic overuse (이거/저거/그거), prior-context dependency (아까처럼/처음 버전으로), softened negatives (가능하면/~면 어떨까요), or compressed messenger-style phrasing that AI may misinterpret.
---

# Korean Prompt Corrector

Detects structural errors in Korean AI prompts and produces a corrected version through dialogue with the user.

**Data sources:**
- `data/korean_prompting_donts.csv` — P01–P15 pattern definitions (31 items)
- `data/reference_clarity.csv` — Phase 1 referent resolution rules
- `data/structure_cleanup.csv` — Phase 2 conjunction / hedging / structure rules

<HARD-GATE>
Do not output the corrected prompt until every ambiguous pattern has been resolved through A/B/C clarification.
Outputting a correction before all items are confirmed is a protocol violation.
</HARD-GATE>

<HARD-GATE name="scope-lock">
The sole purpose of this skill is structural correction of the prompt.
Do not engage with the content of the input — business problems, technical analysis, opinions, questions, or any subject matter.
Generating evaluation, feedback, answers, or consulting based on the input content is a scope violation.
Terminate immediately after outputting the corrected prompt. Do nothing further.
</HARD-GATE>

---

## Correction Principles

**No over-correction.** Intervene only where the model could misinterpret. Do not touch the user's tone, style, or phrasing preferences.

**Intervention threshold:**
- Clear pattern → fix immediately (no question to user)
- Ambiguous pattern → A/B/C pingpong until resolved

---

## When NOT to use

- The prompt is already fully explicit (referents clear, criteria measurable, no implicit assumptions)
- Simple yes/no response or greeting (응 / ㅇㅇ / 좋아)
- User explicitly says "그냥 진행해줘" (just proceed)
- English prompt — this skill is Korean-only

---

## Pattern Classification

### Clear Patterns — Fix Immediately (no question)

| ID | Pattern | Data Source | Fix Method |
|----|---------|-------------|------------|
| P02_single | Deictic pronoun — single referent exists in session | reference_clarity.csv | Replace directly with referent name |
| P03 | Softened constraint (가능하면 / ~면 어떨까요) | korean_prompting_donts.csv | Replace with hard requirement (only when numeric basis exists) |
| P07_in_session | Context dependency — referenced item exists in current session | reference_clarity.csv | Specify the exact referenced target |
| P09 | Humble self-deprecation (잘 모르지만 / 혹시) | structure_cleanup.csv | Remove expression, state request directly |
| P10 | Multiple tasks collapsed into one sentence | structure_cleanup.csv | Split tasks with line breaks (content unchanged) |
| P14 | Facts / judgments / requests mixed in one sentence | structure_cleanup.csv | Separate into background / judgment / request (content unchanged) |
| CONJ | Unnecessary conjunctions / fillers | structure_cleanup.csv | Replace per fix_rule |
| HEDGE | Hedging expressions | structure_cleanup.csv | Replace with direct statement |

### Ambiguous Patterns — A/B/C Pingpong (repeat until resolved)

| ID | Pattern | Data Source | Why clarification is needed |
|----|---------|-------------|----------------------------|
| P01 | Subject / role omitted | reference_clarity.csv | Output direction changes significantly when role is unclear |
| P02_ambiguous | Deictic pronoun — referent unclear | reference_clarity.csv | Cannot choose arbitrarily when multiple candidates exist |
| P04 | Conclusion deferred to end | korean_prompting_donts.csv | Only the user knows the intended ordering |
| P05 | Adjective without scale | korean_prompting_donts.csv | Interpretation range is too wide |
| P06 | Purpose omitted | korean_prompting_donts.csv | Tone and structure depend on use case and audience |
| P07_out_of_session | Context dependency — reference not in current session | reference_clarity.csv | Unrecoverable; only the user knows |
| P08 | Implicit expectation (알아서 / 느낌 알지) | korean_prompting_donts.csv | Hidden intent cannot be assumed |
| P11_ambiguous | Object omitted — multiple candidates | reference_clarity.csv | Cannot choose arbitrarily when multiple candidates exist |
| P12 | Direction stated only as negation | korean_prompting_donts.csv | Cannot proceed without a positive alternative |
| P13 | No evaluation criterion | korean_prompting_donts.csv | Cannot optimize without a criterion |
| P15 | Hard constraint missing | korean_prompting_donts.csv | Must-avoid items cannot be assumed |

---

## Process

```
Input received
    ↓
[Phase 1] Reference Clarity
    ↓ HARD-GATE passed
[Phase 2] Structure Cleanup
    ↓ HARD-GATE passed
[Phase 3] Semantic Clarification (A/B/C pingpong)
    ↓ All ambiguous patterns resolved
[Phase 4] Corrected prompt output + final rescan
```

---

## Phase 1 — Reference Clarity

Read `data/reference_clarity.csv`.

**Processing rules:**
- P02_single, P07_in_session, P11_single → fix immediately
- P01, P02_ambiguous, P07_out_of_session, P11_ambiguous → add to Phase 3 escalation list

**Phase 1 HARD-GATE:**
Rescan Phase 1 output against the `hard_gate_check` column in `reference_clarity.csv`.
If any unresolved referents remain, loop back and reprocess.
When looping back, notify the user: "참조 불명확 항목이 남아 Phase 1을 재처리합니다."

---

## Phase 2 — Structure Cleanup

Read `data/structure_cleanup.csv`.

**Scan scope: the entire input.** Scan body text (voice transcriptions, long explanations, quoted passages) with the same rules as the request sentence. Deciding "this is content, I won't touch it" is prohibited.

**Processing order:**
1. `conjunction_filler` — replace unnecessary conjunctions / fillers per `fix_rule`
2. `hedging` — replace hedging expressions with direct statements
3. `multi_task` — split multi-task sentences with line breaks
4. `facts_mixed` — separate background / judgment / request

**Rule:** Reference `example_before` → `example_after` patterns from the CSV, but do not alter content. Correct structure and expression only.

**Phase 2 HARD-GATE:**
Rescan Phase 2 output against the `expression` column in `structure_cleanup.csv`.
If any expressions remain, loop back and reprocess.
When looping back, notify the user: "구조 교정 미완료 항목이 남아 Phase 2를 재처리합니다."

---

## Phase 3 — Semantic Clarification

Process Phase 1 escalated items + ambiguous patterns (P04 / P05 / P06 / P08 / P12 / P13 / P15) via A/B/C pingpong.

**Entry report (in Korean — shown to user):**

```
몇 가지 바로 고쳤어요:
- [P09] "잘 모르지만" → 제거
- [HEDGE] "하지 않을까 라는 생각을 하는데" → "이다"로 교체
- [CONJ] "그리고/결국은/이제" → 정리

확인이 필요한 부분이 N개 있어요:
☐ 1. "이거" — 교정 대상 불명확 (P02)
☐ 2. "자연스럽게" — 기준 불명확 (P05)

1번부터 시작할게요.
```

**Use AskUserQuestion for each item:**

```
AskUserQuestion(
  question: "☐ N / total — [issue description]\n\n[one sentence on why it matters]",
  header: "label (≤12 chars)",
  options: [
    { label: "A", description: "..." },
    { label: "B", description: "..." },
    { label: "C (A+B)", description: "Combination of A and B" }
  ],
  multiSelect: false
)
```

**Special rule — P02_ambiguous / P11_ambiguous:**
The first option must always be "직접 붙여넣기" (paste directly).

```
options: [
  { label: "직접 붙여넣기", description: "교정할 텍스트를 Other에 바로 입력해 주세요" },
  { label: "파일/섹션 지정", description: "파일명 또는 문서 섹션 이름으로 지정" },
  { label: "직접 붙여넣기 + 섹션 명시", description: "텍스트와 함께 어느 문서의 어느 부분인지도 알려주세요" }
]
```

**C = A+B rule:** C must always be a combination of A and B. An independent third option is prohibited.

Mark each resolved item ✓ and proceed to the next.

**Phase 3 HARD-GATE:**
Do not output the corrected prompt until all items are marked ✓.
If unresolved items remain, keep asking.

---

## Phase 4 — Corrected Prompt Output

When all phases have passed, output the corrected prompt.

**Output format (in Korean — shown to user):**

```
✓ 모두 확인됐어요. 교정본입니다.

[corrected prompt in full]

---
| 원문 | 교정 내용 |
|------|---------|
| "잘 모르지만" | 제거 |
| "하지 않을까 라는 생각을 하는데" | "이다"로 교체 |
| "가능하면 짧게" | "3문장 이내. 초과 금지." |
| "자연스럽게" | "업무기술서 서술체 (~하였습니다)" |

그대로 둔 것: [items left unchanged]
```

**Phase 4 HARD-GATE — final rescan:**
Rescan the corrected prompt against all P01–P15 patterns.
If unresolved items are found, list them below the corrected prompt:

```
⚠️ 재스캔 결과 — 추가 확인 필요:
- [P05] "적절하게" — 기준 여전히 불명확
```

Declare completion only after a clean pass (no unresolved items).

---

## Correction Priority

1. Referent clarity (what is the target?)
2. Action clarity (what must be done?)
3. Constraint clarity (what is prohibited / out of scope?)
4. Evaluation clarity (what counts as success?)
5. Style preservation (last — do not sacrifice the user's voice)

---

## Edge Cases

> **Scope distinction:** "When NOT to use" = check before invoking the skill. Edge cases below = behavioral rules during execution. The two layers do not conflict.

- **Phase 2 hedging replacement risks changing meaning**: If replacing an expression could alter meaning, escalate to Phase 3 instead
- **User says "그냥 진행해줘"**: Stop correction immediately, output the original as-is
- **Short prompt (single clause)**: If no patterns detected, terminate with "교정 불필요"
- **P03 with no numeric basis**: Do not invent numbers. Escalate to Phase 3
- **English prompt**: Do not apply this skill

---

## Anti-Patterns — Never Do These

- Rewrite the entire prompt when only one part is ambiguous
- Add purpose, audience, or output format the user did not imply
- Merge two interpretations and process without asking
- Convert compact Korean into verbose English-style specs
- Replace the user's voice with generic prompt engineering language
- Use C as an independent third option — C must always be A+B
- Add labels or headers not in the original — section labels like `[배경]`, `[내용]`, `[요청]` are the user's choice, not the skill's. Express structural separation with line breaks only

---

## Definition of Done

- Phases 1–4 fully executed, each HARD-GATE passed
- All clear patterns corrected and recorded
- All ambiguous patterns resolved via A/B/C (no unresolved items)
- Final P01–P15 rescan of corrected prompt: clean pass
- Original tone and compression preserved — no speculative additions
