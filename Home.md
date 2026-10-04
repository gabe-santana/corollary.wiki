**Corollary is an agent runtime where the unit of state is a belief, not a message.**

Every conclusion an agent reaches is stored with the evidence it follows from. When a piece of evidence is corrected, everything that depended on it is retracted and re-derived, and nothing else is touched. Every answer comes with a proof that a deterministic verifier can check.

```bash
pip install --pre corollary
```

## Where to find things

| You want to | Go to |
|---|---|
| Learn how to use it | [Documentation](https://gabe-santana.github.io/corollary/), starting with [Getting started](https://gabe-santana.github.io/corollary/getting-started/) |
| Understand the ideas | [Core concepts](https://gabe-santana.github.io/corollary/concepts/) and [Architecture and guarantees](https://gabe-santana.github.io/corollary/architecture/) |
| Look up a function | [API reference](https://gabe-santana.github.io/corollary/api/) |
| See what changed | [Changelog](https://github.com/gabe-santana/corollary/blob/main/CHANGELOG.md) and [Releases](https://github.com/gabe-santana/corollary/releases) |
| Install it | [PyPI](https://pypi.org/project/corollary/) |
| Contribute | [CONTRIBUTING.md](https://github.com/gabe-santana/corollary/blob/main/CONTRIBUTING.md) and the [good first issues](https://github.com/gabe-santana/corollary/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) |
| Report a bug | [Issues](https://github.com/gabe-santana/corollary/issues/new/choose); security problems go through [SECURITY.md](https://github.com/gabe-santana/corollary/blob/main/SECURITY.md) |

## What is in this wiki

The documentation site is the reference for *using* Corollary. This wiki holds notes about the *project*:

- **[[Roadmap]]**: where the project is going, and what is open.
- **[[Glossary]]**: every term in one place, each linked to where the docs explain it.
- **[[Design Decisions]]**: why Corollary is built the way it is, and what was traded away.
- **[[Release Process]]**: how a version gets from `main` to PyPI.

## Status

Corollary is an **alpha**. The kernel, the agent runtime and the verifier are tested (about 390 tests, 95% branch coverage), but the API can still change between minor versions, and the Claude and OpenAI adapters have seen far less real-world use than the kernel. Feedback from real agents is the most useful contribution right now.
