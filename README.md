# ModelLens Quality Lab

**Reproducible, offline evaluation and paired regression analysis for language-model responses.**

[![Quality gates](https://github.com/samertall/modellens-quality-lab/actions/workflows/quality.yml/badge.svg)](https://github.com/samertall/modellens-quality-lab/actions/workflows/quality.yml)

ModelLens measures recorded responses without loading model weights, transmitting data, or modifying model behavior. It provides deterministic JSON reports, aligned baseline/candidate comparisons, and low-memory aggregation with no runtime dependencies.

## Quick start

Python 3.10 or later:

```sh
python -m pip install -e .
modellens examples/quality-sample.jsonl --aggregate-only
modellens examples/baseline.jsonl --candidate examples/candidate.jsonl --output comparison.json
python -m unittest discover -s tests -v
```

The paired example contains two synthetic cases: one exact-match improvement and one unchanged correct answer. Expected baseline exact match is 0.5; expected candidate exact match is 1.0. These are example outcomes, not measured model benchmark scores.

## Features

- Validated JSONL input and line-specific errors.
- Typed response metrics and deterministic, schema-versioned reports.
- Case-aligned experiment comparison with exact-match outcome counts.
- Streaming aggregate processing and atomic output replacement.
- Cross-platform Python CLI and automated test/coverage gates.

See [evaluation guide](docs/modellens-evaluation.md), [contributing](CONTRIBUTING.md), [security](SECURITY.md), [changelog](CHANGELOG.md) and [provenance](NOTICE.md).

## Scope and license

Maintained by [Samer Tallauze](https://samertall.com). This standalone repository extracts the independently added ModelLens evaluator from the earlier Heretic derivative; it does not ship the upstream model modification engine. The AGPL-3.0-or-later license and attribution are retained. Exact match and repetition metrics are limited proxies, not measures of overall factuality, helpfulness or safety. No commercial relicensing rights or external quality score are claimed.
