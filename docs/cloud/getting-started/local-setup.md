---
sidebar_position: 2
sidebar_label: Local Development Setup
slug: /cloud/getting-started/local-setup
title: "Local Development Setup"
description: "Deploy a full Activiti Cloud stack to a Kubernetes cluster with one script, connect to it locally, and run the acceptance tests."
---

# Local Development Setup

This page shows how to deploy a complete Activiti Cloud stack to a Kubernetes cluster for local development and testing. The stack includes the runtime bundle, query, audit, and messages services, the connector service, the identity adapter, the API gateway, and the messaging broker. Everything is deployed with Helm into its own namespace.

The entry point is a single script:

```bash
./scripts/local-install.sh -n my-env
```

It configures the cluster connection, ensures reliable Docker image tags, runs the Helm deployment, writes `/etc/hosts` entries, resolves the Keycloak client secret (reading it back from the cluster when you have not supplied one), and generates a `.env` file for the Playwright acceptance tests.

## Prerequisites

| Tool | Required | Purpose |
|------|----------|---------|
| `kubectl` | Yes | Cluster access and verification |
| `helm` (v3+) | Yes | Chart deployment |
| `yq` | Yes | YAML processing of image overrides |
| `python` | No | Fallback version parsing in the Makefile (only used if no `VERSION` file is present; the install script always writes one) |
| `git` | Yes | Cloning the full Helm chart |
| `rancher` CLI | Optional | Generating the kubectl config from a Rancher-managed cluster |
| Node.js and npm | Optional | Running the Playwright acceptance tests |

Install missing tools with Homebrew on macOS:

```bash
brew install kubectl
brew install helm
brew install yq
brew install rancher-cli
```

The Makefile clones the Helm chart repository `Activiti/activiti-cloud-full-chart` into `.git/activiti-cloud-full-chart`, authenticated with the `GITHUB_TOKEN` environment variable:

```bash
export GITHUB_TOKEN=<your GitHub token>
```

You also need cluster access. The script accepts either a working `kubectl` connection or the Rancher CLI (see [Cluster configuration](#cluster-configuration)). No Kubernetes cluster? The script suggests creating one with kind or minikube:

```bash
brew install kind
kind create cluster --name activiti-local
```

## Cluster configuration

The script has three ways to end up with a working kubectl connection.

### Option 1: Automatic (recommended)

If `kubectl cluster-info` succeeds, the script uses your current context and auto-detects the cluster name:

```bash
./scripts/local-install.sh -n my-test
```

Contexts named `activiti-hackathon` or `activiti-community` map to a cluster of the same name, contexts matching `*rancher*` map to `activiti`, and any other context name is used as the cluster name directly.

### Option 2: Specify the cluster

```bash
./scripts/local-install.sh -n my-test -c activiti-hackathon
```

### Option 3: Generate the kubectl config from Rancher

```bash
./scripts/fix-kubectl-config.sh activiti-hackathon
./scripts/local-install.sh -n my-test
```

`fix-kubectl-config.sh` requires the Rancher CLI, checks that your current Rancher context targets the given cluster (run `rancher context switch` first if not), backs up `~/.kube/config` to a timestamped copy, and writes a fresh kubeconfig with `rancher clusters kubeconfig`. The default cluster name is `activiti`.

If you prefer plain kubectl, configure the context yourself and then run the install:

```bash
kubectl config get-contexts
kubectl config use-context your-context
./scripts/local-install.sh -n my-test
```

## The install script, step by step

```mermaid
flowchart TD
    A[Parse arguments and validate<br/>-n required, broker, partitioning, destinations] --> B{kubectl connected?<br/>kubectl cluster-info}
    B -->|yes| C[Auto-detect cluster name<br/>or use -c value]
    B -->|no| D{rancher CLI available?}
    D -->|yes| E[scripts/fix-kubectl-config.sh<br/>kubeconfig from Rancher]
    D -->|no| F[Fail: configure kubectl manually]
    C --> I[Check prerequisites<br/>kubectl, helm, yq, python3, git]
    E --> I
    I --> J{local-values.local.yaml exists?}
    J -->|yes| K[Use pinned image tags]
    J -->|no| L[scripts/resolve-docker-images.sh<br/>create local-values.local.yaml]
    K --> M[Generate environment variables<br/>PREVIEW_NAME, hosts, VERSION]
    L --> M
    M --> N[Delete existing namespace<br/>kubectl delete ns, ignore errors]
    N --> O[make install<br/>helm upgrade --install --atomic --wait<br/>timeout 15m]
    O --> Q[Append /etc/hosts entries<br/>gateway and identity host to 127.0.0.1]
    Q --> P[Resolve Keycloak client secret<br/>KEYCLOAK_CLIENT_SECRET env, or read the<br/>activiti-keycloak-client secret from the cluster]
    P --> R[Write .env for Playwright tests]
```

### Script options

| Option | Description | Default |
|--------|-------------|---------|
| `-n, --name <name>` | Environment name, used in the namespace and hostnames. Required. | - |
| `-c, --cluster <name>` | Cluster name; used to build gateway domains. | Auto-detected from the kubectl context |
| `-b, --broker <broker>` | Messaging broker: `rabbitmq` or `kafka`. | `rabbitmq` |
| `-p, --partitioning <mode>` | Partitioning mode: `partitioned`, `non-partitioned`, or `prefix`. | `non-partitioned` |
| `-pt, --partitioned <bool>` | Legacy partitioned flag: `true` or `false`. Superseded by `-p`. | `false` |
| `-d, --destinations <mode>` | Destinations mode: `default`, `override`, or `pdb`. | `default` |
| `--destinations-option <opt>` | Destinations option: `default-destinations`, `override-destinations`, or `pdb` (same spelling as CI). | - |
| `-v, --version <version>` | Version to deploy. | Tag from `local-values.local.yaml`, or `0.0.1-<name>-SNAPSHOT` without local images |
| `--no-local-images` | Skip `local-values.yaml` and use the generated image versions. | Off |
| `--dry-run` | Print the commands without executing them. | Off |
| `-h, --help` | Show help. | - |

Examples:

```bash
# Basic deployment with RabbitMQ
./scripts/local-install.sh -n michal-test

# Kafka, partitioned messaging, override destinations
./scripts/local-install.sh -n feature-xyz -b kafka -p partitioned -d override

# RabbitMQ with pod disruption budgets enabled
./scripts/local-install.sh -n rabbit-pdb -d pdb

# Custom cluster and version
./scripts/local-install.sh -n my-env -c activiti-community -v 1.2.3-SNAPSHOT

# Preview what would happen
./scripts/local-install.sh -n test-env --dry-run
```

## Generated namespace

The namespace follows this pattern:

```text
pr-{environment-name}-{broker}-{partitioned}-{destinations}
```

where the broker contributes `rabbit` for `rabbitmq` or `kafka` for `kafka`, the partitioning mode contributes `p` (for `partitioned` **and** `prefix`) or `n` (for `non-partitioned`), and the destinations choice contributes `d` (default), `o` (override), or `p` (pdb). Examples:

- `pr-michal-test-rabbit-n-d` (RabbitMQ, non-partitioned, default destinations)
- `pr-feature-xyz-kafka-p-o` (Kafka, partitioned, override destinations)
- `pr-rabbit-prefix-rabbit-p-d` (prefix partitioning — note it shares the `p` character with `partitioned`)

The script deletes any existing namespace with that name before deploying, so re-running the command for the same environment name is idempotent.

## Keycloak configuration

The preview stack bundles its own Keycloak in the preview namespace. The realm and client default to `activiti` / `activiti`, and Helm generates a random client secret stored in the `activiti-keycloak-client` Kubernetes secret. The Keycloak admin username and password live in the `keycloak-admin-credentials` secret in the same namespace as the Keycloak pod.

The install script reads the `KEYCLOAK_REALM` and `KEYCLOAK_CLIENT_ID` environment variables (defaulting to `activiti` / `activiti`) and writes them into the generated `.env` for the acceptance-test environment. They are not passed as explicit Helm `--set` arguments. The immediate `local-install.sh` path only reads the generated client secret; however, the documented acceptance-prerequisites step patches workloads and consumes `KEYCLOAK_REALM`, so setting it can affect deployed services in that flow. `KEYCLOAK_CLIENT_ID` remains chart-dependent.

The client secret is optional for the script:

- If you set `KEYCLOAK_CLIENT_SECRET` in the environment, that value is used as-is.
- Otherwise, after the Helm install the script reads the generated secret back from the `activiti-keycloak-client` secret in the preview namespace and writes it into the generated `.env`.

The immediate `local-install.sh` path does not patch service deployments; the subsequent acceptance-prerequisites step can patch them as described above. For local tooling and the acceptance tests, the token endpoint is `https://identity-<PREVIEW_NAME>.<GLOBAL_GATEWAY_DOMAIN>/auth/realms/<KEYCLOAK_REALM>/protocol/openid-connect/token` (the realm defaults to `activiti`).

## Image tags: local-values.local.yaml

By default the deployment uses the image tags pinned in `local-values.local.yaml` at the repository root (gitignored), so local deployments do not depend on PR-specific images that may not exist. The file overrides the tag for each service image:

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

A tracked `local-values.example.yaml` at the repository root shows the same format — copy it if you want to pin your own tags. If no override file exists, the script creates `local-values.local.yaml` by running `scripts/resolve-docker-images.sh`, which discovers the published image tags (so the exact tag values above change over time; the legacy `local-values.yaml` name is still supported). Pass `--no-local-images` to skip this file entirely and let the chart use its generated image versions; in that case the script generates a version of the form `0.0.1-<name>-SNAPSHOT` unless you pass `-v`.

## What the Makefile does

`make install` (invoked by the script) resolves the release version from the `VERSION` file, clones the `activiti-cloud-full-chart` repository, and then runs, inside `charts/activiti-cloud-full-example`:

```bash
helm dep up
helm upgrade ${PREVIEW_NAME} . \
  --install \
  --set global.application.name=default-app \
  --set global.keycloak.clientSecret=$(shell uuidgen) \
  --set global.gateway.http=false \
  --set global.gateway.domain=${GLOBAL_GATEWAY_DOMAIN} \
  --values ${MESSAGING_BROKER}-values.yaml \
  --values ${MESSAGING_PARTITIONED}-values.yaml \
  --values ${MESSAGING_DESTINATIONS}-values.yaml \
  --values ${LOCAL_VALUES_FILE} \
  $(foreach f,$(EXTRA_VALUES_FILES),--values $(f)) \
  --namespace ${PREVIEW_NAME} \
  --create-namespace \
  --atomic \
  --wait \
  --timeout $(or $(HELM_INSTALL_TIMEOUT),15m)
```

The three messaging values files select the broker type, the partitioning variant, and the destinations variant. The script also passes `scripts/ci/preview-values/pushed-counts.yaml` as an extra values file after the local image-override file, so it is the last `--values` file. The install script passes the repo's `local-values.local.yaml` (or the legacy `local-values.yaml`) as an absolute path; the Makefile only adds it when `LOCAL_VALUES_FILE` is set. `--atomic` rolls back automatically if the install fails; the default 15-minute timeout can be overridden with `HELM_INSTALL_TIMEOUT`.

## Local access

Once the deployment is ready, reach the stack over `localhost:8080` through the ingress controller.

### 1. Add `/etc/hosts` entries

The script appends these entries (or prints them if it cannot write to `/etc/hosts`):

```bash
echo "127.0.0.1 gateway-pr-my-env-rabbit-n-d.activiti.envalfresco.com" | sudo tee -a /etc/hosts
echo "127.0.0.1 identity-pr-my-env-rabbit-n-d.activiti.envalfresco.com" | sudo tee -a /etc/hosts
```

Replace `pr-my-env-rabbit-n-d` with your `PREVIEW_NAME` and `activiti` with your cluster name.

### 2. Start port forwarding

The Playwright suite starts port forwarding automatically. To do it manually:

```bash
kubectl port-forward -n traefik svc/traefik 8080:80
```

### 3. Call the API

The API is then available at `http://gateway-pr-my-env-rabbit-n-d.activiti.envalfresco.com:8080`. See [Your First Workflow](first-workflow.md) for the first API calls.

## Generated files

### local-values.local.yaml

- Created at the repository root if missing (gitignored); the legacy name `local-values.yaml` is still honored.
- Pins working image tags so local deployments are reliable.

### .env for Playwright tests

Written to `activiti-cloud-acceptance-tests-playwright/.env`:

| Variable | Value |
|----------|-------|
| `PREVIEW_NAME` | Generated namespace |
| `CLUSTER_NAME` | Target cluster |
| `CLUSTER_DOMAIN` | `envalfresco.com` |
| `LOCAL_PORT` | `8080` |
| `CI` / `GITHUB_ACTIONS` | `false` |
| `GATEWAY_PROTOCOL` | `http` (local port forwarding) |
| `GATEWAY_HOST` | `gateway-<PREVIEW_NAME>.<GLOBAL_GATEWAY_DOMAIN>:8080` |
| `GATEWAY_URL` | `http://gateway-<PREVIEW_NAME>.<GLOBAL_GATEWAY_DOMAIN>:8080` |
| `SSO_PROTOCOL` | `http` |
| `IDENTITY_HOST` | `identity-<PREVIEW_NAME>.<GLOBAL_GATEWAY_DOMAIN>:8080` |
| `SSO_HOST` | `https://identity-<PREVIEW_NAME>.<GLOBAL_GATEWAY_DOMAIN>/auth/realms/<KEYCLOAK_REALM>/protocol/openid-connect/token` |
| `REALM` / `KEYCLOAK_REALM` | `activiti` (or your `KEYCLOAK_REALM` override) |
| `KEYCLOAK_CLIENT_ID` | `activiti` (or your `KEYCLOAK_CLIENT_ID` override) |
| `KEYCLOAK_CLIENT_SECRET` | Your `KEYCLOAK_CLIENT_SECRET` value, or the secret read from the cluster's `activiti-keycloak-client` secret |
| `ACTIVITI_CLOUD_APPLICATION_NAME` | `default-app` |

The file ends with commented-out credential placeholders (`HRUSER_*`, `HRADMIN_*`, `TESTUSER_*`, `TESTADMIN_*`, and others). Uncomment and populate the `*_USERNAME` / `*_PASSWORD` entries the tests need — values can be copied from your root `.env` or another secure local source.

## Running acceptance tests

With the `/etc/hosts` entries in place, apply the cluster prerequisites once, then run the suite from the repository root (the Playwright runner starts port forwarding itself):

```bash
npm run cluster:prereqs   # or: npm run test:setup
npm test
```

## Environment variables

Variables you set:

| Variable | Purpose |
|----------|---------|
| `KEYCLOAK_CLIENT_SECRET` | Optional. If unset, the script reads the generated secret from the cluster's `activiti-keycloak-client` secret after install |
| `KEYCLOAK_REALM` / `KEYCLOAK_CLIENT_ID` | Written into the generated `.env` for the acceptance tests (default `activiti` / `activiti`); not passed as explicit Helm `--set` arguments, and the acceptance-prerequisites step can consume `KEYCLOAK_REALM` — see [Keycloak configuration](#keycloak-configuration) |
| `GITHUB_TOKEN` | Used by the Makefile to clone `activiti-cloud-full-chart` |
| `HELM_INSTALL_TIMEOUT` | Override the 15-minute Helm install timeout |

Variables generated by the script and passed to `make install`:

| Variable | Value |
|----------|-------|
| `PREVIEW_NAME` | `pr-{name}-{broker}-{partitioned}-{destinations}` |
| `CLUSTER_NAME` | Resolved cluster name |
| `GLOBAL_GATEWAY_DOMAIN` | `<CLUSTER_NAME>.envalfresco.com` |
| `GATEWAY_HOST` | `gateway-<PREVIEW_NAME>.<GLOBAL_GATEWAY_DOMAIN>` |
| `SSO_HOST` | `identity-<PREVIEW_NAME>.<GLOBAL_GATEWAY_DOMAIN>` |
| `VERSION` | Image tag from `local-values.local.yaml`, or `-v` value, or `0.0.1-<name>-SNAPSHOT` |
| `MESSAGING_BROKER` | `rabbitmq` or `kafka` |
| `MESSAGING_PARTITIONED` | `partitioned`, `non-partitioned`, or `prefix` |
| `MESSAGING_DESTINATIONS` | `default-destinations`, `override-destinations`, or `pdb` |
| `GATEWAY_PROTOCOL` / `SSO_PROTOCOL` | `https` (in-cluster domains) |
| `LOCAL_VALUES_FILE` | Absolute path to `local-values.local.yaml` (or legacy `local-values.yaml`), when used |
| `KUBECTL` | kubectl command used by the Makefile |

## Troubleshooting

### kubectl connection issues

```bash
kubectl config current-context
kubectl config get-contexts
./scripts/fix-kubectl-config.sh activiti
kubectl cluster-info
```

### Deployment issues

The deployment names follow the pattern `<namespace>-<service>`: `<ns>-runtime-bundle`, `<ns>-activiti-cloud-query`, `<ns>-activiti-cloud-connector`, and `<ns>-activiti-cloud-identity-adapter`.

```bash
kubectl get pods -n pr-my-env-rabbit-n-d
kubectl get services -n pr-my-env-rabbit-n-d
kubectl get ingress -n pr-my-env-rabbit-n-d
kubectl logs -n pr-my-env-rabbit-n-d deployment/pr-my-env-rabbit-n-d-runtime-bundle
```

### Keycloak secret rejected

The client secret is generated by Helm and stored in the `activiti-keycloak-client` secret in the preview namespace. Read it back and test it against the bundled Keycloak:

```bash
kubectl get secret activiti-keycloak-client -n pr-my-env-rabbit-n-d \
  -o jsonpath='{.data.clientSecret}' | base64 -d

curl -s -X POST "https://identity-pr-my-env-rabbit-n-d.activiti.envalfresco.com/auth/realms/activiti/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=activiti&client_secret=<secret>"
```

The response must contain an `access_token`. If the secret is missing, check that the Keycloak pod is running (`kubectl get pods -n <namespace> | grep -i keycloak`).

### Port forwarding issues

```bash
lsof -i :8080
pkill -f "kubectl port-forward"
curl -H "Host: gateway-pr-my-env-rabbit-n-d.activiti.envalfresco.com" http://localhost:8080/
```

## Cleanup

Remove the deployment and its namespace:

```bash
make delete PREVIEW_NAME=pr-my-env-rabbit-n-d
```

This runs `helm uninstall` followed by `kubectl delete namespace`. If you need to clean up more thoroughly:

```bash
kubectl delete namespace pr-my-env-rabbit-n-d
pkill -f "kubectl port-forward"
sudo nano /etc/hosts
```

Remove the two `127.0.0.1` entries for your gateway and identity hosts from `/etc/hosts`.
