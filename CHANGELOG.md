# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.0.21] - 2026-12-30

### Changed

- The default `stategraph_version` is 4.0.21.

## [4.0.20] - 2026-12-29

### Changed

- The default `stategraph_version` is 4.0.20.

## [4.0.19] - 2026-12-28

### Changed

- The default `stategraph_version` is 4.0.19.

## [4.0.18] - 2026-12-28

### Changed

- The default `stategraph_version` is 4.0.18.

## [4.0.17] - 2026-12-23

### Changed

- The default `stategraph_version` is 4.0.17.

## [4.0.16] - 2026-12-23

### Changed

- The default `stategraph_version` is 4.0.16.

## [4.0.15] - 2026-12-23

### Changed

- The default `stategraph_version` is 4.0.15.

## [4.0.14] - 2026-12-22

### Changed

- The default `stategraph_version` is 4.0.14.

## [4.0.13] - 2026-12-22

### Changed

- The default `stategraph_version` is 4.0.13.

## [4.0.12] - 2026-12-21

### Changed

- The default `stategraph_version` is 4.0.12.

## [4.0.11] - 2026-12-19

### Changed

- The default `stategraph_version` is 4.0.11.

## [4.0.10] - 2026-12-18

### Changed

- The default `stategraph_version` is 4.0.10.

## [4.0.9] - 2026-12-17

### Changed

- The default `stategraph_version` is 4.0.9.

## [4.0.8] - 2026-12-14

### Changed

- The default `stategraph_version` is 4.0.8.

## [4.0.7] - 2026-12-12

### Changed

- The default `stategraph_version` is 4.0.7.

## [4.0.6] - 2026-12-11

### Changed

- The default `stategraph_version` is 4.0.6.

## [4.0.5] - 2026-12-10

### Changed

- The default `stategraph_version` is 4.0.5.

## [4.0.4] - 2026-12-09

### Changed

- The default `stategraph_version` is 4.0.4.

## [4.0.3] - 2026-12-09

### Changed

- The default `stategraph_version` is 4.0.3.

## [4.0.2] - 2026-12-09

### Changed

- The default `stategraph_version` is 4.0.2.

## [4.0.1] - 2026-12-08

### Changed

- The default `stategraph_version` is 4.0.1.

## [4.0.0] - 2026-12-08

Breaking: stop every task before the upgrade to Stategraph 4.0.0.

### Changed

- The default `stategraph_version` is 4.0.0.
- `orchestration_enabled = false` sets `STATEGRAPH_ORCHESTRATION_ENABLED=false`. From Stategraph 4.0.0, Orchestration is on unless that variable is `false`. A `STATEGRAPH_ORCHESTRATION_ENABLED` in `extra_environment` or `extra_secrets` wins.
- Stategraph 4.0.0 keeps the Orchestration tables in the Stategraph database, and its first start copies them from the `terrateam` database of an earlier release. Stop every task before this upgrade: see "To 4.0.0 from an earlier release" in the README.

### Removed

- The `STATEGRAPH_FDW_*` secrets of the task definition. Stategraph 4.0.0 does not read them. A deployment that runs an earlier release with Orchestration on stays on module 3.1.16.

## [3.1.16] - 2026-12-08

### Changed

- The default `stategraph_version` is 3.2.55.

## [3.1.15] - 2026-12-07

### Changed

- The default `stategraph_version` is 3.2.54.

## [3.1.14] - 2026-12-07

### Changed

- The default `stategraph_version` is 3.2.53.

## [3.1.13] - 2026-12-06

### Changed

- The default `stategraph_version` is 3.2.52.

## [3.1.12] - 2026-12-04

### Changed

- The default `stategraph_version` is 3.2.51.

## [3.1.11] - 2026-12-04

### Fixed

- The `oauth_cookie_secret` validation accepts the default, null, on Terraform 1.5: `terraform validate` and `terraform plan` succeed.

## [3.1.10] - 2026-12-04

### Changed

- The default `stategraph_version` is 3.2.50.

## [3.1.9] - 2026-12-03

### Changed

- The default `stategraph_version` is 3.2.49.

## [3.1.8] - 2026-12-02

### Changed

- The default `stategraph_version` is 3.2.48.

## [3.1.7] - 2026-11-30

### Changed

- The default `stategraph_version` is 3.2.47.

## [3.1.6] - 2026-11-27

### Changed

- The default `stategraph_version` is 3.2.46.

## [3.1.5] - 2026-11-26

### Changed

- The default `stategraph_version` is 3.2.44.

## [3.1.4] - 2026-11-24

### Changed

- The default `stategraph_version` is 3.2.43.

## [3.1.3] - 2026-11-24

### Changed

- The default `stategraph_version` is 3.2.42.

## [3.1.2] - 2026-11-19

### Changed

- The default `stategraph_version` is 3.2.38.

## [3.1.1] - 2026-11-18

### Changed

- The default `stategraph_version` is 3.2.37.

## [3.1.0] - 2026-11-17

### Added

- `orchestration_enabled`, `true` by default: Stategraph Orchestration runs, and reaches its database as the database user of the module. A `STATEGRAPH_FDW_*` variable in `extra_environment` or `extra_secrets` wins.

## [3.0.4] - 2026-11-17

### Changed

- The default `stategraph_version` is 3.2.35.

## [3.0.3] - 2026-11-14

### Changed

- The default `stategraph_version` is 3.2.32.

## [3.0.2] - 2026-11-13

### Changed

- The default `stategraph_version` is 3.2.31.

## [3.0.1] - 2026-11-12

### Changed

- The default `stategraph_version` is 3.2.30.

## [3.0.0] - 2026-11-10

Breaking: the module runs the Open Source image by default.

### Changed

- The module runs the Open Source image, `ghcr.io/stategraph/stategraph-server-oss`. An Enterprise deployment sets `edition = "enterprise"` before it upgrades.
- `stategraph_image` defaults to null, and wins over the edition when it is set.

### Added

- `edition`: `oss` (default) or `enterprise`. It selects the server image.
- `stategraph_version`: the release of the server image. Each server release moves the default.

## [2.0.0] - 2026-10-30

The module now follows the Stategraph 3.x server contract.

### Changed

- The default image pins the current server release, and each server release moves it. Pin a release tag in production.
- OAuth settings set `STATEGRAPH_OAUTH_TYPE`, `STATEGRAPH_OAUTH_CLIENT_ID`, `STATEGRAPH_OAUTH_CLIENT_SECRET`, `STATEGRAPH_OAUTH_OIDC_ISSUER_URL`, and `STATEGRAPH_OAUTH_REDIRECT_BASE`, the names the server reads. The `github` provider is removed: the server supports `google` and `oidc`.
- The `stategraph-oauth-<environment>` secret is replaced by `stategraph-server-<environment>`, which holds the cookie secret, the license key, and the OAuth client secret.
- The ALB target group probes `/health/ready`, the container probes `/health/live` with a 120 second start period, and the ECS service has a 300 second health check grace period.
- The container has a 60 second stop timeout.
- `database_engine_version` replaces the fixed `16.3`, defaults to `17`, and lets RDS apply minor upgrades.
- The generated database password excludes the characters RDS rejects.
- `DB_PORT` and the database security group rules use the port the RDS instance reports, in place of a fixed 5432.
- `database_deletion_protection` defaults to `true`, and snapshots get the instance tags.
- `alb_ingress_cidrs` replaces the fixed `0.0.0.0/0` ingress rules. `moved` blocks keep the existing rules.
- The HTTPS listener exists only when `certificate_arn` is set. A `moved` block keeps the existing listener.
- The ALB drops invalid header fields.
- `alb_idle_timeout` defaults to 120 seconds.
- The task definition sets `hostPort`, `mountPoints`, `systemControls`, and `volumesFrom`, so plans no longer show phantom changes.
- The AWS provider must be 6.0 or later. Terraform 1.3 or later.
- The example uses the module from the working tree, the VPC module 6.x, and creates the Route 53 record when `route53_zone_id` is set.
- CI runs `make check`: format, validate, lint, docs, and tests.

### Added

- `license_key`, stored in Secrets Manager and passed as `STATEGRAPH_LICENSE_KEY`.
- `oauth_email_domain`, `oauth_display_name`, and `oauth_cookie_secret`. Without `oauth_cookie_secret`, the module generates one cookie secret and shares it with every task.
- `cost_enabled`, which sets `STATEGRAPH_COST_ENABLED` and points `PRICING_DB_*` at the database server over TLS.
- `security_scanning_enabled`, which sets `STATEGRAPH_SECURITY=1`.
- `extra_environment` and `extra_secrets`, for any other server setting. The execution role gets read access to the extra secrets.
- `ecs_task_role_policy_arns`, for gap analysis of the AWS account.
- `domain_name` and `certificate_arn` are optional. Without them the ALB serves HTTP on its DNS name.
- `alb_internal`, `cpu_architecture`, `database_skip_final_snapshot`, `container_health_check_path`, `container_health_check_start_period`, `container_stop_timeout`, `health_check_grace_period_seconds`, and `secrets_recovery_window_in_days`.
- Outputs `stategraph_url`, `stategraph_secret_arn`, and `ecs_task_definition_arn`.
- `tests/`, run by `tofu test` with a mock AWS provider.
- A Makefile with `check`, `fmt`, `validate`, `lint`, `docs`, and `test` targets.

### Removed

- `container_port`. The image listens on 8080.

## [1.0.0] - 2025-02-09

### Added

- Initial release of Terraform module for deploying Stategraph on AWS ECS
- ECS Fargate cluster and service configuration
- Application Load Balancer with HTTPS/HTTP listeners
- RDS PostgreSQL database (Multi-AZ support)
- Security groups for ALB, ECS tasks, and RDS
- IAM roles for ECS task execution and runtime
- AWS Secrets Manager integration for credentials
- CloudWatch Logs with configurable retention
- Auto Scaling policies based on CPU and memory
- Container Insights enabled by default
- Support for external PostgreSQL databases
- OAuth authentication support (Google, GitHub, OIDC)
- Complete working example with VPC creation
- Comprehensive documentation and README

### Features

- Production-ready defaults (Multi-AZ, autoscaling, backups)
- Development-optimized configuration options
- Cost optimization guidance
- Security best practices (encryption, least privilege IAM)
- Zero-downtime rolling deployments
- Automatic secret rotation support

[Unreleased]: https://github.com/stategraph/terraform-aws-stategraph-ecs/compare/v3.0.4...HEAD
[3.0.4]: https://github.com/stategraph/terraform-aws-stategraph-ecs/compare/v3.0.3...v3.0.4
[3.0.3]: https://github.com/stategraph/terraform-aws-stategraph-ecs/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/stategraph/terraform-aws-stategraph-ecs/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/stategraph/terraform-aws-stategraph-ecs/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/stategraph/terraform-aws-stategraph-ecs/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/stategraph/terraform-aws-stategraph-ecs/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/stategraph/terraform-aws-stategraph-ecs/releases/tag/v1.0.0
