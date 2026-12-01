# Dockerfile compatibility

The upstream corpus is a checked-in collection of Dockerfile instruction
examples from BuildKit, Docker's build engine. Tests run each example through
this library's C# parser and a separate Lean reference parser. They check
whether each parser accepts or rejects the input as BuildKit did when the
example was imported. When both accept, the tests also compare their token
representations, including text and whitespace.

These upstream examples complement the repository's random-input tests.
Neither local parser is assumed correct when they disagree.

## The compatibility target

[`upstream-compatibility.json`](../upstream-compatibility.json) records the
official **stable Dockerfile frontend** version targeted by this repository and
its exact source commit in `moby/buildkit`. It does not track the BuildKit
backend release, a moving image tag such as `docker/dockerfile:1`, or the labs
channel.

Maintainers own the compatibility commitment. Updating this file proposes a
new target; passing tests alone does not establish compatibility. The maintainer
reviews upstream changes, updates the parser and tests where necessary, and
approves the new target before merging. See the
[upgrade procedure](../MAINTAINERS.md#upgrade-dockerfile-compatibility).

The current corpus is a conformance baseline, not a claim of complete support
for every feature of the named frontend. Its
[known deviations](../src/Valleysoft.DockerfileModel.DiffTest/UpstreamCorpus/known-deviations.json)
are executable, issue-linked differences. An unconditional compatibility claim
requires resolving violations within the promised scope; recording an expected
failure does not make the behavior compatible.

## Scope of the commitment

The library parses, represents, edits, and round-trips Dockerfile text. It does
not execute Docker builds or promise all of BuildKit's platform capabilities,
entitlements, runtime validation, or build semantics. Stable frontend syntax,
typed model support, variable resolution, and preservation of unknown text are
different capabilities: preserving an option does not imply a typed API for it.

Labs features and arbitrary custom frontends are outside the stable-version
commitment. A newer target does not certify every historical frontend version.
Reading `#syntax` metadata does not infer compatibility or select a different
parser at runtime.

### Frontend 1.28.0 review

The 1.27.0-to-1.28.0 source review found no changes in BuildKit's low-level
parser, instruction grammar, stable/labs syntax gates, or imported parser
fixtures. The existing instruction corpus is retained at the new source pin.

BuildKit fixes escaping in quoted variable-expansion patterns and RUN display
names. This library preserves pattern modifiers (`#`, `##`, `%`, `%%`, `/`,
`//`) as text during variable resolution; it does not implement BuildKit's
pattern matching. RUN display-name expansion is build UI behavior, not
shell-command variable resolution in this library.

BuildKit also rejects named `--chown` values with `--link` during conversion
to build operations, fixes omitted-group ownership handling, and bounds
frontend file reads. This library continues to represent those flags without
filesystem-dependent ownership validation or BuildKit's file-read limits.
Cache cleanup, image-config cache verification, provenance, and frontend
release packaging changes affect build execution rather than Dockerfile
parsing. These distinctions remain compatibility limitations, not newly
implemented behavior.

### Frontend 1.29.0 changes

The upstream low-level parser adds `--unset` handling for ENV and LABEL and
adds a fixture covering that syntax, VOLUME `--unset`, and ONBUILD. BuildKit's
typed `--unset` and FROM `--reset` features are gated to labs builds; they are
not part of the stable frontend compatibility commitment. The importer still
includes the low-level fixture, so parser differences are tracked explicitly.
VOLUME `--unset` is treated as an operand rather than a typed flag; matching
the corpus token representation does not imply support for its labs semantics.

The stable frontend now rejects unknown flags on ARG and STOPSIGNAL in its
typed instruction layer. Its other changes include build-time ONBUILD control,
Git command tracing, secret-name linting, and fixes to COPY ownership and
EXPOSE history. This library does not promise the same typed validation for
unknown STOPSIGNAL flags. Build execution and linting are outside its scope.

## What the upstream corpus checks

The Go importer uses the pinned upstream parser to validate its file-based
fixtures and extract original instruction spans. The resulting neutral cases
record source paths, line ranges, input hashes, escape characters, and upstream
accept/reject expectations. Original source bytes, upstream goldens, coverage
decisions, attribution, and applicable license notices remain in the
[generated corpus](../src/Valleysoft.DockerfileModel.DiffTest/UpstreamCorpus/generated).

Both C# and Lean execute the same instruction bytes. Each must agree with
BuildKit's expected acceptance. When both accept, their existing canonical token
JSON must match. Mutual rejection is **not** a pass when BuildKit accepts.
The comparison does not equate either token model with BuildKit's AST.
Token-shape disagreements do not by themselves identify a production parser bug.

The instruction-level adapter does not test whole-file directive placement,
document-wide state, or every inline/generated upstream test. The generated
coverage inventory identifies exclusions rather than counting them as passes.
Low-level BuildKit parsing also accepts some constructs that its typed
instruction or conversion layer rejects; those layers are not interchangeable.

Known deviations match one fixture ID, input hash, and observed outcome
signature. New differences, changed signatures, unexpected passes, stale entries,
and infrastructure errors fail the run. Expected failures are reported separately
from passes. Imported inputs cannot be minimized or promoted as local regressions.

## JSON instruction forms

`RUN`, `CMD`, `ENTRYPOINT`, and `HEALTHCHECK CMD` select exec form only when the
complete argument is a JSON array of strings. Malformed JSON or text after an
array falls back to shell form without losing the original source. Valid arrays
containing non-string elements are rejected.

`ADD`, `COPY`, and `VOLUME` follow the same rule, falling back to their non-JSON
operand syntax. `SHELL` requires a JSON array of strings and has no fallback.
Parsing preserves the original Dockerfile text, including continuations and
comments.

## How updates are discovered

Renovate watches published `dockerfile/X.Y.Z` releases in `moby/buildkit` and
opens non-automerge PRs. Explicit filtering excludes backend releases, labs,
and release candidates. A version-only PR intentionally fails corpus consistency
checks until its source pin and generated metadata are refreshed.

There is **no automated detection of syntax changes**. Upstream features can
appear in instruction parsing, expansion, conversion, inline tests, or channel
gates without changing the imported fixtures. Maintainers review those sources
and add focused tests for changes absent from the corpus.

Normal corpus execution uses checked-in data and built C#/Lean binaries.
It requires neither Go, an upstream checkout, nor network access. Importing and
verifying regeneration are separate maintainer/build tasks that may fetch the
pinned source and restore Go dependencies.
