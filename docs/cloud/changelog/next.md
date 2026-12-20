---
slug: /cloud/changelog/next
title: "9.1.0 (unreleased)"
sidebar_label: "9.1.0 (unreleased)"
description: "Changes currently staged on the Activiti Cloud develop branch for the next release (9.1.0): Hazelcast message-store removal, Cloudsmith-only Maven deploy, V2 non-admin applications, admin task release, service-task type exposure, and error-boundary output mapping."
---

# Version 9.1.0 (unreleased)

The changes below are currently staged on the `develop` branch of `activiti-cloud` for the next release, version `9.1.0`. This page is a point-in-time snapshot — **last checked at commit `a6ccc9b5fb` (2026-12-03)** — and the final release content may differ.

The platform baseline has evolved across [8.8.1](./v8-8-1.md) and [8.8.2](./v8-8-2.md): 8.8.1 moves to Spring Boot 4.0.6, while 8.8.2 uses Spring Boot 4.0.9 with Spring Framework 7.0.10 supplied by the Boot BOM. Java 25 and the dual Jackson 3 / Jackson 2 stack are also part of this baseline. Everything listed here is new on top of that baseline.

## Breaking Changes & Mitigations

- **Hazelcast message-store starter removed** — `activiti-cloud-starter-messages-hazelcast` and its `HazelcastMessageStore` auto-configuration have been removed as unused (AAE-57368). **Mitigation:** use the JDBC or Redis message-store backends instead (see [Messages Service — Backends](../services/messages.md#backends)); deployments that depended on the Hazelcast starter must migrate their `MessageGroupStore` configuration.
- **Maven deploy is Cloudsmith-only** — the Nexus deploy is removed; `maven-deploy` publishes to Cloudsmith only, and a pull-through mirror is configured for all repositories except `activiti-releases` / `activiti-snapshots` (AAE-55511). Cloudsmith publishing and consumption was introduced in [8.8.2](./v8-8-2.md). **Mitigation:** update your Maven repository configuration if your build still points at the old repositories.

## New Features

- **Output mapping for error boundary events** — error boundary events support output mappings, and `SignalBehaviourConfigurer` was renamed to `CloudBehaviorFactoryMappingConfigurer` in the cloud engine auto-configuration (AAE-53163). **Note:** if you customize behavior-factory mappings programmatically, update the configurer class name.
- **Service task type in the service task list response** — admin service task listings expose the service task type, and service task lists can be sorted by it (AAE-53304, AAE-56821).
- **V2 non-admin applications endpoints** — complementing the V2 applications admin endpoint that shipped in [8.8.2](./v8-8-2.md) (AAE-55743), V2 non-admin applications endpoints are added (AAE-56060).
- **Admin endpoint for releasing assigned tasks** — administrators can release tasks that are assigned back to the candidate pool (AAE-52558).
- **Ephemeral flag resolved from mappings** — connector/integration variables resolve their ephemeral flag from the process-extension mappings (AAE-55219).

## Bug Fixes

- `CloudBpmnError` propagation is retried on optimistic locking failure instead of being lost (AAE-56320).
- Process instances linked after start are now registered in the process hierarchy (AAE-56068).
- Restricted process instance search now uses a `UNION` of visible ids, fixing results for restricted users (AAE-57022).

## Performance

- New partial covering index on task status for unassigned tasks (AAE-57034) and a covering index for the admin process instance search count (AAE-56955).
- Dropped redundant indexes in the Query and Audit schemas (AAE-57225).
- WebSocket connections are closed for inactive clients (AAE-55954).

## Related Links

- [GitHub repository](https://github.com/Activiti/activiti-cloud)
- [Engine 9.1.0 changelog](/docs/changelog/next)
- [Previous release: 8.8.2](./v8-8-2.md)