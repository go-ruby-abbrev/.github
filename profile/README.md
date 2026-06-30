<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-abbrev/brand/main/social/go-ruby-abbrev.png" alt="go-ruby-abbrev" width="640"></p>

<h1 align="center">go-ruby-abbrev</h1>
<p align="center"><strong>Ruby's abbrev — unambiguous prefix abbreviations — in pure Go, MRI-compatible, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-abbrev.github.io">Website</a> ·
  📚 <a href="https://go-ruby-abbrev.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-abbrev.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-abbrev/abbrev/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-abbrev is a pure-Go (no cgo) reimplementation of Ruby's **abbrev** standard library — MRI's `Abbrev.abbrev` and the `Array#abbrev` core extension. Given a set of words it computes the set of *unambiguous abbreviations*: every prefix that identifies exactly one word, plus each full word. It is a faithful, byte-for-byte port of upstream `abbrev.rb` (Akinori MUSHA), reproducing MRI's edge cases — ambiguous prefixes dropped, empty/duplicate words, a literal (not pattern) prefix filter, and multibyte words split on characters — without any Ruby runtime. It is a **standalone, reusable** module bound into [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) by `rbgo` as a native module, just like go-ruby-regexp and go-ruby-erb — differential-tested against MRI, 100% coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**abbrev**](https://github.com/go-ruby-abbrev/abbrev) | the library: Ruby's abbrev unambiguous-prefix library in pure Go |
| [**docs**](https://github.com/go-ruby-abbrev/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-abbrev.github.io/docs/) |
| [**go-ruby-abbrev.github.io**](https://github.com/go-ruby-abbrev/go-ruby-abbrev.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-abbrev/brand) | logos and brand assets |


## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Extracted from rbgo, reusable by anyone.** A standalone library; `rbgo` binds
  it as a native module, the same pattern as go-ruby-regexp and go-ruby-erb.
- **MRI byte-exact.** Output matches reference Ruby exactly, validated by a
  differential oracle against the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** A faithful, byte-for-byte port of upstream `abbrev.rb` (Akinori MUSHA): a single `Abbrev(words, prefix...)` covering both `Abbrev.abbrev` and the `Array#abbrev` core extension. It computes every unambiguous prefix plus each full word, with the optional **literal-string** prefix filter, and reproduces MRI's edge cases — ambiguous prefixes dropped, empty and duplicate words, and multibyte words split on **characters**. Validated by a **differential oracle** against the system `ruby` / `Abbrev.abbrev` at 100% coverage, `gofmt` + `go vet` clean, CI green across the six 64-bit Go targets and three OSes.
Differential-tested against MRI at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x) and three operating systems (Linux, macOS, Windows). It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
