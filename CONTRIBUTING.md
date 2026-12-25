# Contributing

Thanks for helping improve the Ontology-Driven ArangoDB Graph Generator.

## Contributor License Agreement

Contributions from outside Arango are welcome. Before we can accept a pull request, you must have signed the applicable agreement:

- [Individual Contributor License Agreement](https://arango.ai/contributor-license)
- [Corporate Contributor License Agreement](https://arango.ai/corporate-cla), if you contribute on behalf of your employer

These are the same agreements as for ArangoDB itself. To sign, fill in and sign the agreement, then email a scan of it as a PDF to [cla@arangodb.com](mailto:cla@arangodb.com). The agreement itself lists the fax and postal alternatives. Sign before you open the pull request, and mention in the pull request that you have sent it. We cannot merge a pull request from a contributor who has not signed.

## Development Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"

cp .arango.example .arango
docker compose up -d
```

Unit tests do not need a database. Docker and `.arango` are only needed for live transformations and integration tests.

## Checks

Run these before opening a pull request:

```bash
ruff format --check .
ruff check .
pytest

# With ArangoDB running from docker compose
ARANGO_TEST_ENDPOINT=http://localhost:8529 ARANGO_TEST_PASSWORD=change-me pytest -m integration
```

CI also scans the full git history for secrets with gitleaks.

## Pull Request Guidelines

- Keep credentials, private endpoints, customer names, and local absolute paths out of commits.
- Update documentation when commands, config fields, or setup steps change. `tests/test_docs.py` fails if docs mention CLI flags that do not exist.
- Add or update tests for behavior changes.
- Add a line to the `Unreleased` section of `CHANGELOG.md`.
