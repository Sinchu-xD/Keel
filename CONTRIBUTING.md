# Contributing to Keel

Thanks for helping improve Keel. Bug reports, documentation fixes, new templates and playbooks, and code changes are all welcome.

## Before you start

- Search the [open issues](https://github.com/uniqueopensource/Keel/issues) to see whether someone already reported the problem or idea.
- Issues labelled [good first issue](https://github.com/uniqueopensource/Keel/labels/good%20first%20issue) are a good place to begin.
- For a larger change, open an issue first so we can agree on the approach.

## Set up

Keel runs on Node.js 24.24 or newer (22.24+ is also supported for the CLI). It has no runtime dependencies to install.

```bash
git clone https://github.com/uniqueopensource/Keel.git
cd Keel
node src/cli.ts --help
```

Try it against the bundled example:

```bash
node src/cli.ts --root examples/python-cli doctor
node src/cli.ts --root examples/python-cli verify --json
```

## Test

```bash
npm test
```

Please add or update a test in `tests/` for every behavior change, and keep `docs/STATUS.md` accurate when you change what is tested or supported.

## Pull requests

- Keep each pull request focused on one change.
- Describe what changed and how you tested it.
- Use only synthetic data in examples and tests. Never commit credentials or private project records.
- Keel never executes recorded commands or playbooks. Please keep it that way.

## Security

Please report security problems privately as described in [docs/SECURITY.md](docs/SECURITY.md), not in a public issue.

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
