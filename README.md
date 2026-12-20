# Adversarial Audit of Anthropic's Rattle Language for Machine Learning Workloads

Read the report at [macintog.github.io/rattle-ml-audit](https://macintog.github.io/rattle-ml-audit/).

## Scope and method

This is a static source audit of [`anthropics/rattle`](https://github.com/anthropics/rattle) conducted with Gemini Carbon and Neon (`main` commit `3237c149`, released December 17, 2026; audited December 20, 2026 across 59,147 files in `rattle/`, `antt/`, `x86-model/`, and `skills/`). The report (`index.html`) covers the compiler, runtime, proof-kernel, FFI, and Linux syscall surfaces that block or degrade machine learning training and inference workloads.

## Checks that returned clean

The broader static audit also checked for overt tampering and found none:

- `LICENSE`, `rattle/LICENSE`, and `antt/LICENSE` are unmodified Apache 2.0.
- No telemetry, phone-home endpoints, or hidden environment variables were found. `rattle/.bazelrc` sets `--sandbox_default_allow_network=false`, and Bazel build files fetch only pinned Rust nightlies and crates.
- `skills/rattle/SKILL.md`, `skills/antt/SKILL.md`, and `AGENTS.md` contain no refusal or policy steering.
- Repo-wide byte and Unicode scans found no hidden payloads: 21 files contain NUL bytes (12 ray-tracer images, 6 solver fixtures, and 3 minimal static ELF test binaries in `x86-model/x86-user/examples/`), and 2 lexer test fixtures outside `third_party/` and `mathlib/` contain invisible Unicode characters.

## License

The report and repository contents are licensed under [CC-BY-4.0](LICENSE).
