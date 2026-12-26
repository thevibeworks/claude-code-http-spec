# claude-code-http-spec

> A version-tracked record of the HTTP API surface that the published
> `@anthropic-ai/claude-code` release talks to.

[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![version](https://img.shields.io/badge/documented-v2.1.337-success)](extractions/v2.1.337/SUMMARY.md)
[![deps](https://img.shields.io/badge/deps-strings%20%2B%20rg%20%2B%20python3-blue)](scripts/)

This repo documents which API paths, beta flags, headers, OAuth scopes, and
model identifiers a given Claude Code release references, by reading the
**stable string literals** that ship inside the public npm package. It is
release documentation and compatibility tracking: every fact traces back to a
literal in a specific published version, and the extraction is deterministic
and re-runnable.

It does not call any Anthropic endpoint, and it stores no binaries or
credentials. The output is plain text you can diff across versions.

## Currently Documented

**v2.1.337** — see [extractions/v2.1.337/SUMMARY.md](extractions/v2.1.337/SUMMARY.md)
and [COMPARE.txt](extractions/v2.1.337/COMPARE.txt).
162 API path literals and 64 beta-flag pattern matches. Since v2.1.325, the
previous extraction, 13 paths were added and 4 removed, and 7 beta flags were
added and 1 removed. This is the raw automated extraction: its SUMMARY notes
are still `TODO(review)`. The counts were checked against the series (102
paths at v2.1.263, rising each release since); the individual entries have
not been reviewed by hand.

**Releases after v2.1.337 are not documented yet.** From v2.1.339 the binary
stores its strings without the quote delimiters the extractor reads, so it
finds almost nothing (2 of 153 paths at v2.1.353). Gate (g) now refuses an
extraction like that instead of publishing it. Tracked in
[#27](https://github.com/thevibeworks/claude-code-http-spec/issues/27).

The curated layer (`calls/*.txt`, `specs/*.http`, the gateway protocol doc) is
at **v2.1.234**: 101 API path literals, 53 beta flags, and **242 call-site
routes** with method, beta flag, auth mode and timeout. `scripts/validate-spec.sh`
reports 0 undocumented and 0 phantom endpoints for both specs against that
release. See [extractions/v2.1.234/SUMMARY.md](extractions/v2.1.234/SUMMARY.md).

The binary also embeds a complete, verbatim self-hosted gateway protocol
specification (`CLAUDE_CODE_USE_GATEWAY`) — not inferred, the literal Markdown
doc the CLI ships internally. It grew from 9,598 bytes in v2.1.197 to 13,246 in
v2.1.234, adding the rate-limit / overage 429 header contract, TLS leaf
certificate pinning, client guarantees, and a section on proxying to Bedrock,
Vertex and Foundry. Recovered whole to
[extractions/v2.1.234/GATEWAY-PROTOCOL.md](extractions/v2.1.234/GATEWAY-PROTOCOL.md),
with a runnable request set at
[specs/claude-code-gateway.http](specs/claude-code-gateway.http).

### Correction: methods and headers ARE recoverable from the binary

Since v2.1.117 the release ships as a Bun-compiled binary rather than a
readable `cli.js`, and this README used to say:

> Header sets, request bodies, timeouts and retry behaviour are **not**
> recoverable from a binary.

That was wrong. The binary embeds the whole minified JavaScript bundle as
printable text. It reads as one enormous line, so `rg -A/-B` context returns
nothing useful and it looks unrecoverable — but cut a fixed *byte* window and
the call site is right there:

```js
fs.get("/v1/ultrareview/quota", {auth: "teleport-org", timeout: 3000})
```

The curated layer now reads methods, header sets, auth modes, timeouts and beta
flags from v2.1.234 itself rather than carrying them forward from v2.1.76. `scripts/extract-routes.py` does it mechanically for every call site;
`scripts/extract-calls.py` cuts the window when you want to read a body by
hand. The same method works retroactively on older binaries. It has not been run
on releases after v2.1.234.

**Auth modes.** The most useful thing this recovered: axios call sites name
their auth mode, and the mode decides the entire header set.

| `auth:` | Headers |
|---------|---------|
| `teleport-org` | `Authorization`, `Content-Type`, `anthropic-version`, `anthropic-client-platform`, `x-organization-uuid` — and substitutes the literal `:orgUUID` in the path |
| `session-jwt` | `Authorization: Bearer <session access token>` only |
| `claude-ai-oauth` | `Authorization`, `anthropic-beta: oauth-2025-04-20` |
| `none` | no auth headers |
| `async` / unset | resolved OAuth headers, or `x-api-key` under API-key auth |

That also explains why paths in the constant pool contain `:orgUUID` verbatim —
the auth layer substitutes it, not the call site.

The OAuth surface is documented to full depth in
[specs/claude-oauth-api.http](specs/claude-oauth-api.http): per-call header
builders, timeouts, status handling, scope gating, the refresh-lock protocol,
and recorded negatives (there is no revocation endpoint).
`specs/claude-code-api-complete.http` is the breadth index.

## What It Extracts

| Output | File | How |
|--------|------|-----|
| API paths | `extractions/v<ver>/raw/paths.txt` | quoted `"/api/..."` / `"/v1/..."` literals |
| Routes (method + auth) | `extractions/v<ver>/raw/routes.tsv` | `_client.<method>(...)` and axios call sites |
| Generated spec section | `specs/claude-code-api-complete.http` | `scripts/gen-spec-section.py`, idempotent, from `routes.tsv` |
| Beta flags | `extractions/v<ver>/raw/beta_flags.txt` | tokens ending in a dated `YYYY-MM-DD` suffix |
| Call contexts | `extractions/v<ver>/calls/*.txt` | bounded windows around each endpoint literal |
| Headers / scopes / URLs | `extractions/v<ver>/raw/*.txt` | literal header names, `user:`/`org:` scopes, hardcoded URLs |
| Finalized reference | `specs/*.http` | curated, runnable HTTP-client requests built from the above |

## Confidence Model

What a literal can and cannot prove:

- **High confidence (literal present).** The string exists in this exact
  published version. A documented path/flag/scope is backed by a verifiable
  `rg` pattern against the release. This is the bar for everything in
  `raw/` and `specs/`.
- **High confidence (call site read).** Method, auth mode, timeout and beta
  flag come from the call site itself, in the release being documented
  (`raw/routes.tsv`). Minifier variable names in those windows are noise, not
  facts — they change every build and are never treated as documentation, which
  is why the extractors detect identifiers rather than hardcoding them.
- **Declared unknown.** Where a path literal exists but its call site builds
  the path through a helper the extractor does not follow, the spec carries a
  `# PATH-ONLY` line: the path is verified, the method is not, and the spec
  says so rather than guessing. 47 such paths in v2.1.234.
- **Not claimed.** Anything seen only at runtime, anything inferred from logs,
  and anything that cannot be reproduced with a literal pattern. If it is not
  in a release string, it is not documented.

Held back on purpose: model codenames that are not yet released are **not**
published. The validator flags them and they are recorded in
[FLAGGED.md](FLAGGED.md).

## Usage

```bash
# 1. Record a release manifest (name/version/sha512/file-list/binary-size).
#    Downloads the tarballs, hashes them, then discards them. No binary kept.
scripts/fetch-release.sh latest

# 2. Extract paths + beta flags from the release binary (LC_ALL=C sort -u).
scripts/extract-binary.sh 2.1.170            # auto-finds ../claude-code-reverse/binary_2.1.170/claude
scripts/extract-binary.sh -b /path/to/claude 2.1.170

# 3. Compare against the previous documented version.
scripts/compare-release.sh 2.1.139 2.1.170

# 4. Validate the gates. Must exit 0 before publishing.
scripts/validate-extraction.sh 2.1.170
```

Verify any single documented literal directly against a release:

```bash
strings binary_2.1.170/claude | rg '/api/oauth/profile'
```

For older wrapper packages that still shipped a readable `cli.js`, the same
patterns apply to that file (`rg '/api/oauth/profile' package/cli.js`).

## Validation Gates

`scripts/validate-extraction.sh` is the publish gate. It enforces:

| Gate | Check |
|------|-------|
| a | `LC_ALL=C` pinned for `sort` **and** `comm`; raw lists verified C-ordered. An ambient UTF-8 locale makes `comm` fabricate phantom diffs — this is the top footgun. |
| b | No secrets or home paths: API keys, bearer tokens, refresh tokens, `/Users/`, `/home/`, private-key headers. |
| c | Unreleased-codename gate: any model codename not on the public allowlist (`opus`, `sonnet`, `haiku`, `fable`) is flagged loudly and fails the run. |
| d | `SUMMARY.md` counts match the raw file line counts. |
| e | All raw lists are byte-sorted-unique. |
| f | File-size / line-length cap (rejects multi-MB bundled lines). |
| g | No collapse: a raw list may not lose more than 33% of the previous release's entries. Real releases have never lost more than 16%. A bigger loss means the extractor stopped reading the binary, even when (a)-(f) pass. |

## Layout

```text
extractions/v<ver>/
  MANIFEST.txt        Release metadata + hashes (no binary)
  SUMMARY.md          Human-readable delta vs previous version
  raw/                Sorted-unique literal lists (paths, beta flags, ...)
  calls/              Bounded context windows around each endpoint
specs/
  claude-code-api-complete.http   Curated, runnable API reference
  claude-oauth-api.http           OAuth flow reference
scripts/
  fetch-release.sh        Pack + hash a release into a manifest
  extract-binary.sh       Paths + beta flags via strings/rg
  compare-release.sh      comm-based added/removed deltas
  validate-extraction.sh  The publish gate (see above)
.github/workflows/
  deterministic-extract.yml   Scheduled + manual: fetch->extract->compare->validate->PR
WORKFLOW.md           Step-by-step extraction runbook
FLAGGED.md            Held unreleased model codenames + policy
archive/              Deprecated docs (not maintained)
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: literals only, pin
`LC_ALL=C`, never commit the binary, hold unreleased codenames, and make
`scripts/validate-extraction.sh` pass before publishing.

## License

[MIT](LICENSE)
