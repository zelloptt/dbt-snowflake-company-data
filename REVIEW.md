# Review guidance

Use this guide to choose where to investigate first. These are review obligations, not declared
defects; confirm every finding against the diff. Rules are in [`AGENTS.md`](AGENTS.md).

Repository context: a public, pre-1.0 dbt package that others install into their own Snowflake
account to model the free public company data and match their records to it. A mistake ships to
every installer on upgrade and usually builds without an error. Evidence: `origin/main` history
through `470ca45`. Who installs it is unknown.

## R1 - Silent wrong matches

- **When to focus:** [`macros/`](macros/), `int_snoco__match_input`, `snoco__company_match*`,
  `snoco__company_domains`, thresholds and ranking.
- **Why it matters:** installers may write `company_id` back onto their accounts. A normalization or
  scale mistake matches nothing, or everything. `09c78a5` fixed uppercase domains that never matched.
- **Preserve:** `lower()` before stripping `www.`; Jaro-Winkler divided by 100; names that are only
  a legal form become NULL; one winner per input with a stable tiebreak.
- **Look for:** a fixture case that fails without the change; ties, NULLs and shared domains.

## R2 - Source data turned into false facts

- **When to focus:** staging and intermediate models, `coalesce` across sources, array flattening,
  aggregations over identifiers, securities and attributes.
- **Why it matters:** the listing has defects that produce plausible rows. `max()` per column built
  securities that exist nowhere (`09c78a5`); blank and `XX` country codes passed as ISO values
  (`cca5a71`); oversized LEI arrays needed a cap and a drift test (`09c78a5`, `40c5a30`).
- **Look for:** whole-row selection with a deterministic order; row counts and grain before and
  after; an entry in [`DECISIONLOG.md`](DECISIONLOG.md) and
  [`docs/DISCOVERY.md`](docs/DISCOVERY.md) for a new assumption about the source.

## R3 - Install and parse compatibility

- **When to focus:** [`dbt_project.yml`](dbt_project.yml), [`packages.yml`](packages.yml), test
  syntax, seeds, `var()` defaults.
- **Why it matters:** an installer's `dbt deps` or parse fails. Past cases: a version floor that
  claimed unsupported releases (`09c78a5`), a seed that model-only runs and Fusion could not use
  (`e9c6853`), install instructions that did not resolve (`655a25d`).
- **Preserve:** `require-dbt-version`; a `+schema` on every model; no default for a var declared
  `null` or `[]` through `var(x, fallback)`.
- **Look for:** a run with default vars, with each `_enabled` flag off, and with matching on.

## R4 - Published interface

- **When to focus:** removed or renamed models, columns, vars, macros or tests; release versions.
- **Why it matters:** installers' downstream models and selectors break on upgrade, as with the
  `country` and `state` renames (`cca5a71`).
- **Look for:** a [`CHANGELOG.md`](CHANGELOG.md) entry naming the break and any full refresh; the
  version bump and tag rules in [`RELEASE.md`](RELEASE.md).

## R5 - Public repository

- **When to focus:** fixtures, docs, examples and workflows.
- **Why it matters:** anything committed stays public. Fixtures must be invented, and a workflow
  change can expose secrets.
- **Look for:** no rows copied from the listing, no internal names or credentials, no
  `pull_request_target`.

## Lower attention when these conditions hold

Wording changes to docs that alter no example, pin, var name or described behavior.

## Maintenance and use

Refresh after a release with a breaking change, a new source object or a provider data defect.
