<div align="center">

# app-charts

**Helm charts and installer image for the *system under test* in AgentCert experiments.**

Where [`agent-charts`](../agent-charts) deploys the AI agent, this repository deploys
the **target application** that the agent monitors and remediates. It includes Sock Shop,
Bookinfo, and the OpenTelemetry Demo, with monitoring and MCP tooling configured by
their charts.

![Helm](https://img.shields.io/badge/Helm-v3.14-0F1689?style=flat-square&logo=helm)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29-326CE5?style=flat-square&logo=kubernetes)
![Sock Shop](https://img.shields.io/badge/Sock_Shop-microservices-9B5DE5?style=flat-square)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey?style=flat-square)

</div>

---

## Table of Contents

- [What's in here](#whats-in-here)
- [The `sock-shop` chart](#the-sock-shop-chart)
  - [Application services](#application-services)
  - [Observability stack](#observability-stack)
  - [MCP tooling for agents](#mcp-tooling-for-agents)
  - [Optional chaos experiments](#optional-chaos-experiments)
- [The `install-app` CLI image](#the-install-app-cli-image)
- [Installing](#installing)
- [`app-charts` vs `agent-charts`](#app-charts-vs-agent-charts)
- [Settings in the experiment builder](#settings-in-the-experiment-builder)
- [How it fits into AgentCert](#how-it-fits-into-agentcert)
- [License](#license)

---

## What's in here

```
app-charts/
├── charts/
│   ├── applications.chartserviceversion.yaml  # AppHub catalogue metadata
│   ├── bookinfo/                       # Istio Bookinfo, without a service mesh
│   ├── otel-demo/                      # OpenTelemetry Demo wrapper chart
│   └── sock-shop/                      # Sock Shop benchmark chart
│       ├── Chart.yaml
│       ├── values.yaml                  # Sock Shop defaults and feature toggles
│       └── templates/
│           ├── namespaces.yaml          # sock-shop, litmus, monitoring
│           ├── sock-shop/               # 13 Deployments + 13 Services
│           ├── monitoring/              # Prometheus, Grafana, kube-state-metrics
│           ├── mcptools/                # kubernetes-mcp-server, prometheus-mcp-server
│           ├── litmus/                  # chaos-exporter (optional)
│           └── chaos-experiments/       # catalogue-pod-delete, orders-pod-delete (optional)
│
├── install-app/                         # Go CLI + Docker image used by ChaosCenter
│   ├── main.go
│   ├── Dockerfile                       # alpine + helm 3.14 + kubectl 1.29, charts baked in
│   ├── Makefile                         # build / push / install / lint / test
│   ├── build-install-app.sh             # Builds this image via scripts/build-and-push.sh (--push / --kind-load)
│   ├── build-and-deploy-app-chart.sh    # Legacy wrapper: builds locally; --push publishes, --deploy loads Minikube
│   └── README.md                        # CLI reference
│
├── LICENSE
└── README.md
```

---

The [Bookinfo](charts/bookinfo/README.md) chart vendors Istio's sample services without
requiring a mesh. The [OpenTelemetry Demo](charts/otel-demo/README.md) chart wraps its
upstream OCI Helm dependency; run `helm dependency build charts/otel-demo` before a
direct Helm install. The installer image builds that dependency when packaging charts.

## The `sock-shop` chart

The Sock Shop Helm chart brings up the **benchmark world**: the target
microservices app, the metrics it exports, the dashboards that visualise them, and the
MCP servers that let an AI agent reason about all of the above. Each piece is gated by
an `enabled` flag in `values.yaml` — no separate env-specific values files.

### Application services

A bundled deploy of the Weaveworks **Sock Shop** demo across 13 services, each with a
ClusterIP Service except the NodePort `front-end`:

| Service | Image | Notes |
|---|---|---|
| `front-end` | `weaveworksdemos/front-end:0.3.12` | NodePort 30001 (80 → 8079) |
| `catalogue` | `weaveworksdemos/catalogue:0.3.5` | Go |
| `catalogue-db` | `weaveworksdemos/catalogue-db:0.3.0` | MySQL |
| `carts` | `weaveworksdemos/carts:0.4.8` | Java, `-Xmx384m`, 500m CPU |
| `carts-db` | `mongo` | Ephemeral storage 2 Gi limit |
| `orders` | `weaveworksdemos/orders:0.4.7` | Java, `-Xmx384m`, 500m CPU |
| `orders-db` | `mongo` | |
| `payment` | `weaveworksdemos/payment:0.4.3` | Go |
| `shipping` | `weaveworksdemos/shipping:0.4.8` | Java, `-Xmx384m`, 500m CPU |
| `user` | `weaveworksdemos/user:0.4.7` | Go |
| `user-db` | `weaveworksdemos/user-db:0.4.0` | |
| `queue-master` | `weaveworksdemos/queue-master:0.3.1` | 500m CPU |
| `rabbitmq` | `rabbitmq:3.6.8` | |

All deployed into the `sock-shop` namespace by default.

### Observability stack

Deployed into the `monitoring` namespace when `prometheus.enabled / grafana.enabled` are
on:

| Component | Image | Exposure |
|---|---|---|
| Prometheus | `prom/prometheus:v2.25.0` | NodePort `31090`, 360 h retention, kubelet proxy on |
| Grafana | `grafana/grafana:latest` | NodePort `31687`, pre-loaded Sock Shop dashboard ConfigMap |
| kube-state-metrics | `registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.13.0` | required for cluster-state queries |

The ACE platform chart installs the cluster-wide metrics-server; application charts
do not install a second instance.

### MCP tooling for agents

This is the **bridge between the target app and the agent under test**. Two MCP servers
expose typed tools the agent calls during a scan:

| Server | Image | Exposure | What it exposes |
|---|---|---|---|
| `kubernetes-mcp-server` | `quay.io/containers/kubernetes_mcp_server:v0.0.67` | ClusterIP `:8081` | Pod / Deployment / Service / Event / Log read tools |
| `prometheus-mcp-server` | `ghcr.io/pab1it0/prometheus-mcp-server:latest` | NodePort `31083` | PromQL query tools against the deployed Prometheus |

> Note: `values.yaml` documents that in some AgentCert deployments the MCP servers are
> wired into the `litmus-exp` namespace by the framework instead — controlled by
> [`AgentCert`](../AgentCert) at experiment-creation time, not here.

### Optional chaos experiments

`templates/chaos-experiments/` ships pre-built Litmus chaos engines for two surfaces:

- `catalogue-pod-delete` — recurring pod kill against the `catalogue` deployment.
- `orders-pod-delete` — same against `orders`.

Both expose `totalChaosDuration`, `chaosInterval`, and `force` via values. The
`chaos-exporter` (`litmuschaos/chaos-exporter:1.13.3`) can be enabled separately to
publish chaos-event metrics into Prometheus.

---

## The `install-app` CLI image

Charts in this repo are not consumed directly by AgentCert — the platform calls a
**baked-in Docker image** (`agentcert/agentcert-install-app`) that bundles the CLI **and
every chart under `charts/`** into a single artifact.

What it does, in order:

1. Parses flags: `--folder`, `--namespace`, `--release`, `--values`, `--set`, `--dry-run`,
   `--wait`, `--timeout`, `--kubeconfig`, `--context`.
2. Validates that `/charts/<folder>` is a real Helm chart.
3. Runs `helm upgrade --install` idempotently against the supplied context/kubeconfig.
4. Returns non-zero on rollout failure (uses `kubectl rollout status` instead of
   `helm --wait` to dodge Helm v3.14 rate-limiter quirks).

Build / push:

```bash
cd install-app

make build                       # → agentcert/agentcert-install-app:latest
make build-no-cache              # full rebuild
make push                        # push IMAGE_TAG (default latest) to the resolved registry
make build-push                  # build + push
make tag NEW_TAG=v1.0.0
make run                         # docker run … with kubeconfig mount
make install FOLDER=sock-shop NAMESPACE=sock-shop   # one-shot install
make list-charts                 # introspect what's baked into the image
make lint / make test
```

The Dockerfile is multi-stage — `golang:1.21` builder → `alpine:3.19` runtime with
`helm v3.14.0` + `kubectl v1.29.0` + non-root user (UID 1000). The whole `charts/` tree
is copied at build time into `/charts/`.

`build-install-app.sh` builds this image through the monorepo's
`scripts/build-and-push.sh`: locally by default, `--push` publishes, `--kind-load` loads KinD.

See [`install-app/README.md`](install-app/README.md) for the full flag reference, RBAC
requirements, and troubleshooting.

---

## Installing

### Via Helm directly (development)

```bash
helm upgrade --install sock-shop charts/sock-shop \
  --namespace sock-shop --create-namespace \
  -f charts/sock-shop/values.yaml \
  --set prometheus.enabled=true \
  --set grafana.enabled=true
```

UI: `http://<node>:30001` &nbsp;·&nbsp; Prometheus: `:31090` &nbsp;·&nbsp; Grafana: `:31687`.

### Via the installer image

```bash
docker run --rm \
  -v ~/.kube/config:/home/appuser/.kube/config:ro \
  agentcert/agentcert-install-app:latest \
  --folder sock-shop --namespace sock-shop --release sock-shop
```

### Via AgentCert ChaosCenter (production path)

1. In the UI, **AppHub → Add Hub** pointing at this repository.
2. ChaosCenter triggers the `install-app` container as part of the scenario's Argo
   workflow.
3. The chaos faults defined in [`chaos-charts`](../chaos-charts) are then run against
   the freshly-deployed app.

---

## `app-charts` vs `agent-charts`

| | `app-charts` *(this repo)* | [`agent-charts`](../agent-charts) |
|---|---|---|
| Deploys | Target applications (Sock Shop, Bookinfo, OpenTelemetry Demo) + observability + MCP tools | The AI agent under test |
| Namespace | The selected app namespace and `monitoring` | The selected agent namespace |
| Role in experiment | System under test | System doing the testing |
| Installer image | `agentcert/agentcert-install-app` | `agentcert/agentcert-install-agent` |

Both repos use the same install pattern (Go CLI + baked-in charts in an Alpine+Helm
container) so AgentCert's subscriber only needs to know one calling convention.

---

## Settings in the experiment builder

A chart can let users change some of its values from the AgentCert experiment
builder. When a user adds the application to an experiment, the builder shows a form
for those values, and the user's choices are applied when the step installs the
chart.

List the values in a top-level `configurations` block of the chart's
`values.yaml`. Each `key` must be a path that already exists in that file. The
value found there is the setting's default, and its YAML type is the type the
user's value is written back as, so a setting stored as `"60"` stays a string:

```yaml
bookInfo:
  productpage:
    replicas: 1
configurations:
  - key: bookInfo.productpage.replicas
    label: Productpage replicas
    description: Number of productpage pods.
    type: integer          # string | text | integer | number | boolean | select
    min: 1                 # integer / number only; also max
    group: Replicas        # optional heading
    advanced: false        # true: shown only under "Show advanced settings"
```

`required: true`, `options: [...]` (for `select`) and `pattern: "<regex>"` (for
`string` and `text`) are also supported. No template reads the block, so Helm
ignores it.

**How the values reach Helm.** The builder writes the chosen values onto the
install step as one argument, `-values-json=<JSON values document>`. The GraphQL
server checks it against the chart's `configurations` on every save and run, and
rejects any value the chart does not list. `install-app` writes the document to
a file and passes it to Helm after `-values` and before the `--set` values:
chart default < user setting < platform value.

**Rules the server enforces** (AgentCert `graphql/server/pkg/chartconfig`):

- A key must hold a single value (string, number or boolean), not a list or a map.
- Secrets (`agent.secret.*`, keys named like `PASSWORD`, `TOKEN`, `API_KEY`) cannot
  be listed: settings are stored in the experiment in plain text.
- The namespace is chosen in the builder itself; do not list the `namespaces.*` keys.
- Offer replica counts only for stateless services. The bundled databases and
  message brokers are single instances, so scaling them breaks the app.

**Check that a setting is actually used.** Declaring a value does not make a
template read it. Run this from the monorepo root after changing a chart:

```bash
scripts/validate-chart-configurations.py          # every chart in both hubs
scripts/validate-chart-configurations.py app-charts/charts/bookinfo
```

It renders the chart with each setting changed and fails if the rendered
manifests stay the same.

---

## How it fits into AgentCert

```
ChaosCenter → install-app  (this repo)  → Sock Shop + monitoring + MCP servers
            → install-agent (agent-charts) → flash-agent + sidecar
            → Argo workflow (chaos-charts) → pod-delete / network-loss / cpu-hog …
                                                       │
                                                       ▼
                                              Langfuse traces → certifier
```

| Component | Role |
|---|---|
| [`AgentCert`](../AgentCert) | Calls `install-app` to deploy the SUT |
| [`chaos-charts`](../chaos-charts) | Injects faults against this deployment |
| [`agent-charts`](../agent-charts) | Deploys the agent; agent's `MCP_URLS` points at the MCP servers deployed *here* |
| [`certifier`](../certifier) | Consumes the resulting traces |

---

## License

Apache 2.0 — see [LICENSE](LICENSE).
