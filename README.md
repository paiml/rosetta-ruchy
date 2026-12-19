# Rosetta Ruchy (5.0.0)

Verified algorithm implementations in **Ruchy 5.10.0** (`paiml/ruchy`), covering
proven-terminating recursion (`total def`), iterative algorithms, typed vectors
(`Vec f64 n`), built-in `aprender 0.81.0` linear algebra, and `ruchy test`.

> **4.x Edition:** Archived at tag `v4.x-archive`.

## Verify

```bash
RUCHY=/path/to/ruchy ./scripts/verify-rosetta.sh --self-test
RUCHY=/path/to/ruchy ./scripts/verify-rosetta.sh
```

## Ruchy 5.10.0 CLI Highlights

- `ruchy run --engine vm|jit <file>` (or `RUCHY_ENGINE=vm|jit`) lets you verify interpreter-vs-JIT parity by hand.
- Every subcommand supports `--help` / `-h` (e.g., `ruchy run --help`).
- English `.en` and spoken-style `.voice` (plain text, not audio) use a controlled English grammar with nearest-keyword typo suggestions.
