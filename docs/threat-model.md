# Threat model

Threat model for the `snowflake_company_data` dbt package and the people who install it. Revisit it
when the package gains a hook, macro that runs SQL, dependency, source or workflow.

## Summary for Codex Security

Paste this into the repository's threat model in Codex Security.

> Open source dbt package for Snowflake. It runs in the installer's account with the installer's dbt
> role, reads Snowflake's free public company data and optionally one relation the installer names,
> and builds tables and views in the installer's database. Installer vars are trusted configuration;
> source data is untrusted. The package has no hooks or grants. It is distributed by git tag. Pull
> requests, including from forks, run in GitHub Actions; only same-repository runs get warehouse
> secrets. Prioritize SQL that writes outside the package's models, source values reaching SQL or
> Jinja as code, workflow secret handling, dependency and release integrity, and any real or
> redistributed data in fixtures.

## System

| Component | Role |
|---|---|
| [`models/`](../models/) | Staging views, ephemeral intermediates and published tables |
| [`macros/`](../macros/) | Name and domain normalization, similarity, blocking key |
| [`integration_tests/`](../integration_tests/) | A project that builds the package on synthetic fixtures |
| [`.github/workflows/`](../.github/workflows/) | Parse checks, an optional warehouse build, lockfile check |

## Entry points

1. **Source data** from the listing or a replica: company names, domains, identifiers.
2. **Installer configuration:** `vars` that name databases, relations and columns.
3. **The installer's matching input**, when matching is enabled.
4. **Pull requests**, including from forks.
5. **Dependencies:** `dbt_expectations` ([`packages.yml`](../packages.yml)) and, in CI, dbt itself.

## Trust boundaries and authentication

- The package holds no credentials of its own. It runs under the installer's dbt connection.
- Listing data is read through `source()` or a relation var; it is never executed as SQL.
- Fork pull requests get no repository secrets. The warehouse build runs for pushes to `main` and
  same-repository pull requests
  ([`integration_tests.yml`](../.github/workflows/integration_tests.yml)).
- Changes to `main` go through a pull request, normally with code owner review.

## Sensitive data and privileged actions

- With matching enabled, the output holds your record ids and matched names or domains
  ([`snoco__company_match_candidates.sql`](../models/snoco__company_match_candidates.sql)). Access to
  them follows your own schema grants.
- The only statement that drops anything is the test project's
  [`drop_ci_schema`](../integration_tests/macros/drop_ci_schema.sql), which removes the schema of its
  own run. It is not part of the package.

## Threats

| ID | Threat | In place | Still open |
|---|---|---|---|
| T1 | A release runs unexpected SQL with your role | No hooks or grants; review on `main` | A git tag can be moved: pin a commit SHA if you need a fixed version |
| T2 | Source values injected into SQL | Values are handled as column data, not rendered into SQL text | Keep it that way in any new macro that reads query results |
| T3 | Wrong matches lead you to act on the wrong company | Method, score, `is_ambiguous` and `is_shared_domain` are exposed | Name matching is fuzzy; review before automating on it |
| T4 | A provider data defect creates false identifier rows | Identifier array cap and drift test ([`dbt_project.yml`](../dbt_project.yml)) | Other defect shapes may pass |
| T5 | Dependency compromise | One hub dependency with a bounded minor range | Your project resolves the exact version |
| T6 | A git install brings in development files | dbt parses only the configured paths | A clone ignores `export-ignore` ([`README.md`](../README.md#install)) |
| T7 | Real or licensed data enters fixtures or history | Synthetic-fixture rule and PR checklist | No automated check |
| T8 | A CI change exposes secrets | `pull_request` trigger; fork runs get none; [actions lockfile](../.github/workflows/actions.lock) | Review every workflow change |

## Uncertain assumptions

- The listing's contents and terms are controlled by its provider and can change at any time.
- The package assumes your `vars` are written by people already trusted to run SQL in your project.
