# BigQuery dataset location testbed for dbt v1 and v2

This dbt project reproduces a BigQuery dataset location permission error in dbt v2 and verifies a proposed fix. The same `grant_probe` model, profile, dataset, runner service account, and table-level `grants` configuration are used for each run.

| Build | Observed result |
| --- | --- |
| dbt Core 1.12.6 + dbt-bigquery 1.12.1 | Model succeeds; the grantee service account can read `id=42` |
| Unpatched dbt v2.0.9 | Model fails with a 403 on project-wide `INFORMATION_SCHEMA.SCHEMATA` |
| Patched dbt OSS v2.0.8 + patched BigQuery ADBC Go driver | Model succeeds; the grantee service account can read `id=42` |

See [the verification guide](repro/doc/verification.md) for setup, commands, IAM reset steps, exact observations, and build details. The unpatched public release and the patched source build have different version numbers; record both when citing these results.

On 2026-12-15, the [official stable dbt 2.0.20 binary was verified](repro/doc/official-v2-20261215.md) to use the REST-based dataset location lookup successfully with the existing dataset-scoped runner permissions, while the old project-wide SCHEMATA query still failed with a 403.

Infrastructure for the isolated dataset and two test service accounts is in [repro/infra](repro/infra/README.md). Terraform commands are run manually.
