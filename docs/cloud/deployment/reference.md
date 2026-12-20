---
sidebar_position: 1
sidebar_label: "Deployment Reference"
slug: /cloud/deployment/reference
title: "Deployment Reference"
description: "How Activiti Cloud deploys to Kubernetes: Helm chart, components, naming conventions, environment variables, and API routes."
---

# Deployment Reference

Activiti Cloud is deployed to Kubernetes with Helm. The `activiti-cloud` repository ships the services and their Spring Boot starters; the deployment chart itself lives in a companion repository, [`Activiti/activiti-cloud-full-chart`](https://github.com/Activiti/activiti-cloud-full-chart), which the build tooling clones and versions automatically.

This page is the reference for what a deployment contains and how its pieces are named and configured. For the step-by-step local setup, see [Local Development Setup](../getting-started/local-setup.md).

## How a Deployment Happens

```mermaid
flowchart TD
    S[scripts/local-install.sh] --> C[make clone-chart<br/>clones activiti-cloud-full-chart<br/>needs GITHUB_TOKEN]
    S --> V[Ensure local-values.yaml<br/>working image tags]
    C --> H[make install → helm upgrade --install<br/>activiti-cloud-full-example chart]
    V --> H
    H --> K[Kubernetes namespace pr-env-*<br/>runtime-bundle, query, audit, connector,<br/>identity-adapter, Keycloak, Liquibase]
    K --> P[Post-install: read generated Keycloak client<br/>secret into local .env; acceptance prerequisites may patch deployments]
    P --> G[Gateway hosts: gateway-ns.* / identity-ns.*]
```

Key facts about the Helm step (from the `Makefile`):

- Chart: `activiti-cloud-full-example` inside the cloned full-chart repository (checked out to `.git/activiti-cloud-full-chart`).
- Broker and topology are selected with Helm `--values` files: `rabbitmq-values.yaml` or `kafka-values.yaml`, plus `partitioned-values.yaml` / `non-partitioned-values.yaml` / `prefix-values.yaml` (partitioning) and `default-destinations-values.yaml` / `override-destinations-values.yaml` / `pdb-values.yaml` (destinations). The install script picks the partitioned/destinations variants from the `MESSAGING_PARTITIONED` and `MESSAGING_DESTINATIONS` choices; the Makefile consumes the normalized names directly as `${MESSAGING_PARTITIONED}-values.yaml` and `${MESSAGING_DESTINATIONS}-values.yaml`.
- Fixed `--set` flags: `global.application.name=default-app`, `global.keycloak.clientSecret=<uuid>`, `global.gateway.http=false`, `global.gateway.domain=${GLOBAL_GATEWAY_DOMAIN}`.
- Safety flags: `--atomic --wait --timeout 15m --create-namespace` (the 15-minute timeout is the default; override it with `HELM_INSTALL_TIMEOUT`).
- `make clone-chart` requires a `GITHUB_TOKEN` environment variable.

## Deployed Components

| Component | Deployment name | Image | Role |
|-----------|-----------------|-------|------|
| Runtime Bundle | `{ns}-runtime-bundle` | `docker.io/activiti/example-runtime-bundle:{version}` | Write side; hosts the engine and the primary REST API |
| Query Service | `{ns}-activiti-cloud-query` | `docker.io/activiti/activiti-cloud-query:{version}` | Read-side query model and REST API |
| Audit Service | (chart-managed) | (chart-managed; `local-values.yaml` does not pin it) | Append-only, immutable event log and REST API (`/audit/v1`, `/audit/admin/v1`) |
| Connector | `{ns}-activiti-cloud-connector` | `docker.io/activiti/example-cloud-connector:{version}` | Reference connector application |
| Identity Adapter | `{ns}-activiti-cloud-identity-adapter` | `docker.io/activiti/activiti-cloud-identity-adapter:{version}` | Bridges external identity providers to Keycloak |
| Keycloak | (chart-managed) | chart-managed | Realm, clients, and token issuing |
| Liquibase | (chart-managed) | chart-managed | Database schema management |

`{ns}` is the generated namespace (below). The example services are the default deployment target; production deployments replace them with your own runtime bundle, query, and connector applications built from the Spring Boot starters. See the per-service documentation under [Services](../index.md#the-platform-at-a-glance).

## Namespace Naming

The namespace (`PREVIEW_NAME`) is derived from the installation parameters:

```text
pr-{environment-name}-{broker:0:6}-{p|n}-{d|o|p}
```

| Segment | Values | Example |
|---------|--------|---------|
| `environment-name` | the `-n` argument | `my-env` |
| `broker:0:6` | first 6 chars of the broker: `rabbit` (RabbitMQ) or `kafka` | `rabbit` |
| `p\|n` | partitioning: `p` for `partitioned` **and** `prefix`, `n` for `non-partitioned` | `n` |
| `d\|o\|p` | destination mode: `d` = default, `o` = override, `p` = pdb | `d` |

Examples: `pr-my-env-rabbit-n-d`, `pr-feature-x-kafka-p-o`.

Gateway and identity hosts follow the same namespace:

| Host | Pattern |
|------|---------|
| API gateway | `gateway-{ns}.{GLOBAL_GATEWAY_DOMAIN}` |
| Identity (Keycloak) | `identity-{ns}.{GLOBAL_GATEWAY_DOMAIN}` |

`GLOBAL_GATEWAY_DOMAIN` is `{CLUSTER_NAME}.{CLUSTER_DOMAIN}` for Rancher-managed clusters.

## Environment Variables

The install tooling reads these variables:

| Variable | Values / meaning |
|----------|------------------|
| `PREVIEW_NAME` | Generated namespace (see above); `make install` can accept it as direct input, but `local-install.sh` regenerates it from the required `-n` argument |
| `CLUSTER_NAME` | Target cluster (Rancher) |
| `MESSAGING_BROKER` | `rabbitmq` or `kafka` |
| `MESSAGING_PARTITIONED` | `partitioned`, `non-partitioned`, or `prefix` — the normalized names the Makefile consumes as `${MESSAGING_PARTITIONED}-values.yaml`; the legacy boolean shorthand `true`/`false` (the `-pt` flag) normalizes to `partitioned`/`non-partitioned` |
| `MESSAGING_DESTINATIONS` | `default`, `override`, or `pdb` — normalized to `default-destinations` / `override-destinations` / `pdb`, which the Makefile consumes as `${MESSAGING_DESTINATIONS}-values.yaml` |
| `GLOBAL_GATEWAY_DOMAIN` | Base domain for gateway/identity hosts |
| `GITHUB_TOKEN` | Required by `make clone-chart` |
| `KUBECTL` | Optional path override for the kubectl binary |

Runtime configuration of the services themselves uses Spring Boot properties with `ACT_` environment variable prefixes — for example `ACT_MESSAGING_BROKER`, `ACT_QUERY_CONSUMER_DEST`, `ACT_KEYCLOAK_URL`, `ACT_KEYCLOAK_REALM`. See the configuration tables in [Runtime Bundle Service](../services/runtime-bundle.md), [Query Service](../services/query.md), and [Identity & Security](../architecture/identity.md).

## Kafka

The application layer is broker-agnostic: all services publish and consume through Spring Cloud Stream, and `activiti.cloud.messaging.broker` (default `rabbitmq`) selects the binder — `kafka` sets `spring.cloud.stream.default-binder=kafka`. For local and preview installs the broker is chosen with `MESSAGING_BROKER=rabbitmq|kafka` (validated by `local-install.sh`, default `rabbitmq`), which `make install` applies as `--values $(MESSAGING_BROKER)-values.yaml`.

| Flag | Values file applied | What it changes |
|------|---------------------|-----------------|
| `MESSAGING_BROKER` | `rabbitmq-values.yaml` / `kafka-values.yaml` | Which broker the chart deploys and the services configure against |
| `MESSAGING_PARTITIONED` | `partitioned-values.yaml` / `non-partitioned-values.yaml` / `prefix-values.yaml` | Partitioned (ordering-preserving) production and consumption |

The values files live in the example chart of the external `activiti-cloud-full-chart` repository (the same repository the chart itself is cloned from — see above), not in this repository. The Kafka topology itself (topics, partition counts, consumer group mapping) is therefore defined there and is not documented here. The partitioned choice also changes the generated namespace, for example `pr-my-env-kafka-p-d` — see [Namespace Naming](#namespace-naming).

## Image Versioning

Service images are published to Docker Hub as `docker.io/activiti/{module}:{version}`. `make docker/{module}` builds and pushes an image for a module.

For local and preview deployments, a gitignored `local-values.local.yaml` (repository root) pins known-good image tags per component and avoids pulling unreleased PR images; the tracked `local-values.example.yaml` shows the format:

```yaml
runtime-bundle:
  image:
    tag: "9.1.0-alpha.47"
    pullPolicy: IfNotPresent

activiti-cloud-query:
  image:
    tag: "9.1.0-alpha.47"
    pullPolicy: IfNotPresent

activiti-cloud-connector:
  image:
    tag: "9.1.0-alpha.47"
    pullPolicy: IfNotPresent

activiti-cloud-identity-adapter:
  image:
    tag: "9.1.0-alpha.47"
    pullPolicy: IfNotPresent
```

The install script creates the override file automatically when missing (via `resolve-docker-images.sh`, which discovers the published image tags; the legacy `local-values.yaml` name is still supported), and `--no-local-images` opts out of it in favor of the version generated for the build.

## Post-Install Identity Configuration

The bundled preview stack configures Keycloak through Helm: the realm and client default to `activiti` / `activiti` (since 8.8.1), and the install generates a random client secret stored in the `activiti-keycloak-client` Kubernetes secret — `global.keycloak.clientSecret` *is* that secret, not something separate from it.

`local-install.sh` does not patch deployments afterwards. It reads the generated secret back from the cluster and writes it into the local `.env` as `KEYCLOAK_CLIENT_SECRET` (if you already set `KEYCLOAK_CLIENT_SECRET` in the environment, that value is used instead), so local tooling and acceptance flows can authenticate.

If you deploy without the bundled preview stack — for example against an external Keycloak — configure identity yourself: point the services at your realm (`ACT_KEYCLOAK_URL` / `ACT_KEYCLOAK_REALM`) and provide the client secret — see [Identity & Security](../architecture/identity.md).

## API Routes

Services expose `/v1/...` (user) and `/admin/v1/...` (admin) APIs; selected resources also have V2 variants (`/v2/...` and `/admin/v2/...` — applications on Query and audit events on Audit, both 8.8.2+; the non-admin V2 applications endpoint is 9.1.0, unreleased). When reached through the deployed gateway, the routes are prefixed per service (gateway routing is defined in the full-chart repository):

| Service | Gateway route | Service-level path |
|---------|---------------|--------------------|
| Runtime Bundle | `/rb` | `/v1`, `/admin/v1` |
| Query | `/query` | `/v1`, `/v2`, `/admin/v1`, `/admin/v2` |
| Audit | `/audit` | `/v1`, `/v2`, `/admin/v1`, `/admin/v2` |
| Notifications GraphQL | `/notifications` | `/graphql`, `/v2/ws/graphql` |
| Identity Adapter | `/identity-adapter-service` | `/v1` |

For example, listing process instances through the gateway is `GET http://gateway-{ns}.{domain}/query/v1/process-instances`. Endpoint details are documented in [Runtime Bundle Service](../services/runtime-bundle.md) and [Query Service](../services/query.md).

Accessing locally (the local-install flow port-forwards the Traefik ingress; the install script's next-steps output prints the same command):

```bash
kubectl port-forward svc/traefik 8080:80 -n traefik
```

then call `http://localhost:8080/` with the gateway `Host` header. (`scripts/setup-environment.sh` and the Playwright suite's `start-port-forward.sh` instead default to `svc/ingress-nginx-controller` in namespace `default` — the latter is overridable via `PORT_FORWARD_SERVICE`.) See [Local Development Setup](../getting-started/local-setup.md#local-access) for the full `/etc/hosts` + port-forward procedure.

## Removing a Deployment

```bash
make delete PREVIEW_NAME=pr-my-env-rabbit-n-d
```

This runs `helm uninstall {ns} --namespace {ns}` and then `kubectl delete ns {ns}`. To clean up fully, also remove any `/etc/hosts` entries and stop the port-forward.

## Troubleshooting Pointers

| Symptom | First things to check |
|---------|-----------------------|
| Pods not ready | `kubectl get pods -n {ns}`; logs of `runtime-bundle` and `activiti-cloud-query` |
| Gateway not reachable | Port-forward active? Correct `Host` header? Ingress controller running (`traefik` in namespace `traefik` for the local-install flow) |
| 401/403 on API calls | Keycloak URL/realm env vars on the service; client role (`ACTIVITI_USER` vs `ACTIVITI_ADMIN`) |
| No data in query service | Consumer connected to the broker (`engineEvents` destination); consumer group lag |
| Wrong image pulled | `local-values.yaml` tags; `pullPolicy` |

Full diagnostics commands are in [Local Development Setup](../getting-started/local-setup.md#troubleshooting).
