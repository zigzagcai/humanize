## KernelPilot Knowledge And Profile Evidence

KernelPilot mode is enabled for this RLCR session.

Bundled knowledge root:
`{{KERNEL_PILOT_KNOWLEDGE_ROOT}}`

Before planning or choosing an optimization direction, read:

- `{{KERNEL_PILOT_KNOWLEDGE_ROOT}}/knowledge/README.md`
- `{{KERNEL_PILOT_KNOWLEDGE_ROOT}}/knowledge/topics/index.md`
- the most relevant topic page, for example `normalization.md`,
  `activation-fusion.md`, `matmul-gemm.md`, `attention.md`, or `kv-cache.md`
- the most relevant framework page, usually `frameworks/sglang.md` for SGLang
- `{{KERNEL_PILOT_KNOWLEDGE_ROOT}}/kernel-source-catalog.md`
- `{{KERNEL_PILOT_KNOWLEDGE_ROOT}}/profile-evidence.md` before interpreting NCU

Kernel rules:

- Prefer code, tests, benchmarks, open PRs, and issues before blogs or articles.
- Treat external kernels as prior art; do not copy tuned kernel bodies.
- Candidate kernels default to native CUDA C++ (`.cu` / `.cuh`) unless the user
  explicitly asks for another language.
- Keep source framework repos read-only unless the user explicitly asks for an
  in-place patch.
- For framework kernels, create or use a fresh standalone optimization repo with
  its own torch binding, correctness tests, benchmark, attempt ledger,
  optimization ledger, and NCU artifacts.

Ledger requirements:

- Attempt ledger: record every tried version, including correctness failures and
  no-speedup attempts.
- Optimization ledger: record only correct versions that improve performance.
- Research ledger: `{{KERNEL_PILOT_RESEARCH_LEDGER}}`

For every source-derived idea, record source repo or local knowledge file, exact
path or URL, hypothesis, measured result, speedup if any, and a do-not-reread
key.

Plateau rule: after two consecutive rounds with less than 1% improvement over
the prior best, do a research expansion before the next optimization edit. Read
at least 50 new code-first sources before prose sources, log each source in the
research ledger, and do not reread logged sources unless they changed or support
a materially different hypothesis.
