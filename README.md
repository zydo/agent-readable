# agent-readable

[![CI](https://raw.githubusercontent.com/zydo/agent-readable/main/.github/badges/ci.svg)](https://github.com/zydo/agent-readable/actions/workflows/ci.yml) [![PyPI](https://raw.githubusercontent.com/zydo/agent-readable/main/.github/badges/pypi.svg)](https://pypi.org/project/agent-readable/) [![License: MITNC-1.0](https://raw.githubusercontent.com/zydo/agent-readable/main/.github/badges/license.svg)](https://github.com/zydo/agent-readable/blob/main/LICENSE)

Stop coding agents from hallucinating Python APIs. `agent_help(target)` reads the live public API surface from any Python class, module, function, or method and renders compact, agent-oriented Markdown with current signatures and docstring summaries. When a library opts in, it can also return class-level usage rules such as lifecycle order, preconditions, and anti-patterns.

To let your coding agent automatically call `agent_help()` before using an unfamiliar API, install the companion skill:

```bash
npx skills add zydo/skills --skill agent-readable
```

<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong><code>logging.Logger</code> compared with <code>agent_help()</code> and <code>help()</code></strong><br>
  <img src="https://raw.githubusercontent.com/zydo/agent-readable/main/docs/agent_help_vs_help.gif" alt="agent_help vs help">
</p>
<!-- markdownlint-enable MD033 -->

## Quickstart

See [Getting started](docs/getting-started.md) for installation and one-off CLI usage in two parallel series — uv and pip.

```python
from agent_readable import agent_help
import logging

print(agent_help(logging.Logger))
```

`agent_help()` works on plain Python objects with no setup required. It returns a curated public API list from runtime introspection, so agents see what exists in the installed version instead of guessing from stale training data.

Library authors can optionally add usage rules next to the code:

```python
class Sensor:
    """Reads a value from a hardware sensor."""

    def read(self) -> float:
        """Read the current sensor value."""

    @classmethod
    def __agent_notes__(cls) -> str:
        return """
## Do

- Call `calibrate()` once during setup, before `read()`.

## Do not

- Do not call `read()` before calibration on first use.
"""
```

## Docs

- [Getting started](docs/getting-started.md): installation, quickstart, CLI usage, and other language implementations.
- [Why it matters](docs/why.md): the API hallucination problem, token efficiency, and how this compares to other agent-doc patterns.
- [Examples](docs/examples.md): wrapping existing classes, inherited notes, duck typing, plain classes, modules, functions, and methods.
- [Authoring guide](docs/authoring.md): `__agent_help__`, `__agent_notes__`, class docstring hints, freshness guidance, and API reference.
- [FAQ](docs/faq.md): common questions about agent skills, docstrings, `AGENTS.md`, third-party libraries, and constrained decoding.
- [Benchmark](docs/benchmark.md): methodology and harness measuring whether `agent_help()` context reduces hallucinated-API failures.

## Other Languages

- TypeScript: [`agent-readable-ts`](https://github.com/zydo/agent-readable-ts)

## License

[MITNC-1.0](https://github.com/zydo/agent-readable/blob/main/LICENSE) is a source-available license. See Section 2 for the
Anthropic exclusions and redistribution conditions. Earlier releases
distributed under [MIT](https://github.com/zydo/agent-readable/blob/main/history/LICENSE.previous.txt) retain their original terms.

The [crawler policy](https://github.com/zydo/agent-readable/blob/main/robots.txt) opts out of ClaudeBot training collection
and leaves search indexing and user-initiated browsing available.
