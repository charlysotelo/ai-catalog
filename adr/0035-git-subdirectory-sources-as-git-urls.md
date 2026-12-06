# ADR-0035: Git Repository Subdirectory Sources as Git URLs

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

The specification has no way to say "this directory of this repository at
this commit":

- A repository or directory URL is not itself an artifact document, as the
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

The `url` member is already defined as "a URL where the full artifact
document can be retrieved", without restricting its scheme. Package
managers have long located a directory of a repository at a commit with a
single URL string, most widely pip's direct references
(`git+https://host/repo.git@{commit}#subdirectory={path}`).
MCP's [resources specification](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
also lists `git://` among its common URI schemes ("Git version control
integration"), without defining a syntax or how it resolves. This decision
keeps `git+https` instead, because `git://` is Git's unencrypted daemon
transport, which Safe Fetching rules out.

## Decision

Allow an entry's `url` to be a **Git URL**: a pinned locator for a
directory in a Git repository, using the `git+https` scheme. The entry
shape does not change. A Catalog Entry still contains exactly one of `url`
or `data`.

### Syntax

```
git-url    = "git+https://" authority repo-path "@" commit
             [ "#" parameters ]
repo-path  = 1*( "/" segment )
commit     = 40lower-hex / 64lower-hex
lower-hex  = DIGIT / %x61-66
parameters = parameter *( "&" parameter )
parameter  = ( "subdirectory" / "ref" ) "=" value
value      = *( unreserved / pct-encoded / sub-delims-no-amp
                / ":" / "@" / "/" / "?" )
sub-delims-no-amp = "!" / "$" / "'" / "(" / ")" / "*" / "+" / ","
                  / ";"
```

- `authority`, `segment`, `unreserved`, and `pct-encoded` are as in RFC
  3986. The repository path is never empty. The authority MUST
  NOT contain user information, so the URL never carries credentials and
  every `@` is unambiguous. The URL MUST NOT contain a query.
- `commit` is the text after the **last** `@` in the path. It is the full
  lowercase hexadecimal commit object name: 40 characters for a SHA-1
  repository, 64 for a SHA-256 repository. Branch names, tag names, and
  abbreviated names are not allowed, so every Git URL is pinned.
- The **repository URL** is `https://` followed by the authority and the
  path before that `@`. It is what the consumer passes to Git.
- `subdirectory` (OPTIONAL) is the path of a directory relative to the
  repository root, using `/` separators, with no empty, `.`, or `..`
  segments and no leading or trailing `/`. When absent, the artifact is
  the repository root.
- `ref` (OPTIONAL) names a branch or tag from which `commit` is reachable.
  It is informational and a fetch fallback; it never overrides `commit`.
- Each parameter appears at most once. Values are percent-encoded as RFC
  3986 fragment characters, and `&`, `=`, `#`, and `%` in a value MUST be
  percent-encoded. A consumer MUST fail retrieval on any other parameter
  name, so a later revision can add parameters without older consumers
  silently misreading them.

The result is a syntactically valid URI (`git+https` is a legal scheme
name, `@` is a legal path character), and the commit and subdirectory
parts match pip's direct-reference syntax. The fragment is never sent to a
server.

```json
{
  "identifier": "urn:air:plugins.example:claude-code/review-tools",
  "type": "application/agent-plugins+zip",
  "url": "git+https://git.example/example/claude-plugins.git@a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0#subdirectory=plugins/review-tools&ref=v1.2.0",
  "version": "1.2.0",
  "digest": "sha256:..."
}
```

The entry identifier is unaffected: it stays stable when the commit, ref,
or subdirectory changes.

### Retrieval

A consumer retrieves a Git URL as follows:

1. Parse the Git URL as above. A parse error fails retrieval.
2. Check the repository URL under Safe Fetching. Only Git's HTTPS
   transport is allowed, and the resolved address is checked before and
   after redirects.
3. Fetch `commit` directly, for example with
   `git fetch --depth 1 --filter=blob:none origin {commit}`. If the server
   refuses to fetch by commit and `ref` is present, fetch `ref` and require
   `commit` to be reachable from it. Otherwise fail.
4. Resolve `subdirectory` in that commit. It MUST name a directory (a Git
   tree); a missing path, a file, or a submodule fails retrieval. A sparse
   checkout of that directory is sufficient.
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

Consumers that do not support Git URLs MUST skip entries whose `url` uses
the `git+https` scheme rather than reject the catalog.

### Integrity

The commit pins the content, but it is not a `digest`. Most repositories
use SHA-1 object names, and the specification requires consumers to reject
digests weaker than SHA-256. So the commit stays part of the locator and
`digest` carries integrity, defined over a **tree manifest** of the
retrieved directory:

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

`subject.url` MAY be a Git URL, and as today it MUST exactly equal
`entry.url`. A Git entry can therefore carry a signed Trust Manifest bound
by digest, by URL, or both, with no new Subject member. Because a Git URL
names a commit, a URL binding to it also pins which commit the signer
selected, although only at the strength of the repository's object hash.
Consumers that need SHA-256 assurance require the digest binding, as they
already must for any content assurance under URL binding.

## Rationale

- **No structural change.** The entry keeps "exactly one of `url` or
  `data`", `url` stays a single string as ADR-0006 decided, and the CDDL
  is unchanged. Only the prose that defines what a `url` may hold, and how
  it is retrieved, verified, and signed, grows.
- **Backward compatible, so the timing is flexible.** A v0.9 validator
  accepts a catalog with Git URLs, because `url` is any text. A consumer
  that does not know the scheme fails to fetch that one entry, under its
  existing Safe Fetching rules, instead of rejecting the document. This
  decision can land before v1.0 or as an additive change after it.
- **Familiar and portable.** A Git URL is one string that a person can
  read, copy, and paste, and its core form is already understood by pip,
  uv, and similar tools. A marketplace `git-subdir` source maps to it
  field for field, `ref` included.
- **Signing comes for free.** The existing URL binding extends to Git
  URLs by string equality, so signed Git entries do not wait on a new
  Subject member.

## Alternatives Considered

### A structured `git` content member

Add `git` as a third way to provide artifact content, beside `url` and
`data`, holding a Git Source object with `url`, `commit`, and optional
`path` and `ref` members. Retrieval and integrity would be the same as
above.

This keeps every field separately named and validated, needs no URL
grammar, and keeps `entry.url` strictly HTTPS. It was not chosen because:

- It changes the entry's content choice from two members to three. A v0.9
  consumer or strict validator that enforces "exactly one of `url` or
  `data`" rejects the entry, and possibly the whole catalog, so in practice
  it must land before v1.0 or wait for v2.0.
- It needs a CDDL change, a new object definition, and updates to the
  Data Model, Level 1 conformance, and every place that lists the content
  members.
- A Git entry has no `url`, so signing it is digest-only unless a new
  `subject.git` binding is also defined.

It remains a reasonable choice if the working group prefers explicit
fields over a URL grammar. The retrieval and integrity rules above apply
unchanged.

### A Package URL (purl)

A purl such as `pkg:github/{owner}/{repo}@{commit}#{subpath}` can name a
directory at a commit. It was not chosen because purl is a package
identifier rather than a retrieval locator: its `github` type is tied to
one host, and other hosts need the `generic` type with a `vcs_url`
qualifier, which reintroduces a Git URL inside it.

### A digest over a generated archive

Defining `digest` over a tarball or zip of the directory was rejected,
because archive bytes change with tool versions and compression settings.

### Keep Git coordinates in an extension

The current workaround needs no specification change, but consumers cannot
use an extension to locate the artifact, so every operator must rehost each
artifact as an archive.

## Consequences

- An entry `url` is either an HTTPS URL or a Git URL. Catalog Entry,
  Verifying Artifact Integrity, Safe Fetching, the Subject object, and
  Entry Release Coverage are updated accordingly. The CDDL is unchanged.
- Code that passes `entry.url` straight to an HTTP client gets an error for
  Git URLs. Consumers MUST check the scheme and skip entries they cannot
  retrieve.
- The specification defines and maintains a small URL grammar, including
  percent-encoding and the rule that the commit follows the last `@`.
- A publisher that must serve consumers without Git support can keep
  publishing an HTTPS archive with its usual byte digest, as a separate
  entry with the same `identifier` or instead of the Git URL.
- `ssh`, `git://`, `file://`, and plain `http` repositories are not
  representable. A marketplace source without a pinned commit is pinned by
  the catalog operator, who resolves `ref` to a commit at projection time.
- `subject.url` is no longer HTTPS-only; it is an HTTPS URL or a Git URL.

## Open Questions

- Should a Git-sourced bundle keep the `+zip` or `+gzip` type, or should
  directory forms get their own type names (for example
  `application/agent-plugins` without a suffix)?
- Should Git LFS content be supported by hashing the resolved objects, or
  stay out of scope?
- Should a publisher be allowed to give the same tree-manifest digest to a
  Git URL and to an archive of the same files?
- Should unrecognized fragment parameters be ignored for extensibility
  instead of failing retrieval?
- Should the `git+https` scheme be registered with IANA as a provisional
  scheme, or is defining it in this specification enough?
