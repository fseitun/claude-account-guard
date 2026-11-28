# Contributing

Issues and pull requests are welcome: bug reports, ideas, questions, and fixes.

- For anything bigger than a small fix, open an issue first so we can agree on the approach before you spend time on it.
- Keep pull requests focused on one change, and match the existing style.
- Security problems go through [SECURITY.md](SECURITY.md), not public issues.

## Checks

CI runs these, so run them before opening a PR:

```bash
pip install ruff
ruff check .
ruff format --check .
python -m unittest discover tests/ -v
```

## License

By contributing, you agree that your contributions are licensed under the project's [MIT License](LICENSE).
