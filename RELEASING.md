# Releasing `indevolt-modbus`

This document describes how to release a new version of `indevolt-modbus` to PyPI.

## Tagging Convention

> [!IMPORTANT]
> **Release tags must be bare semantic versions without a leading `v`** (e.g. `0.1.5`, `1.0.0`).
> Do not use `v`-prefixed tags like `v0.1.5`.

Release tags are directly substituted into `pyproject.toml` during the release workflow to set the package version according to PEP 440.

## Release Process

1. **Verify CI**: Ensure that the `CI` workflow is green on the `main` branch.
2. **Draft a GitHub Release**:
   - Go to GitHub Releases: **Draft a new release**.
   - **Choose a tag**: Enter the new version number as a bare tag (e.g. `0.1.5`).
   - **Target**: `main`.
   - **Title**: Enter the version number (e.g. `0.1.5`).
   - **Description**: Provide release notes / changelog.
3. **Publish the Release**:
   - Click **Publish release**.
   - The `.github/workflows/publish.yml` workflow will automatically trigger, build the wheel and source distribution, and publish the package to PyPI via Trusted Publishing.

Configure a PyPI Trusted Publisher for GitHub owner `eliaslecomte`, repository
`indevolt-modbus`, workflow `publish.yml`, and environment `pypi` before publishing.

## First publication setup

1. Sign in to [PyPI](https://pypi.org/) with a verified email address and
   two-factor authentication enabled.
2. Open [account Publishing](https://pypi.org/manage/account/publishing/) and add
   a **pending GitHub publisher** with these exact values:

   | Field | Value |
   | --- | --- |
   | PyPI project name | `indevolt-modbus` |
   | Owner | `eliaslecomte` |
   | Repository | `indevolt-modbus` |
   | Workflow filename | `publish.yml` |
   | Environment | `pypi` |

   Use only the filename, not `.github/workflows/publish.yml`. A pending
   publisher creates the project on its first successful upload; it does not
   reserve the name. No PyPI API token or GitHub secret is needed.
3. Create the `pypi` environment in the repository's GitHub Settings →
   Environments. Optionally add a required reviewer to control publication.
   If restricting deployment refs, allow the release tags; manual workflow
   retries also need their selected workflow ref allowed.
4. Land the preparation changes on `main` and wait for CI, including the
   package job. Choose the first release version (suggested: `0.1.0`).
5. Follow the release process above only when publication is authorized.
   Publishing the GitHub Release starts the real PyPI upload. Manual dispatch
   of `publish.yml` also uploads to real PyPI; it is not a dry run.
6. After success, verify the version and files on
   [PyPI](https://pypi.org/project/indevolt-modbus/), install
   `indevolt-modbus==<version>` in a clean environment, and update the README's
   installation instructions to use PyPI.

Source checkouts retain `0.0.0`; the workflow substitutes the release tag only
in its build checkout. Do not upload locally built `0.0.0` artifacts. A published
version cannot be reused with different files; fixes require a new version.
The manual workflow accepts an existing bare release tag for retrying a failed
publication, not for overwriting a successful one.

## Local verification without uploading

```sh
uv sync --locked
uv run ruff check .
uv run ruff format --check .
uv run mypy
uv run pytest
uv build
uvx twine check --strict dist/*
```

Build output belongs in ignored `dist/`. Verify that the wheel includes
`indevolt_modbus/py.typed` and the Apache license and that the source archive
can build independently. Preserve the upstream copyright notices in `LICENSE`.
Runtime metadata uses `modbus-connection[tmodbus]>=4.12.4`; `uv.lock` fixes the
versions used for development, but is not a dependency lock for library users.
A future Home Assistant Core integration should pin the chosen published library
version in its manifest.

References: [PyPI pending publishers](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/)
and [publisher configuration](https://docs.pypi.org/trusted-publishers/adding-a-publisher/).
