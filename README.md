# marketshare

Legacy Django market share coursework/demo app.

## Status

This repository is retained for historical reference. It was last updated in
2020 and still uses legacy Python/Django conventions, including Python 2 style
syntax in the app code. Treat it as archived learning material unless it is
explicitly revived.

## Repository Layout

- `appsuite/manage.py` - Django project entry point
- `appsuite/marketshare/` - marketshare app views, forms, models, and tests
- `appsuite/db.sqlite3` - checked-in sample SQLite database from the original
  project state

## Local Use

No supported modern setup is currently documented. Before running this project,
review the historical Django/Python requirements and use an isolated virtual
environment.

## Tests And CI

The current GitHub Actions workflow performs repository hygiene checks only. It
does not execute the legacy application, because the code predates current
GitHub-hosted Python runtimes.

## Secrets Policy

Do not commit real credentials, API keys, local database dumps, runtime logs, or
`.env` files. Keep local configuration outside git and use redacted examples
only.
