Where Corollary is going. Nothing here is a promise or a date. It is the current thinking, and it changes with what people building real agents need. If something matters to you, say so on the matching issue, or open one.

## Now: alpha (0.1.0aN)

The goal of the alpha is to find out whether the model holds up on real agents, and to fix what doesn't before the API settles.

- Run Corollary against real models and real tasks, and report where the contract or the repairs break down.
- Keep the kernel's guarantees intact (see [Architecture and guarantees](https://gabe-santana.github.io/corollary/architecture/)): every change ships with tests, and the test suite runs on Python 3.10 to 3.14, Linux, Windows and macOS.

## Open issues you can pick up

| Issue | Kind |
|---|---|
| [#13](https://github.com/gabe-santana/corollary/issues/13) Recognize Portuguese and Spanish scale words in citations | good first issue |
| [#14](https://github.com/gabe-santana/corollary/issues/14) Add an example that runs the agent on a local model with Ollama | good first issue |
| [#15](https://github.com/gabe-santana/corollary/issues/15) Define `__all__` in the public submodules | good first issue |
| [#17](https://github.com/gabe-santana/corollary/issues/17) Record token usage and latency for each agent step | help wanted |

Done: [#16](https://github.com/gabe-santana/corollary/issues/16), lossless `Proof.to_json()`, released in 0.1.0a4.

## Next: making real agents comfortable

These are known gaps, roughly in the order they would help most:

- **Usage and cost.** Tokens and latency per step and per run ([#17](https://github.com/gabe-santana/corollary/issues/17)).
- **Async.** `Agent.arun()` and async models, so an agent can live inside a web server without a thread per run. Async *tools* already work.
- **Prompt caching.** Render the stable parts of the context (documents, tools) before the parts that change every step (beliefs, feedback), so providers can cache the prefix.
- **Documents as dependencies.** Today a claim depends on a document only through a `cite`. Replacing a document's text should invalidate what was read from it. See the note in [Dependency policies](https://gabe-santana.github.io/corollary/guides/agents/#dependency-policies).
- **Decimal commas.** Read "4,3 bilhões" as 4.3 billion, which collides with the comma as a thousands separator and needs a locale setting.
- **Streaming in the Claude adapter**, so a large `max_tokens` doesn't hit the SDK's limit for non-streaming requests.

## Later: research problems

These are the hard parts, also listed in the README. Each one is a research contribution waiting to happen.

- **Confabulated dependencies.** How cheaply can we detect a declared dependency the model didn't actually use?
- **Granularity.** Too fine and the graph explodes; too coarse and cascades become blunt. What is the right atomic claim?
- **Equivalence.** When are two differently worded claims the same belief?
- **Developer experience.** It has to feel as simple as appending to a message list, or nobody will switch.
- **Benchmarks.** There is no standard evaluation of how well an agent recovers from a corrected input. We want to build one.

## Toward 1.0

1.0 means the API is stable: no breaking changes without a major version. Before that, Corollary needs real use on real agents, the gaps above closed or decided against, and a benchmark that shows the repairs work.
