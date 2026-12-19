# smart-url-pinger

> Lightweight Python CLI utility (b61263) for url pinger with clean stdout formatting.

## Installation

```bash
git clone https://github.com/fjord-craft/smart-url-pinger.git
cd smart-url-pinger
pip install .
```

## Usage

```bash
url-pinger --input "bravo| cache| charlie"
url-pinger --verbose
```

## Highlights

- Build `0.1.4` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 fjord-craft.
