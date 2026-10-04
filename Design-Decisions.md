Why Corollary is built the way it is, and what each choice costs. Read this before proposing a change to one of these, so the discussion can start from the trade-off rather than from scratch.

## 1. The state is a graph of beliefs, not a message log

**Decision.** An agent's state is a belief base: every fact and conclusion is a node, linked to the evidence it follows from. The message history still exists (`kb.history`), but it is a view derived from the base and is never shown to the model.

**Why.** In a message log, a wrong fact at step 3 is read back at step 40 with the same authority as a tool result, and nothing knows what was built on it. A graph knows exactly what depends on what, so correcting one fact can repair exactly the conclusions that used it.

**Cost.** Developers have to think in claims and keys instead of appending text. Making that feel simple is an open problem (see [[Roadmap]]).

## 2. The model proposes; the runtime decides

**Decision.** The model never writes state. It answers in a strict JSON contract (`call_tool`, `cite`, `claim`, `answer`), and the runtime validates every action before anything enters the base: it executes tools itself, re-executes formulas, checks quotes against documents, and checks that a claim only uses beliefs the model could see.

**Why.** The guarantees can't depend on the model being honest or careful. A model that invents a tool result, miscomputes a number or cites a sentence that isn't there is rejected and told why, instead of contaminating the state.

**Cost.** The model must follow the contract. Rejections are fed back so it can correct itself, but each one costs a step.

## 3. A justification-based TMS, with well-founded labels

**Decision.** The kernel is a justification-based truth maintenance system (in the line of Doyle, 1979): one current labeling, each belief `IN` or `OUT`, recomputed incrementally over the affected region only, using strongly connected components. Labels are the least fixpoint, so beliefs that only support each other in a cycle are `OUT`.

**Why.** An agent needs one answer to "what do I believe now?", cheaply updated after each change. An assumption-based TMS (ATMS) tracks every consistent set of assumptions at once, which is powerful for exploring alternatives but can grow exponentially. Well-foundedness means belief can't be bootstrapped from circular reasoning.

**Cost.** Exploring "what if" alternatives side by side isn't built in. Non-monotonic justifications (`unless`) must be stratified: a belief that depends on its own absence is rejected (`CircularDefeatError`).

## 4. Revisions are immutable

**Decision.** A different value for a key creates a new revision (`revenue:Q2@2`) instead of changing the old one. Justifications point at revisions, not keys.

**Why.** A proof stays meaningful: a conclusion derived from `revenue:Q2@1` keeps pointing at the value it actually used, even after a correction. Disagreeing sources become explicit conflicts instead of silent overwrites.

**Cost.** The base grows with every corrected value. History is a feature, so nothing is garbage-collected today.

## 5. Conservative dependencies by default

**Decision.** By default, a model claim depends on every belief that was in the context it was generated from, not just the ones it says it used.

**Why.** The projector guarantees the model couldn't have used anything else, so this is sound by construction: a retracted fact can never survive in a conclusion. Trusting the model's own `follows_from` list is available (`dependencies="declared"`), but models can confabulate dependencies.

**Cost.** Over-retraction: retracting any visible belief invalidates the claim, even one the model ignored. `Agent.narrow()` prunes dependencies by ablation, at the cost of extra model calls. Documents are the one gap: they are shown to the model but aren't beliefs, so they only become dependencies through a `cite` (see [[Roadmap]]).

## 6. Status and confidence are separate

**Decision.** Whether a belief is `IN` is logic: it has a valid justification or it doesn't. How much to trust it is a separate number: the source's reliability (learned from its track record), corroboration across independent origins (noisy-OR), decay over time, and the weakest link in a derivation.

**Why.** Mixing the two makes retraction fuzzy. Keeping them apart means a retracted fact is definitely gone, while confidence decides what to show the model and which side of a conflict to prefer.

**Cost.** Two concepts to learn instead of one. The [Confidence guide](https://gabe-santana.github.io/corollary/guides/confidence/) explains the math.

## 7. Formulas run in a restricted evaluator, on floats

**Decision.** Model-written formulas are parsed into an AST and interpreted with only arithmetic and a few functions. There is no `eval`, every number is a float, and every intermediate result must be finite, with a nesting limit.

**Why.** Formulas come from the model, so they are untrusted input. They must never run code, and they must not crash or hang the process (`(((9**64)**64)**64)**64` on Python integers runs for a long time).

**Cost.** No exact big-integer or decimal arithmetic in formulas. Values are compared with a small tolerance.

## 8. No runtime dependencies in the core

**Decision.** `pip install corollary` installs nothing else. Model SDKs are optional extras (`corollary[anthropic]`, `corollary[openai]`), and any function can be a model through `CallableModel`.

**Why.** A small core is easy to audit, embed and keep working across Python versions, and it doesn't take sides between model providers.

**Cost.** Features that would be one dependency away (schema validation, async HTTP) are written by hand or left to adapters.

## 9. Snapshots are plain JSON, rules are referenced by name

**Decision.** `save()` writes a readable JSON document; rules and constraints, being Python callables, are not saved but referenced by name and passed back to `load(rules=...)`.

**Why.** Snapshots stay inspectable, diffable and portable, and loading one never executes code from the file.

**Cost.** Values must be JSON-serializable, and a rule renamed in code no longer matches the beliefs it derived (`load()` warns about missing rules).
