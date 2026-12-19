# Contribute to RustSQL

RustSQL welcomes bug reports, documentation fixes, SQL compatibility tests, benchmark reproductions, and code contributions.

1. Check [existing issues](https://github.com/MikeYates/RustSQL/issues). For a large change or new SQL feature, open an issue first to agree on scope.
2. Fork the repository, create a branch, and open a pull request with a short explanation of the change and how you checked it.
3. For a SQL behavior change, add a small reproducible test with synthetic data and show the expected PostgreSQL result. If RustSQL intentionally differs, document that difference.
4. For a performance change, include the workload, machine and database settings, raw before/after numbers, and any regressions. Do not compare builds that use different durability guarantees.

Small, focused pull requests are easiest to review. Do not submit credentials, personal data or production dumps. The repository is currently in planning; until the engine exists, benchmark fixtures, reproducibility and design feedback are the best places to start.

By contributing, you agree to provide your contribution under the repository's [Apache License 2.0](LICENSE).
