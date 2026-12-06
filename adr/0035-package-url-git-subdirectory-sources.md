# ADR-0035: Package URL Sources for Git Repository Subdirectories

**Status:** Proposed

**Date:** 2026-12-06

**Related:** [ADR-0005](0005-add-data-member.md),
[ADR-0006](0006-single-url-per-entry.md),
[ADR-0032](0032-allow-url-binding-as-an-alternative-to-artifact-digests.md)

## Context

A Catalog Entry provides its artifact through exactly one of `url` or
`data`. A `url` retrieves one artifact document, and `entry.digest` hashes
the exact retrieved bytes. Since the Agent Plugin types became bundle
types (`application/agent-plugins+zip` and `+gzip`), a plugin entry must
point at a retrievable archive, because a manifest alone gave consumers no
way to acquire the plugin's files.

Many artifacts are published as one directory per artifact in a shared Git
repository:

1. **Plugin monorepos.** Claude Code marketplaces commonly list plugins
   with a `git-subdir` source (`url`, `path`, `ref`, `sha`). Projecting
   such a marketplace into an AI Catalog today requires the operator to
   build, host, and keep an archive per plugin version.
2. **Skill repositories.** Many Agent Skills are published as one
   directory per skill in a shared repository.
3. **Reviewed-commit pinning.** Organizations that review a commit before
   allowing it want the catalog to point at that exact commit, not at a
   moving branch or a rebuilt archive.
4. **Supply-chain tooling.** Software bills of materials (CycloneDX,
   SPDX), vulnerability databases (OSV), and dependency tools already name
   source repositories with Package URLs. Catalog operators and security
   teams want to join catalog entries with that data without a translation
   table.

A Git subdirectory fits neither content member:

- It is not one document at an HTTPS URL. A repository or directory URL is
  not itself an artifact document, as the
  [Claude Code plugin mapping](../docs/mappings/claude-code-plugins.md)
  notes.
- "Hash the exact retrieved bytes" has no defined input for a set of files
  fetched from Git.
- A signed `subject.url` must be an absolute HTTPS URL equal to
  `entry.url`, and Safe Fetching restricts fetches to `https`.

The workaround is to publish an archive at an HTTPS `url` and keep the Git
coordinates in a namespaced entry extension, as Catalog Projection allows
for source-system coordinates. That works, but consumers may not use an
extension to locate the artifact, so every operator must run a
build-and-host pipeline and no client can fetch from the repository
directly.

The Package URL (purl) is standardized as
[ECMA-427](https://ecma-tc54.github.io/ECMA-427/), and its `pkg` URI
scheme is provisionally registered with IANA. Its registered `github` and
`bitbucket` types name a repository, a version that is a commit or tag,
and a subpath relative to the repository root. For any other host, the
`generic` type carries the repository in its `vcs_url` qualifier.

## Decision

Add `purl` as a third way to provide artifact content. A Catalog Entry
contains exactly one of `url`, `data`, or `purl`. The value of `purl` is a
string containing a Package URL that conforms to the **Git Source purl
profile** defined here. The purl names a directory in a Git repository at
a pinned commit; that directory is the unpacked artifact.

### Git Source purl profile

A conforming purl has one of these forms (shown before percent-encoding):

| Form | Repository it names |
|:---|:---|
| `pkg:github/{owner}/{repo}@{commit}#{subpath}` | `https://github.com/{owner}/{repo}.git` |
| `pkg:bitbucket/{owner}/{repo}@{commit}#{subpath}` | `https://bitbucket.org/{owner}/{repo}.git` |
| `pkg:generic/{name}@{commit}?vcs_url=git+https://{host}/{path}@{commit}#{subpath}` | `https://{host}/{path}` |

In every form:

- The purl MUST be valid under ECMA-427, including its percent-encoding
  and its subpath rules: segments are separated by `/`, and no segment is
  empty, `.`, or `..`.
- The version MUST be the full lowercase hexadecimal commit object name
  (40 characters for SHA-1 repositories, 64 for SHA-256 repositories).
  Tags, branch names, and abbreviated names are not allowed, even though
  the purl types themselves allow a tag, so every purl source is pinned.
- The subpath is OPTIONAL and names a directory relative to the repository
  root. When absent, the artifact is the repository root.
- For `generic`, the `vcs_url` qualifier is REQUIRED. Its scheme MUST be
  `git+https`, its revision after `@` MUST equal the purl version, and it
  MUST NOT contain user information or its own `#` subpath. The purl
  `name` is informational; it SHOULD be the repository's last path
  segment.
- No other qualifiers are allowed. A consumer MUST fail retrieval when it
  sees one, so that no qualifier (for example `repository_url` or
  `download_url`) can redirect a fetch.

`github` and `bitbucket` lowercase the owner and repository, as their type
definitions require. Both hosts treat those names case-insensitively, so
the lowercased repository URL resolves to the same repository.

```json
{
  "identifier": "urn:air:plugins.example:claude-code/review-tools",
  "type": "application/agent-plugins+zip",
  "purl": "pkg:github/example/claude-plugins@a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0#plugins/review-tools",
  "version": "1.2.0",
  "digest": "sha256:..."
}
```

A repository on another host uses `generic`:

```json
{
  "identifier": "urn:air:plugins.example:claude-code/review-tools",
  "type": "application/agent-plugins+zip",
  "purl": "pkg:generic/claude-plugins@a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0?vcs_url=git%2Bhttps:%2F%2Fgit.example%2Fexample%2Fclaude-plugins.git%40a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0#plugins/review-tools",
  "version": "1.2.0",
  "digest": "sha256:..."
}
```

The entry identifier is unaffected: it stays stable when the commit,
repository, or subpath changes. The purl is a locator for this release,
not the artifact's identity.

### Retrieval

A consumer retrieves a purl source as follows:

1. Parse the purl with an ECMA-427 parser and check it against the
   profile. A purl of any other type, an unpinned version, or an extra
   qualifier fails retrieval.
2. Derive the HTTPS repository URL from the table above and check it
   under Safe Fetching. Only Git's HTTPS transport is allowed, and the
   resolved address is checked before and after redirects.
3. Fetch the commit directly, for example with
   `git fetch --depth 1 --filter=blob:none origin {commit}`. If the server
   refuses to fetch by commit, fail; a purl carries no branch or tag to
   fall back on.
4. Resolve the subpath in that commit. It MUST name a directory (a Git
   tree); a missing path, a file, or a submodule fails retrieval. A sparse
   checkout of the subpath is sufficient.
5. Take the directory's contents as stored in Git. Consumers MUST NOT
   apply checkout filters (LFS smudge, end-of-line conversion,
   `export-ignore`), MUST NOT fetch submodules, and MUST fail on a
   submodule entry or a symbolic link whose target leaves the directory.
6. Apply a size and entry-count limit, and never run anything from the
   repository, including hooks.
7. When `digest` is present, verify it as described under Integrity.

The result is a directory that the consumer treats as the unpacked content
of the bundle format named by `type`. For `application/agent-plugins+zip`,
the directory is the plugin root.

Consumers that do not support purl sources MUST skip entries that contain
`purl` rather than reject the catalog.

### Integrity

The commit pins the content, but it is not a `digest`. Most repositories
use SHA-1 object names, and the specification requires consumers to reject
digests weaker than SHA-256. So the purl stays a locator and `digest`
carries integrity, defined over a **tree manifest** of the retrieved
directory:

1. List every regular file and symbolic link under the directory,
   recursively, as Git stores it.
2. Write one line per item: a kind (`f` for a regular file, `x` for an
   executable file, `l` for a symbolic link), a space, the lowercase
   hexadecimal SHA-256 of its content (a link's content is its target), a
   space, its path relative to the directory using `/` separators, and a
   line feed.
3. Sort the lines by path, comparing the UTF-8 bytes. Reject paths that
   contain a line feed or are not valid UTF-8.
4. `digest` is the SHA-256 of the concatenated lines, written
   `sha256:{hex}`.

For example, a directory containing an executable `scripts/hello.sh`
(`#!/bin/sh\necho hello\n`) and a `SKILL.md`
(`---\nname: hello\ndescription: Says hello.\n---\n\nRun scripts/hello.sh.\n`)
has this tree manifest:

```
f 610dd8406c224023ed7e04133df7fa7fec72787e6e8da9a84a2caab07ef68e4d SKILL.md
x bfdeaeb08cffb6a36438bcd12dda25417e3cdd36f1e7e482a2849d539225288b scripts/hello.sh
```

and the digest
`sha256:ac4e70c949e1c1678c96b2498ba91b2f861acded6e266f820ec79691155421c3`.

This follows Go's module directory hash, a hash over a sorted list of file
hashes and names. It can be computed from Git objects or from a checkout,
and does not depend on any archive tool or on the purl form used.

### Signing

A purl entry has no `url`, so, like an inline `data` entry, it requires a
digest binding to carry a signed Trust Manifest. `subject.digest` is the
tree-manifest digest. No change to the Subject object is made.

## Rationale

- It reuses a published standard with a URI scheme and parsers in most
  languages, instead of a new object or an unregistered URL convention.
  The specification only adds a profile: which types, a pinned version,
  and no extra qualifiers.
- ECMA-427 already defines subpath encoding and forbids empty, `.`, and
  `..` segments, so path safety comes from the standard.
- It keeps one string per entry, in the spirit of ADR-0006.
- The same string can appear in SBOMs, vulnerability records, and
  provenance, so a catalog entry joins supply-chain data directly.
- Keeping `purl` out of `url` means no consumer passes it to an HTTP
  client by mistake, and `url` keeps its meaning of "retrieve this
  document".
- The decision is cheapest before v1.0. After v1.0, adding a third content
  member breaks consumers that enforce the current choice, so it would
  wait for v2.0.

## Alternatives Considered

### A structured `git` source object

Add `git` as the third content member, with `url`, `commit`, and
OPTIONAL `path` and `ref` members. This maps field-for-field from Claude
Code's `git-subdir` source, keeps the human-readable `ref` as a fetch
fallback, and needs no URL grammar at all. It was not chosen here because
it is a new shape that only this specification defines, while purl is
already the identifier supply-chain tools exchange. Retrieval and
integrity would be identical.

### A pinned `git+https` URL in `url`

Keep the entry shape and allow `url` to carry a pinned Git locator,
borrowing pip's direct-reference syntax:

```
git+https://{host}/{repo}@{commit}#subdirectory={path}
```

This needs no CDDL change and keeps `url` a single string. It was not
chosen because the grammar is a convention, not a registered URI scheme,
so the specification would have to define its parsing; a `git+https` URL
fails the `subject.url` HTTPS rule; and a consumer that passes `url`
straight to an HTTP client gets an error. purl's `generic` form embeds
the same pip-style string in `vcs_url`, but inside a standard with its own
encoding rules.

### A purl in `url`

The `pkg` scheme is a URI, so a purl could be allowed in `url`. It was
rejected for the same reasons as the `git+https` URL: `url` means a
document an HTTPS client can retrieve, and signing by `subject.url`
would not apply.

### A digest over a generated archive

Defining `digest` over a tarball or zip of the directory was rejected,
because archive bytes change with tool versions and compression settings.

### Keep Git coordinates in an extension

The current workaround needs no specification change, but consumers cannot
use an extension to locate the artifact, so every operator must rehost each
artifact as an archive. A purl in an extension would stay informational
for the same reason.

## Consequences

- A Catalog Entry contains exactly one of `url`, `data`, or `purl`. The
  CDDL, Level 1 conformance, Verifying Artifact Integrity, Safe Fetching,
  and the Subject and Entry Release Coverage text are updated accordingly.
- A consumer built against v0.9 that enforces "exactly one of `url` or
  `data`" rejects a purl entry; a strict validator may reject the whole
  document. Consumers that implement this decision skip purl entries they
  cannot retrieve.
- A publisher that must serve older consumers can keep publishing an HTTPS
  archive with its usual byte digest and record the purl in a namespaced
  extension.
- The branch or tag a commit came from is not carried. A server that
  refuses fetch-by-commit cannot serve a purl source. Operators who want
  the tag visible can repeat it in `version` or in an extension.
- Hosts other than GitHub and Bitbucket, including GitLab and GitHub
  Enterprise, need the `generic` form, which is longer and percent-encodes
  the repository URL. If purl registers more Git-host types, the profile
  can add them without a breaking change.
- `ssh`, `git://`, `file://`, and plain `http` repositories are not
  representable. A marketplace source without a pinned commit is pinned by
  the catalog operator, who resolves its ref to a commit at projection
  time.
- Signed purl entries are bound by digest only.

## Open Questions

- Should the profile accept `pkg:gitlab` once purl registers that type, or
  should it list only types registered at the time of v1.0?
- Should a Git-sourced bundle keep the `+zip` or `+gzip` type, or should
  directory forms get their own type names (for example
  `application/agent-plugins` without a suffix)?
- Should Git LFS content be supported by hashing the resolved objects, or
  stay out of scope?
- Is an OPTIONAL `subject.purl`, which MUST equal `entry.purl` and counts
  as an artifact binding, worth adding, or is digest-only signing enough
  for v1.0?
