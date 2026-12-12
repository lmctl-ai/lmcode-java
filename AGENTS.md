# AGENTS.md

lmcode-java is the Java 21 SDK and host runtime for lmcode bytecode (DSLB v6): loader, verifier, VM and typed host registry, usable on a JVM or as a GraalVM native executable. Maven project (`pom.xml`), sources in `src/`.

## Relationships

```repo-map
repo: lmctl-ai/lmcode-java
depends_on: lmctl-ai/lmcode, lmctl-ai/lmcode-cpp
# 10 dependents declare depends_on themselves (not listed)
```

## Start here

- Read [durable-memory/index.md](durable-memory/index.md) first; it is the durable project memory (purpose, decisions, build/test, gotchas, status).
- Then read [README.md](README.md) for the usage overview and the entry points named there.

## Build and test

- `mvn -q test` runs the Java tests; `./test.sh` runs the full lmscript-driven gate (Tests are driven by lmscript: `./test.sh` runs `test.lms` through the compiler named by `LMSCRIPT_BIN` (default `lmscript` on PATH; install with `npm install -g @lmctl-ai/lmctl` or point at a mono-main build when the pins require it).)
- Native builds use GraalVM `native-image` (see durable-memory build/test and CI chapters).

## Rules for agents

- Pinned and vendored content (`*.lock` files, `std/`, `sample-suite/`, `vendor/`, conformance vectors) is canonical elsewhere. Do not hand-edit it; update it through the repo's sync scripts and check the lock afterwards.
- The bytecode format is DSLB v6 only; older versions are refused on purpose.
- Do not edit CI workflows (`.github/workflows/`) as a side effect of other work. Releases and macOS builds run only on manual workflow_dispatch from main; never dispatch one without being asked.
- Never commit secrets, tokens or transcripts. Keep durable-memory Markdown only, one h1 per file, no emoji.
- Keep changes small and update the matching durable-memory chapter when behavior or status changes.
