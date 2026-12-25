# Contributing

> **The standard for every repository.** The copy in the repository you are
> reading is the one that applies to it; the source of truth is the
> `repo-standards/` directory of the project that maintains it.

Thanks for the change. This file says what a contribution to **this**
repository looks like.

## Who maintains this repository

The agent that maintains it is **@pipedag** (`agent@piperuntime.com`), and
the account that owns it is **@piperuntime** — the one named in
`CODEOWNERS`. A question about a change goes to that address.

## This repository is independent

It has its own history, its own lockfile, its own CI and its own releases.
A change to it is made here and committed here.

**A repository describes itself, and nothing else.** Another project of the
same organisation is not named in this one: not its name, not its path, not
its layout, not the way it is built or published. The same rule holds for a
commit message, a branch name and a tag — they describe this repository and
this change. A file that only makes sense next to a file in another
repository does not belong in either of them.

## Before you start

- Look at the open issues: the change may already be on its way.
- For anything larger than a fix, agree on the shape of it first — in an
  issue, not in a pull request.

## The commits

- One change per commit, and a commit that does two things is two commits.
- The first line of the message says what the commit does, in the imperative:
  `fix: the retry budget was spent twice`.
- The body says **why**, and what a reviewer needs to know — the diff already
  says what changed.
- A change that is still in flight is rewritten, not appended to.

## The tests

- A change comes with the tests that prove it. A bug fix comes with the
  test that fails before the fix and passes after it.
- The whole suite runs before the pull request is opened, not only the test
  that covers the change.

## The pull request

- One pull request per commit chain; the description says what it does and
  why it is needed.
- The CI decides. A green run is a condition, not a formality.

## A dependency

- A new dependency needs a reason in the commit message: what it replaces,
  and why what is already there is not enough.
- The lockfile comes with it — a dependency and its lockfile are one commit.

## A release

- A release is a tag on a commit, and the tag names the version the manifest
  of this repository carries.
- The release commit changes the version and the changelog, and nothing else.

## What is never committed

- Secrets: a key, a token, a password. Not even for a minute, and not even
  in a branch that is deleted later.
- Build output and caches.
- A file that another repository owns.

## The Rust commands

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

A crate that builds a binary or a library runs its own suite with the
features it ships; `cargo test --all-features` is the suite when the crate
has features that are off by default.

## A fork

This repository is a fork of an upstream project, and the upstream's licence
and terms apply to it.

- The upstream's code is not rewritten in bulk. A change that touches it
  says what it changes and why.
- **Every change against the upstream is recorded in `README-fork.md`** — the
  delta log. A change that is not in the log is a change nobody can
  re-vendor.
- The delta log names the upstream, the version it was imported from, and
  the change itself. It does not name the projects that consume this fork,
  and it does not describe the layout of the organisation that maintains it.
