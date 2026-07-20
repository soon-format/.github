<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/soon-format/soon/main/assets/brand/social/readme-banner-dark.png">
    <img alt="SOON — Shape-Oriented Object Notation" src="https://raw.githubusercontent.com/soon-format/soon/main/assets/brand/social/readme-banner-light.png" width="720">
  </picture>
</p>

<p align="center">
  <strong>The token-efficient replacement for JSON in LLM prompts.</strong><br>
  Cut ~60% of the characters you spend on nested JSON payloads. Lossless. Human-readable. Zero dependencies.
</p>

<p align="center">
  <a href="https://pypi.org/project/soon-format/"><img alt="PyPI" src="https://img.shields.io/pypi/v/soon-format?label=PyPI&color=3775A9"></a>
  <a href="https://www.npmjs.com/package/@soon-format/soon"><img alt="npm" src="https://img.shields.io/npm/v/@soon-format/soon?label=npm&color=CB3837"></a>
  <a href="https://github.com/soon-format/soon/actions/workflows/cross-language.yml"><img alt="CI" src="https://github.com/soon-format/soon/actions/workflows/cross-language.yml/badge.svg"></a>
  <a href="https://github.com/soon-format/soon/blob/main/LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

---

### The Problem

Every key in a JSON array is billed on every row. 100 objects with 4 keys = 400 duplicate key strings eating your context window and your budget.

### The Fix

**SOON declares the shape once, then streams positional values:**

```
SHAPE customers = {id,customer:{name,city}}
customers[3]<customers>:
(1,(Ada,Boulder))
(2,(Linus,Helsinki))
(3,(Grace,Baltimore))
```

Same data, same fidelity, ~60% fewer tokens. `auto` mode guarantees SOON output is **never larger** than JSON.

---

### Repositories

| | Repository | Package |
|---|---|---|
| **Spec** | [`soon-format/soon`](https://github.com/soon-format/soon) | Specification, conformance suite & benchmarks |
| **Python** | [`soon-format/soon-python`](https://github.com/soon-format/soon-python) | [`soon-format`](https://pypi.org/project/soon-format/) on PyPI |
| **TypeScript** | [`soon-format/soon-typescript`](https://github.com/soon-format/soon-typescript) | [`@soon-format/soon`](https://www.npmjs.com/package/@soon-format/soon) on npm |

### Quick Start

```bash
# Python
pip install soon-format

# TypeScript / JavaScript
npm install @soon-format/soon
```

```python
from soon_format import encode, decode

doc = encode(data)       # auto mode — never worse than JSON
assert data == decode(doc)
```

```ts
import { encode, decode } from "@soon-format/soon";

const doc = encode(data);
const original = decode(doc);
```

---

<p align="center">
  <a href="https://github.com/soon-format/soon/blob/main/SPEC.md">Read the Spec</a> &middot;
  <a href="https://github.com/soon-format/soon/blob/main/playground/">Try the Playground</a> &middot;
  <a href="https://github.com/soon-format/soon/blob/main/LICENSE">MIT Licensed</a>
</p>
