# Model & Effort Selection (ai-engineer)

Per-agent model assignments and override paths. Frontmatter in `agents/*.md` is the source of truth; keep this table in sync with it.

## Cost Tiers

| Model | Relative Cost | Use For |
|-------|---------------|---------|
| **haiku** | 1x (baseline) | Batch remediation, dependency mechanics (lockfiles, pins, CVE scans) |
| **sonnet** | ~20x haiku | Implementation, review, test/eval generation, serving work, routing |
| **opus** | ~40x haiku | Architecture decisions (RAG-vs-finetune-vs-prompt, agent topology, serving design) |

A haiku prompt over 100K tokens costs 5x its base rate, so a haiku agent with a
large context loses most of its price advantage.

## Effort Levels

`low`, `medium`, `high`, `xhigh`, `max`.

- The aliases resolve to Opus 5.6, Sonnet 5.6 and Haiku 5.5. All three accept `low`
  through `max`, so every `effort:` in the table is live, the haiku ones included.
  An organization or provider can hold an alias back; read the live value from `/model`.
- Effort comes from agent frontmatter (`effort:`); an Agent call can pass `effort` for one invocation.
- Reserve `xhigh` for the hardest long-chain reasoning: architecture trade-offs, root-causing an eval regression that spans retrieval + prompt + model, threat modeling an agent's tool surface.

## Per-Agent Assignment

| Agent | Model | Effort | maxTurns | Override path |
|-------|-------|--------|----------|---------------|
| `ai-engineer` (router) | sonnet | medium | 40 | — routes work to specialists |
| `llm-engineer` | sonnet | high | 50 | → `opus` for novel agent-loop design / cross-system RAG work |
| `ml-engineer` | sonnet | high | 50 | → `opus` for novel training recipes / multi-stage tuning (SFT→DPO) |
| `mlops-engineer` | sonnet | high | 50 | — sonnet sufficient for serving/pipeline work |
| `ai-prompt-engineer` | sonnet | high | 50 | — sonnet sufficient for eval-driven prompt iteration |
| `ai-architector` | opus | xhigh | 60 | already top tier; self-limits scope at Low complexity |
| `ai-test-generator` | sonnet | high | 50 | — sonnet sufficient for harness/pattern work |
| `ai-security-auditor` | sonnet | high | 50 | → `opus` for deep threat modeling |
| `ai-performance-engineer` | sonnet | high | 50 | → `opus` for deep trace analysis |
| `ai-code-fixer` | haiku | medium | 30 | — deterministic minimal-diff remediation |
| `ai-dependency-manager` | haiku | low | 20 | — mechanical lockfile/pinning operations |

## House Rules

- Standalone, pass `model` on every Agent call as a short alias (`opus` / `sonnet` / `haiku` / `fable`) rather than relying on frontmatter inheritance.
- Prefer aliases over pinned model IDs; pinned IDs go stale.
- Prefer `opus` over `fable` for overrides: `fable` is 1M-context by default and fails dispatch on accounts without 1M usage credits.

## Applying an Override

**Standalone only.** Under an orchestrating plugin pass no `model`: each agent runs
on its frontmatter tier, and the orchestrator can deny a call that asks for a higher
one.

Pass `model` on the Agent call; it applies to that invocation only. Override `ai-performance-engineer` or `ai-security-auditor` to `opus` only when the investigation spans several subsystems or needs long-chain causal reasoning; the sonnet/high default covers most work.

```
Agent({ subagent_type: "ai-engineer:ai-performance-engineer",
        model: "opus",
        prompt: "Root-cause the 40% throughput regression across the retriever, KV-cache config, and vLLM serving traces…" })
```

Both stay review-only at any model (no Write/Edit in `tools`); fixes route to `ai-engineer:ai-code-fixer`.
