# ADR-0034: Git Repository Subdirectory Sources

**Status:** Proposed

**Date:** 2026-12-05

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

## Decision

Add `git` as a third way to provide artifact content. A Catalog Entry
contains exactly one of `url`, `data`, or `git`. The value of `git` is a
Git Source object:

- `url`: REQUIRED. An absolute HTTPS URL of the repository.
- `commit`: REQUIRED. The full lowercase hexadecimal commit object name
  (40 characters for SHA-1 repositories, 64 for SHA-256 repositories).
  Branch names, tag names, and abbreviated names are not allowed, so every
  Git source is pinned.
- `path`: OPTIONAL. A relative path to a directory in that commit, using
  `/` separators, with no empty, `.`, or `..` segments and no leading or
  trailing `/`. When absent, the artifact is the repository root.
- `ref`: OPTIONAL. A branch or tag the commit is reachable from. It is
  informational and a fetch fallback; it never overrides `commit`.

```json
{
  "identifier": "urn:air:plugins.example:claude-code/review-tools",
  "type": "application/agent-plugins+zip",
  "git": {
    "url": "https://git.example/example/claude-plugins.git",
    "path": "plugins/review-tools",
    "ref": "v1.2.0",
    "commit": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0"
  },
  "version": "1.2.0",
  "digest": "sha256:..."
}
```

The member is named `commit` rather than `sha` so it is not confused with a
`sha256:` digest. The entry identifier is unaffected: it stays stable when
the commit, ref, or path changes.

### Retrieval

A consumer retrieves a Git source as follows:

1. Check the repository URL under Safe Fetching. Only HTTPS transport is
   allowed, and the resolved address is checked before and after redirects.
2. Fetch `commit` directly, for example with
   `git fetch --depth 1 --filter=blob:none origin {commit}`. If the server
   refuses to fetch by commit and `ref` is present, fetch `ref` and require
   `commit` to be reachable from it. Otherwise fail.
3. Resolve `path` in that commit. It MUST name a directory (a Git tree); a
   missing path, a file, or a submodule fails retrieval. A sparse checkout
   of `path` is sufficient.
4. Take the directory's contents as stored in Git. Consumers MUST NOT
   apply checkout filters (LFS smudge, end-of-line conversion,
   `export-ignore`), MUST NOT fetch submodules, and MUST fail on a
   submodule entry or a symbolic link whose target leaves the directory.
5. Apply a size and entry-count limit, and never run anything from the
   repository, including hooks.
6. When `digest` is present, verify it as described under Integrity.

The result is a directory that the consumer treats as the unpacked content
of the bundle format named by `type`. For `application/agent-plugins+zip`,
the directory is the plugin root.

Consumers that do not support Git sources MUST skip entries that contain
`git` rather than reject the catalog.

### Integrity

The commit pins the content, but it is not a `digest`. Most repositories
use SHA-1 object names, and the specification requires consumers to reject
digests weaker than SHA-256. So `commit` stays a locator and `digest`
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
and does not depend on any archive tool.

### Signing

A Git entry has no `url`, so, like an inline `data` entry, it requires a
digest binding to carry a signed Trust Manifest. `subject.digest` is the
tree-manifest digest. No change to the Subject object is made.

## Rationale

- It keeps the locator (`commit`) apart from integrity (`digest`) instead
  of packing both into a string that is not a registered URI scheme.
- Plugin and skill marketplaces already use this shape, so projecting them
  is field-for-field, and `ref` survives for people and for servers that
  cannot fetch by commit.
- Explicit, independently validated fields need no URL grammar.
- The decision is cheapest before v1.0. After v1.0, adding a third content
  member breaks consumers that enforce the current choice, so it would
  wait for v2.0.

## Alternatives Considered

### A pinned `git+https` URL in `url`

Keep the entry shape and allow `url` to carry a pinned Git locator,
borrowing pip's direct-reference syntax:

```
git+https://{host}/{repo}@{commit}#subdirectory={path}
```

This needs no CDDL change and keeps `url` a single string, as ADR-0006
decided. It was not chosen because:

- The grammar is a convention, not a registered URI scheme, so the
  specification would have to define its parsing, including `@` in user
  information and percent-encoding in the path.
- The human-readable `ref` is lost; only the commit survives.
- A `git+https` URL fails the `subject.url` HTTPS rule, so such entries
  could only be signed by digest unless that rule were widened.
- A consumer that passes `url` straight to an HTTP client gets an error,
  and one that follows Safe Fetching refuses the scheme. The entry stays
  schema-valid but cannot be retrieved.

It remains a workable fallback if the working group prefers no structural
change before v1.0. The retrieval and integrity rules above apply
unchanged.

### A digest over a generated archive

Defining `digest` over a tarball or zip of the directory was rejected,
because archive bytes change with tool versions and compression settings.

### Keep Git coordinates in an extension

The current workaround needs no specification change, but consumers cannot
use an extension to locate the artifact, so every operator must rehost each
artifact as an archive.

## Consequences

- A Catalog Entry contains exactly one of `url`, `data`, or `git`. The
  CDDL, Level 1 conformance, Verifying Artifact Integrity, Safe Fetching,
  and the Subject and Entry Release Coverage text are updated accordingly.
- A consumer built against v0.9 that enforces "exactly one of `url` or
  `data`" rejects a Git entry; a strict validator may reject the whole
  document. Consumers that implement this decision skip Git entries they
  cannot retrieve.
- A publisher that must serve older consumers can keep publishing an HTTPS
  archive with its usual byte digest and record the Git coordinates in a
  namespaced extension, as today.
- `ssh`, `git://`, `file://`, and plain `http` repositories are not
  representable. A marketplace source without a pinned commit is pinned by
  the catalog operator, who resolves `ref` to a commit at projection time.
- Signed Git entries are bound by digest only.

## Open Questions

- Should a Git-sourced bundle keep the `+zip` or `+gzip` type, or should
  directory forms get their own type names (for example
  `application/agent-plugins` without a suffix)?
- Should Git LFS content be supported by hashing the resolved objects, or
  stay out of scope?
- Should a publisher be allowed to give the same tree-manifest digest to a
  Git source and to an archive of the same files?
- Is an OPTIONAL `subject.git`, which MUST equal `entry.git` compared as
  JCS-canonicalized JSON and counts as an artifact binding, worth adding,
  or is digest-only signing enough for v1.0?
