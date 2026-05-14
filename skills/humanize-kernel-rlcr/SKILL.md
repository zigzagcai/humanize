---
name: humanize-kernel-rlcr
description: End-to-end Codex skill for GPU kernel optimization with Humanize. Use when a user wants one prompt to generate/refine a plan, start RLCR, and automatically include KernelPilot knowledge, code-first research, Nsight Compute profile evidence, and plateau research ledgers.
type: flow
user-invocable: false
disable-model-invocation: true
---

# Humanize Kernel RLCR

Use this flow as the single Codex entrypoint for GPU kernel optimization.
It combines the old `humanize-gen-plan`, `humanize-refine-plan`, and
`humanize-rlcr` steps into one interaction.

## Runtime Root

The installer hydrates this skill with an absolute runtime root path:

```bash
{{HUMANIZE_RUNTIME_ROOT}}
```

All commands below assume `{{HUMANIZE_RUNTIME_ROOT}}`.

## What This Skill Does

1. Turn the user's rough kernel request into a concrete Humanize plan.
2. Refine that plan in-place before implementation.
3. Start RLCR with KernelPilot mode enabled.
4. Keep KernelPilot knowledge, Nsight profile evidence, and plateau research
   rules available in every RLCR round.

## Required Workflow

### 1. Create A Draft Plan

If the user did not provide an existing plan file, create one at:

```text
docs/humanize-kernel-plan.md
```

The plan must include:

- a clear target kernel or operator
- target hardware and source framework repo
- correctness tests and benchmark requirements
- hard naive CUDA kernel implementation rule
- standalone repo requirement when optimizing framework kernels
- attempt ledger and optimization ledger requirements
- Nsight Compute profile evidence requirements
- plateau research expansion requirements

If a plan file already exists, use it as the draft.

### 2. Refine The Plan

Before starting RLCR, refine the plan once:

- remove ambiguous instructions
- make acceptance criteria testable
- add missing kernel-specific ledgers
- add the KernelPilot knowledge and profile evidence requirements below
- avoid asking the user unless a missing decision blocks safe execution

### 3. Start RLCR

Run:

```bash
HUMANIZE_KERNEL_PILOT=1 "{{HUMANIZE_RUNTIME_ROOT}}/scripts/setup-rlcr-loop.sh" docs/humanize-kernel-plan.md
```

If the user supplied a different plan path, pass that path instead.
If setup exits non-zero, stop and report the error.

### 4. Follow The Loop

For each RLCR round:

1. Read the current prompt under `.humanize/rlcr/<timestamp>/`.
2. Follow the KernelPilot knowledge instructions in that prompt.
3. Implement exactly one focused kernel optimization direction.
4. Update required ledgers.
5. Commit changes.
6. Write the required summary.
7. Stop normally and let the Humanize Stop hook review the round.

## KernelPilot Defaults

KernelPilot mode adds these defaults to RLCR:

- read bundled knowledge before planning or choosing optimization directions
- prefer code, tests, benchmarks, and open PRs/issues before prose sources
- use Nsight Compute profile evidence for regressions, plateaus, and surprising wins
- keep framework source repos read-only unless explicitly told otherwise
- implement candidate kernels as naive, hand-written CUDA C++ (`.cu` / `.cuh`)
  kernels only; do not use Triton, CuTe DSL, CUTLASS, ThunderKittens,
  torch.compile, library dispatch, or framework DSLs as candidate
  implementations
- create standalone optimization repos for framework kernels unless the user
  explicitly asks for an in-place framework patch

## Hard Implementation Constraint

KernelPilot mode is for naive CUDA kernel work. Baselines and prior art may come
from Python, Triton, CuTe DSL, CUTLASS, framework kernels, papers, blogs, or PRs,
but every implemented candidate must be a plain hand-written CUDA C++ kernel in
`.cu` / `.cuh` plus the minimal binding and benchmark code needed to test it.

If a task cannot be represented as a naive CUDA kernel candidate, stop and report
the mismatch instead of switching implementation languages.

## Plateau Rule

If two consecutive rounds improve the prior best by less than 1%, do a research
expansion before the next optimization edit:

- read at least 50 new code-first sources before prose sources
- include local knowledge files, framework code, tests, benchmarks, open PRs,
  and issues
- log each source with a do-not-reread key
- record the idea source, hypothesis, measured result, and whether it improved
  performance
- do not reread logged sources in later rounds unless they changed or support a
  materially different hypothesis

The research ledger preserves useful optimization context across long RLCR
sessions and context compaction.
