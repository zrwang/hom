# hom — High Output Management, applied

A [Claude Code](https://claude.com/claude-code) skill that turns Andrew S. Grove's *High Output Management* into a **working management advisor**. You bring a real management situation; it diagnoses through Grove's frameworks and returns concrete, decisive, output-oriented guidance applied to your specifics.

> **Not a book summary.** The cardinal rule of the skill: *if the answer could have been written without having read the book, it's wrong.* The value is applying Grove's actual mechanics — the leverage equation, the limiting step, the TRM→style matrix, the six decision questions, the OKR formulation, the CUA control quadrant — to **your** problem.

## What it does

- **Diagnoses the real problem.** Your stated question is often not the lever — "we keep missing deadlines" might be a limiting-step, indicator, planning, or task-relevant-maturity issue. It names the underlying managerial issue first.
- **Routes to the right framework** and applies its exact mechanics to your situation (does the leverage math, drafts the actual OKR, picks the TRM level and matching style, runs the six questions).
- **Grounds every answer** in the book, with short verbatim quotes anchored by chapter.
- **Bilingual** — replies in your language (keeps Grove's key terms in English with a gloss).

## Coverage — all 16 chapters, 9 reference docs

| When you ask about… | It loads |
|---|---|
| Where your time should go / leverage / a manager's job | `references/00-foundations.md` — output equation, `Output = Σ(L×A)`, the 3 sources of high leverage |
| Bottlenecks / metrics / deadlines / dashboards / forecasting | `references/01-production-and-indicators.md` — limiting step, the paired-indicator rule, stagger chart |
| Overload / delegation / micromanaging vs. abdicating / span of control | `references/02-time-and-delegation.md` — monitor ≠ abdicate, 6–8 reports, interrupt control |
| One-on-ones / staff meetings / "too many meetings" | `references/03-meetings.md` — the one-on-one mechanics, mission-meeting discipline |
| Stuck decisions / "who decides?" / consensus that won't converge | `references/04-decisions.md` — free discussion → clear decision → full support, the six questions |
| Planning / OKRs / "always firefighting" / strategy | `references/05-planning-and-okr.md` — the 3-step process + the two OKR questions (the literal origin of OKRs) |
| Org design / reporting lines / centralize vs. decentralize / control | `references/06-organization-and-control.md` — Grove's Law, dual reporting, 3 modes of control × CUA |
| Motivation / managing a specific person / reviews / someone quit / promotions / comp / training | `references/07-people.md` — Maslow & the sports analogy, the TRM→style matrix, the 3 L's, the Peter Principle |
| "How am I doing as a manager?" | `references/diagnostic.md` — Grove's closing self-audit, as probes |

## Install

The repository **is** the skill (its root is the skill folder), so clone it straight into your Claude Code skills directory:

```bash
git clone https://github.com/zrwang/hom.git ~/.claude/skills/hom
```

Restart Claude Code (or start a new session) and the `hom` skill will be available.

## Use

Just ask a management question, or invoke it explicitly:

```
/hom how often should I run one-on-ones with each of my three leads?
/hom is our Q3 OKR set any good?            (paste the OKRs)
/hom my best engineer is unhappy and slipping — what do I do?
/hom run the HOM checklist on me
```

It works in **four modes** (auto-detected): **advise** (default), **audit** (run the self-audit on your practice), **review** (critique a plan / OKR set / 1:1 agenda / review draft through Grove's lens), and **explain/coach**.

## How it works

`SKILL.md` is the always-loaded brain: the core mental model, a situation→framework routing table, the workflow, and guardrails (apply-don't-summarize, be decisive, real quotes only, adapt 1983/1995 framing to today). The `references/` docs hold the detailed mechanics and are loaded **on demand** — only the doc(s) a given question needs.

It was built by extracting the entire book in a structured pass, so the reference docs preserve Grove's exact equations, matrices, lists, and quotes (cited by chapter) rather than loose paraphrase.

## Attribution & fair use

This skill is an independent, transformative tool based on **_High Output Management_ by Andrew S. Grove** (Vintage Books, 1983 / 1995 / 2015). It contains short verbatim excerpts quoted for commentary, education, and criticism, each attributed by chapter — believed to be fair use. It does **not** include the book's text, and is **not** affiliated with, authorized, or endorsed by Andrew Grove, his estate, or the publisher. If you find the frameworks useful, **read the book** — it deserves your money and your time.

## License

The skill's original text (routing, framework distillations, structure, code) is released under the [MIT License](./LICENSE). Quoted excerpts from *High Output Management* remain © Andrew S. Grove and are used under fair use; the MIT grant does not extend to them.
