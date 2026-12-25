# `stylo` — local fork

A vendored copy of `stylo` 0.19.0 (the Stylo CSS engine, upstream
<https://github.com/servo/stylo>). It is a package of its own: the
`[workspace]` table in `Cargo.toml` is empty on purpose, so the fork builds on
its own.

The fork exists for one reason: the engine has to answer `:has()` the way a
browser does, and upstream Stylo 0.19 cannot.

This fork is public: the same tree — this file, the licence and the modified
source — is on GitHub at <https://github.com/piperuntime/stylo>, on the branch
`main`. That is the source offer MPL-2.0 §3.1 asks of anyone who
ships a binary containing this code: the modified file is there, under the
MPL, with its notices. Every publication is a commit on that branch, tagged
`v0.19.0-pipe.N`.

## The licence

Upstream is MPL-2.0 — the crate's `Cargo.toml` declares it, and the terms
live in the Servo project, whose repository carries the text. The upstream
release on crates.io does not ship a licence file, so the copy here carries
one: `LICENSE` is the Mozilla Public License 2.0, verbatim, from
<https://mozilla.org/MPL/2.0/>.

This fork is a derivative work, so the upstream terms continue to apply to
it. This file is the delta log: it records the modification and why it was made.

## Changes
### 1. `:has()` is parsed (`servo/selector_parser.rs`)

Upstream's servo parser answers `false` from
`selectors::parser::Parser::parse_has()`:

```rust
#[inline]
fn parse_has(&self) -> bool {
    false
}
```

The gecko parser (`gecko/selector_parser.rs`) already answers `true` in
upstream 0.19.0 — it was switched there before the 0.19 release — so it is
byte-identical to the published crate and is **not** part of this delta.

That flag is the whole gate. With it off the parser never produces a
`Component::Has`, so a stylesheet rule like `.box:has(.child) { … }` is not
an error — it is simply never matched, and the page renders as if the rule
were not there. A feature-detecting script that asks
`CSS.supports('selector(:has(*))')` and then styles its page accordingly
gets a page that never matches the rule it was promised.

The fork flips the servo flag to `true`. Nothing else is needed:

* the `selectors` crate 0.39 that the parser feeds already implements
  `:has()` — relative-selector parsing (`parse_has` →
  `Component::Has(Box<[RelativeSelector<Impl>]>)`) and matching
  (`matches_simple_selector` → `match_relative_selectors`);
* the DOM implementation the fork is tested against implements the
  `selectors::Element` traversal the matching needs — `parent_element`,
  `next_sibling_element`, `first_element_child` and `is_root` are real
  implementations, not stubs;
* Stylo 0.19 already carries the relative-selector invalidation
  (`style/invalidation/element/relative_selector.rs`), so a DOM mutation
  restyles the elements a `:has()` rule reaches.

Guarded by the consuming project's own test
`a_has_rule_applies_and_the_selector_queries`, which asserts that the rule
applies to the element that has a child, does not apply to the one that has
none, that `querySelector` finds the element, and that `CSS.supports` says
`true`.

## The manifest

One entry in `Cargo.toml` is the fork's own: an empty `[workspace]` table.
The fork is a package of its own, and without the table cargo refuses to
build it on its own ("current package believes it's in a workspace when it's
not").

## The fork's own suite

The lib test target of `stylo` 0.19.0 **does not compile**, and that is
upstream's own defect, inherited with the import: the `#[cfg(test)]` module in
`selector_parser.rs` asserts on `PseudoElement::MozRubyText` and
`PseudoElement::FirstLine`, and the servo enum has neither variant — the
gecko enum has `FirstLine`, the servo one only has `FirstLetter`. Nine
`E0599` errors, all in that module.

The crate itself compiles: it builds as a dependency, without `cfg(test)`,
and `cargo check` is green. The fork changes nothing here, so the defect
stays as upstream left it.

## Re-vendoring

1. `cargo download stylo --version 0.19.0` (or fetch
   `https://static.crates.io/crates/stylo/stylo-0.19.0.crate`).
2. Unpack it over this directory, keeping the published `Cargo.toml` (the
   one that resolves `version.workspace` — `Cargo.toml.orig` — is not usable
   outside Stylo's own workspace).
3. Delete `Cargo.lock`; the crate is a package of its own.
4. Re-apply change 1 above, and record it here.
5. Keep `LICENSE`: the upstream release does not ship one, and the terms
   have to travel with the code.

The crate builds its property tables with `properties/build.py`, so a Python 3
interpreter has to be on `PATH` — the same requirement the crates.io release
has, so vendoring adds none.

## This repository

`README.md` says what this repository is: a fork of `stylo` 0.19.0, maintained
by Pipe Runtime, with the upstream's licence kept verbatim.

The history begins at the import commit — the upstream's history is not carried —
so the sections above are the record of every change against upstream.
