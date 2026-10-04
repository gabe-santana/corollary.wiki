Every term Corollary uses, in one place. Each entry links to the part of the documentation that explains it properly.

| Term | Meaning |
|---|---|
| **Belief** | A claim plus everything needed to trust it: a key, a value, a source, a confidence and a timestamp. Immutable. [Concepts](https://gabe-santana.github.io/corollary/concepts/#beliefs) |
| **Belief base** | The `BeliefBase`: the graph of beliefs and justifications, and the kernel that labels it. It is the agent's state. [Guide](https://gabe-santana.github.io/corollary/guides/belief-base/) |
| **Key** | The name of a fact, such as `revenue:Q2`. No whitespace, `@` or braces. [Concepts](https://gabe-santana.github.io/corollary/concepts/#keys-and-revisions) |
| **Revision** | A belief for one value of a key. A different value creates a new revision instead of changing the old one. |
| **Ref** | The name of a revision, such as `revenue:Q2@2`. A key means "the currently believed revision"; a ref means exactly that one. |
| **Justification** | A reason to believe something: it links antecedents to a conclusion and records how (a premise's source, a rule, or a model). [Concepts](https://gabe-santana.github.io/corollary/concepts/#justifications) |
| **Premise** | A belief grounded directly in a source (a tool, a document, a person), with no antecedents. |
| **Antecedent** | A belief a justification depends on. |
| **IN / OUT** | Whether the kernel currently believes a revision. Computed, never set: `IN` when it isn't retracted and at least one justification is valid. [Concepts](https://gabe-santana.github.io/corollary/concepts/#status-in-and-out) |
| **Well-founded** | Beliefs that only support each other in a cycle are `OUT`: belief can't be bootstrapped from circular reasoning. |
| **Retract** | Withdraw a belief. Everything that depended on it goes `OUT` at once. |
| **Propagate** | Re-derive what lost support, and report the diff (a `Propagation` of `Change`s). [Concepts](https://gabe-santana.github.io/corollary/concepts/#retraction-propagation-and-repair) |
| **Repair** | `Agent.repair()`: propagate, using the model to re-derive model claims from their inputs' current values. |
| **Early cutoff** | When a re-derived value equals the old one, the cascade stops there. |
| **Rule** | A pure, named Python function that derives a value. Re-run automatically; replayed by the verifier. |
| **Claim contract** | The JSON format a model must answer in: `call_tool`, `cite`, `claim` and `answer` actions. [Guide](https://gabe-santana.github.io/corollary/guides/contract/) |
| **Projector** | Builds each model context from `IN` beliefs only, so a retracted fact is absent, not flagged. |
| **Dependency policy** | How the runtime decides what a model claim depends on: `conservative` (everything it saw) or `declared` (what it lists). [Guide](https://gabe-santana.github.io/corollary/guides/agents/#dependency-policies) |
| **Narrowing** | `Agent.narrow()`: prune a claim's dependencies by ablation, asking the model again without each one. |
| **Conflict** | Two `IN` revisions of one key with different values, or a violated constraint. [Guide](https://gabe-santana.github.io/corollary/guides/conflicts/) |
| **Resolver** | A policy that settles conflicts, such as `PreferSource` or `AskHuman`. |
| **Proof** | A snapshot of the graph a conclusion follows from: renderable, exportable, diffable and verifiable. |
| **Verifier** | Deterministic checks over a proof: structure, grounding, arithmetic, citations, time and numeric provenance. [Guide](https://gabe-santana.github.io/corollary/guides/verification/) |
| **Confidence** | A number in [0, 1] for how much to trust a belief, separate from its `IN`/`OUT` status. [Guide](https://gabe-santana.github.io/corollary/guides/confidence/) |
| **Trust ledger** | The record of when each source turned out right or wrong, from which its reliability is learned. |
| **Origin** | An independence group: sources with the same origin (two tools reading one database) count once when they agree. |
| **Corroboration** | Agreeing premises from independent origins combine by noisy-OR. |
| **Validity window** | `ttl` or `valid_until`: when a piece of evidence expires and its belief goes `OUT`. [Guide](https://gabe-santana.github.io/corollary/guides/time/) |
| **Half-life** | Makes a premise's confidence fade over time without changing its status. |
| **Snapshot** | A belief base saved as plain JSON with `save()` and restored with `load()`. [Guide](https://gabe-santana.github.io/corollary/guides/persistence/) |
