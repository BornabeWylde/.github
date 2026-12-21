# Contributing to BornabeWylde Projects

Thanks for contributing to **BornabeWylde** open-source software!

## Questions, Ideas & General Chat

For setup questions, feature brainstorming, or quick help, join our [Discord community](https://discord.gg/EmadSpC82h).

## Reporting Bugs

1. Search existing issues in the repository first.
2. Use the **Bug Report** issue form when opening a new issue.
3. Attach a **privacy-scrubbed diagnostics bundle** whenever the project provides one (`Copy / Export Diagnostics`, `--diagnostics`, or `/diag`). This strips usernames, home paths, tokens, and secrets automatically.

## Submitting Pull Requests

- **Keep changes focused:** One logical fix or feature per PR; avoid unrelated refactors.
- **Respect portability:** Do not introduce single-distro, single-DE, or hardware-specific runtime assumptions in cross-distro or cross-OS projects. Respect both **Wayland** and **X11** where applicable.
- **Run local checks:** Format, lint, and run the project's test suite before submitting.
- **No secrets or local clutter:** Never commit `.env` files, API keys, tokens, or local IDE configs.

## Code of Conduct

All contributors are expected to follow our [Code of Conduct](./CODE_OF_CONDUCT.md).
