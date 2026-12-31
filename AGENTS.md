# uk-bank-holidays

Desktop app for UK bank holidays, written in Rust on [GPUI](https://gpui.rs/) and
[gpui-kit](https://gpui-kit.com/).

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues, driven by `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical roles, each label string equal to its name. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

### Research notes

Findings from investigating a question go in `docs/research/`, one file per question, styled like
the ADRs. Cite files, not line numbers — line numbers rot the moment the code moves.

### VM testing

Before checking the app in a tart VM, read `docs/agents/vm-testing.md`.
