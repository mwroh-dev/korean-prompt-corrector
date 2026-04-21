# korean-prompt-corrector

**Detects structural ambiguity in Korean AI prompts and produces a corrected version through a 4-phase HARD GATE protocol.**

Korean prompts frequently omit subjects, use deictic pronouns (이거/저거/그거), rely on vague adjectives (자연스럽게/깔끔하게), and hedge with softened negatives (가능하면/~면 어떨까요). These patterns don't confuse human readers — but they cause AI agents to hallucinate intent.

`korean-prompt-corrector` fixes the structure, not the meaning.

---

## The Problem

Korean is a high-context language. Subjects drop. Objects implied. Tone softened. This works in human conversation because listeners share context. AI agents don't.

"이거 자연스럽게 고쳐줘" — three words of ambiguity. What is "이거"? What counts as "자연스럽게"? The agent guesses. The result is unpredictable.

This skill surfaces exactly those gaps, resolves them with the user, and outputs a prompt the agent can execute without guessing.

---

## How It Works

Four phases run sequentially. Each phase has a **HARD GATE** — a condition that must pass before proceeding. No phase can be skipped based on subjective judgment.

| Phase | What It Does | Method |
|-------|-------------|--------|
| **1 — Reference Clarity** | Resolves deictic pronouns and missing subjects | CSV rule lookup → auto-fix or escalate |
| **2 — Structure Cleanup** | Removes filler conjunctions, hedging expressions, mixed-task sentences | CSV rule lookup → immediate fix |
| **3 — Semantic Clarification** | Resolves ambiguous patterns (vague criteria, missing purpose, implicit expectations) | A/B/C pingpong via AskUserQuestion |
| **4 — Corrected Output** | Outputs the corrected prompt + change table + final rescan | P01–P15 full rescan |

**Clear patterns** (P02_single, P03, P07_in_session, P09, P10, P14, CONJ, HEDGE) are fixed immediately without asking.

**Ambiguous patterns** (P01, P02_ambiguous, P04, P05, P06, P07_out_of_session, P08, P11_ambiguous, P12, P13, P15) require A/B/C clarification before proceeding.

The skill is backed by three CSV datasets:

| File | Contents |
|------|---------|
| `data/korean_prompting_donts.csv` | P01–P15 pattern definitions (31 items) |
| `data/reference_clarity.csv` | Phase 1 referent resolution rules |
| `data/structure_cleanup.csv` | Phase 2 conjunction/hedging/structure rules |

---

## When to Use

**Use when the Korean prompt contains:**
- Deictic pronouns without a clear referent (이거/저거/그거/이런 느낌)
- Vague adjectives as the primary criterion (자연스럽게/깔끔하게/적당히)
- Omitted subjects or objects
- Prior-context dependency (아까처럼/처음 버전으로)
- Softened negatives used as requirements (가능하면/~면 어떨까요)
- Compressed messenger-style multi-task phrasing

**Skip when:**
- The prompt is already fully explicit (clear referents, measurable criteria, no implicit assumptions)
- The input is a simple yes/no or greeting (응 / ㅇㅇ / 좋아)
- The user says "그냥 진행해줘"
- The prompt is in English — this skill is Korean-only

---

## Installation

```bash
# git clone (recommended — includes data/ CSV files)
git clone https://github.com/mwroh-dev/korean-prompt-corrector
cp -r korean-prompt-corrector/SKILL.md korean-prompt-corrector/data \
  ~/.claude/skills/korean-prompt-corrector/
```

Invoke in Claude Code with `/korean-prompt-corrector`.

---

## Usage

```
/korean-prompt-corrector <korean prompt>
```

```
/korean-prompt-corrector 이거 자연스럽게 고쳐줘
/korean-prompt-corrector 아까처럼 해줘
/korean-prompt-corrector 분석하고 정리하고 번역해줘
/korean-prompt-corrector 가능하면 짧게 요약해주시면 어떨까요
```

---

## Files

```
korean-prompt-corrector/
├── SKILL.md                          # skill definition
├── data/
│   ├── korean_prompting_donts.csv    # P01–P15 pattern definitions
│   ├── reference_clarity.csv         # Phase 1 referent rules
│   └── structure_cleanup.csv         # Phase 2 structure rules
└── agents/
    └── openai.yaml                   # Codex / OpenAI interface
```

---

## License

MIT
