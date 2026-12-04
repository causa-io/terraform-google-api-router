# 🔖 Changelog

## Unreleased

## v1.0.0 (2026-12-04)

Features:

- Support version `8.x` of the `google` Terraform provider.

## v0.4.0 (2026-11-21)

Features:

- Support setting a Cloud Armor security policy on the backend service of each Cloud Run service.

## v0.3.2 (2025-10-08)

Fixes:

- Filter out Cloud Run services with no path to prevent errors when creating URL maps.

## v0.3.1 (2025-09-12)

Chores:

- Bump google provider supported versions.

## v0.3.0 (2024-08-30)

Breaking changes:

- Drop support for Google provider `< 6.0.0` and support `6.*.*`.

Chores:

- Explicitly disable Identity-Aware Proxy.

## v0.2.0 (2024-04-25)

Features:

- Support the optional `custom_request_headers` field for `google.cloudRun` services.

## v0.1.1 (2024-02-21)

Chores:

- Upgrade compatible `google` provider versions to support `5.*.*`.

## v0.1.0 (2023-09-28)

Features:

- Implement the first version of the module, supporting services of type `google.cloudRun`.
