## KernelPilot Review Checks

KernelPilot mode is enabled for this RLCR session.

During review, verify:

- The agent consulted bundled knowledge before choosing optimization directions:
  `{{KERNEL_PILOT_KNOWLEDGE_ROOT}}`
- Source-derived ideas are recorded in `{{KERNEL_PILOT_RESEARCH_LEDGER}}` or the
  task's research/lineage ledger with exact source path or URL, hypothesis,
  measured result, speedup if any, and a do-not-reread key.
- If two consecutive rounds produced less than 1% improvement over the prior
  best, the next round performs research expansion before editing again.
- Research expansion reads at least 50 new code-first sources before prose
  sources, and does not reread already logged sources unless they changed or
  support a materially different hypothesis.
- Native CUDA C++ candidate rules are respected unless the user explicitly
  requested a different implementation language.
- NCU profile evidence is captured and interpreted via the bundled
  `profile-evidence.md` guidance when a result regresses, plateaus, or looks
  surprisingly fast.

If any required ledger or plateau-research rule is missing, classify it as a
Mainline Gap unless the plan explicitly excludes kernel optimization tracking.
