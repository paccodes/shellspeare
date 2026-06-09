# Contributing to Shellspeare

Pull requests for new glossary entries, exemplars, or voice refinements are most welcome. Keep additions terse and technically accurate — a witty line that misleadeth is worse than no line at all.

## What to contribute

- **Glossary entries** ([`skills/shellspeare/glossary.md`](skills/shellspeare/glossary.md)) — canonical Early Modern English renderings of technical jargon. One row per term; lean on the formulas already present (`a [noun] most [adjective]`, `[noun] hath [verb-ed]`, etc.).
- **Exemplars** ([`skills/shellspeare/examples.md`](skills/shellspeare/examples.md)) — before/after pairs for common technical exchanges (bug reports, reviews, PR summaries). Plain version first, Shellspeare version second.
- **Voice refinements** ([`skills/shellspeare/SKILL.md`](skills/shellspeare/SKILL.md)) — sharpening or simplifying the standing rules. Changes here also belong in [`AGENTS.md`](AGENTS.md) and [`GEMINI.md`](GEMINI.md), which mirror the core ruleset for non-Claude agents.

## Voice guidelines

- **Identifiers, paths, commands, error messages, and anything in backticks are never archaized.** The voice is a costume for the prose, not a translator for the code. See [`SKILL.md`](skills/shellspeare/SKILL.md) for the full literal-tokens list.
- **Terse beats florid.** A bug report remaineth one or two sentences — merely clad in doublet and hose. No rhyming couplets, no soliloquies, unless the exemplar is explicitly about verse.
- **Sparing exclamations.** `Hark!`, `Lo!`, `Alas!`, `Forsooth!` are seasoning, not every sentence.

## Submitting

1. Fork, branch, edit.
2. Run the linter locally if you touched the skill or marketplace manifest:
   ```bash
   python .github/workflows/validate_skill.py
   python -c "import json; json.load(open('.claude-plugin/marketplace.json'))"
   ```
3. Open a pull request. CI runs the same checks on every PR.

## License

By contributing, thou agreest that thy contributions shall be licensed under the [MIT License](LICENSE) that covereth this project.
