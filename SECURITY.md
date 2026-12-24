# Security policy

`snowflake_company_data` is a dbt package that models Snowflake's free public company data and can
match your own records to it. When you run it, its SQL executes in your Snowflake account with your
dbt role, reads the listing (or your replica) and, if you enable matching, the relation you point it
at, and builds models in your database. The threat model is in
[`docs/threat-model.md`](docs/threat-model.md); project conventions are in [`AGENTS.md`](AGENTS.md).

## Reporting a vulnerability

Report it privately to security@zello.com. Do not open an issue or a pull request, and do not
discuss it in a shared channel. This includes a credential or non-public data found in the
repository or its history: say where it is without copying it.

## Security invariants

1. No credentials are committed. The CI profile reads every value from the environment
   ([`integration_tests/ci/profiles.yml`](integration_tests/ci/profiles.yml)); local profiles and key
   files are ignored ([`.gitignore`](.gitignore)).
2. No data from the listing and no real customer data is committed. Fixtures under
   [`integration_tests/seeds/`](integration_tests/seeds/) are synthetic
   ([`AGENTS.md`](AGENTS.md#ground-rules)).
3. The package ships no hooks, grants or `run_query` calls: it only builds models and tests them
   ([`models/`](models/), [`macros/`](macros/), [`dbt_project.yml`](dbt_project.yml)).
4. The matching layer is off unless the installer enables it, and reads only the relation and
   columns the installer names ([`dbt_project.yml`](dbt_project.yml),
   [`int_snoco__match_input.sql`](models/intermediate/int_snoco__match_input.sql)).
5. Every model sets a custom schema name, so with dbt's default schema naming the package's output
   stays in its own schemas ([`dbt_project.yml`](dbt_project.yml)).
6. The parse checks need no secrets. Fork pull requests never receive any and skip the warehouse
   build ([`integration_tests.yml`](.github/workflows/integration_tests.yml),
   [`fusion.yml`](.github/workflows/fusion.yml)).

## Reportable findings

- A break of any invariant above.
- SQL that writes, drops or grants outside the package's own models.
- A value from source data, as opposed to the installer's own configuration, that reaches SQL or
  Jinja as code.
- Matched or input records copied anywhere other than the package's own models.
- A workflow change that gives untrusted pull request code a secret or a write token.
- A new dependency, a dependency from outside the dbt Package Hub, or a much wider version range.

## Not reportable

- Values you set yourself in `vars` (relations, column names, suffix lists) being rendered into SQL.
  They are your project's code and run with your own role.
- Wrong or missing matches, data quality in the listing, cost and performance. Please open an issue.
- The `PARSE_ONLY_NO_SECRETS` placeholders in the CI profile.
- Flaws in Snowflake, dbt or the listing provider's platform.

## Severity

- **Critical:** installing or running the package lets someone else execute SQL or code in your
  environment, or exposes your data to them.
- **High:** the package changes or drops objects it did not create, or a usable credential is
  committed or logged.
- **Medium:** your matched records reach a schema or log you would not expect.
- **Low:** missing hardening that is not exploitable on its own.
