# Changelog

## 0.1.7

### Internal

- **One formatting check before a push.** The Claude Code hook that ran before a push is gone, because hk's pre-push hook checks the formatting whoever pushes.

## 0.1.6

### Internal

- **Renovate alone updates dependencies.** Dependabot opened the same updates beside it.

## 0.1.5

### Changed

- **The README shows the extension at work.** Screenshots cover highlighting, completion, hover and a type error in a template.

## 0.1.4

### Changed

- **The extension runs its own askama-analyzer, not one on `PATH`.** A copy on `PATH` took precedence over the downloaded release and was never updated, so an old one left newer kinds of template without completion, hover or errors, and nothing said why. `lsp.askama-analyzer.binary.path` still names a build to run instead. rust-analyzer is still taken from `PATH` first.

### Internal

- **Shared release tasks.** `changelog`, `release` and a new `unreleased` (what is waiting to be released; exit 1 when nothing is) come from radiosilence/repo-tools at a pinned commit, in place of copies that had drifted.
- **Shared tasks from repo-tools' main.** `changelog`, `unreleased`, `release`, `fmt`, `audit` and `setup:hooks` come from radiosilence/repo-tools as a whole directory, so new shared tasks arrive without a change here; a task of the same name here still wins.
- **Dependencies are updated.** Every crate moves to its newest compatible release that is at least three days old.
- **Pull requests skip the audit and builds.** Pull requests run formatting, lint and tests; the security audit and the release build of the extension run on `main`.
- **Git hooks shared from repo-tools.** `hk.pkl` replaces `lefthook.yml` and amends the hooks every Rust repository uses, so a fix to them reaches this one without a pull request. Commits now set unstaged changes aside while formatting, and check staged workflows and scripts with actionlint and shellcheck. Run `mise run setup:hooks` to install them.

## 0.1.3

### Internal

- **Cargo dependencies updated.** `cargo update` moves dependencies to their newest releases: `memchr`, `serde_json`.

## 0.1.2

### Internal

- **Cargo dependencies updated.** `cargo update` moves the lockfile to the newest compatible releases, including rustls 0.23.48.

## 0.1.1

### Added

- **Completion offers loop variables, tags, filters and template paths, and go to definition follows includes, macros and blocks.** Completion of a bare name offered only the template struct's fields; it now offers the loop variables and `let` bindings in scope too, tag keywords with the closing tag of the innermost open block first, askama's built-in filters after a pipe, and template files inside `extends`, `include` and `import`. Go to definition takes a path to its file, a `call` to its macro and an overriding block to the parent's. Zed shows rust-analyzer loading as progress, and a Claude Code plugin gives Claude Code's LSP tool the same analysis.

### Changed

- **The extension downloads askama-analyzer from its own repository.** The language server is now developed and released in radiosilence/askama-analyzer, so it ships on its own schedule and installed extensions take its newest release; this repository keeps the grammar and the extension.
- **The extension sits at the repository's root.** A dev extension installs from the repository itself rather than from `editors/zed`, and the registry entry needs no `path`.

### Internal

- **The grammar's crate is named `tree-sitter-askama`.** Its old name came from the workspace it shared with the language server.

## 0.1.0

### Added

- **Askama templates get completion, navigation and errors in Zed.** Askama turns a template into Rust inside a derive macro, so rust-analyzer could only report a broken template as an error on the struct. The new Zed extension highlights templates with a grammar of its own and runs `askama-analyzer`, which feeds askama's generated code to the user's own rust-analyzer, as Zed's `lsp.rust-analyzer` settings configure it, and maps completion, hover, definitions, references, renames and errors back to the template. The extension downloads askama-analyzer from this repository's releases and keeps it current, unless `lsp.askama-analyzer.binary` names one.
- **Templates can be formatted.** `askama-analyzer fmt` (and formatting in the editor) gives tags one space inside their delimiters and Rust-style spacing in expressions, filters, patterns and arguments, leaving text outside tags, raw blocks, comments' text and line breaks inside tags as written; it refuses any change that would alter what askama parses, and `--check` lists unformatted templates for CI.
