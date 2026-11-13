# Assessment 3 project guide

This guide explains the checked-in project by file group, how a browser request
travels through it, and commands for checking each layer. It describes the
current Catalyst version of the repository. Commands marked **VM** run in the
Ubuntu SSH session; commands marked **Laptop PowerShell** run on your Windows
computer.

## 1. What the system does

The project is a small online shop on a single Catalyst VM running MicroK8s:

```text
Browser
  | HTTPS to public hostname
  v
ingress-nginx (host network, terminates TLS)
  | internal HTTP
  v
frontend Service (ClusterIP) -> frontend Pods
  |                             | \
  |                             |  \-> orders Service -> orders Pods -> Redis Service -> Redis Pod/PVC
  |                             |
  \-----------------------------> catalog Service -> catalog Pods

Prometheus scrapes application and Kubernetes metrics -> Grafana dashboards
Prometheus evaluates alert rules -> Alertmanager displays/routes notifications
```

Only the website is intended to be reached from outside. Application Services
are `ClusterIP`, which gives them stable cluster-internal names and routes
requests to ready Pods. Ingress provides the external HTTP/HTTPS entry point.
Prometheus, Grafana, Alertmanager, and the Kubernetes API are accessed through
port-forwarding and SSH tunnels, not public firewall ports.

## 2. Top-level files

- [README.md](./README.md) introduces the assessment, architecture, and reading
  order.
- [TASKS.md](./TASKS.md) maps assessment tasks to files and explains what is
  expected.
- [RUNBOOK.md](./RUNBOOK.md) gives the intended setup/deployment sequence and
  operational checks.
- [DEMO-VIDEO-SCRIPT.md](./DEMO-VIDEO-SCRIPT.md) is a narration/screen-cue
  guide for a project demo.
- `CloudA3.docx` and `CloudA3 (1).docx` are report copies. Check which is the
  current implementation report before submission; avoid submitting duplicate
  outdated copies.
- `ID72002_Assessment3_Brief.pdf` and
  `ID72002_Assessment3_MarkingRubric_S2_2026.pdf` are assessment reference
  documents, not normally student deliverables.
- [.gitignore](./.gitignore) excludes generated Terraform state, keys, local
  credential files, and build artifacts. Still inspect the final submission
  archive yourself.

## 3. Application code and containers

### Services

- [app/catalog/app.py](./app/catalog/app.py) owns the fixed product list. It
  serves `GET /products`, `GET /products/<id>`, and `/healthz`. The Prometheus
  Flask exporter supplies request counters and duration histograms. It does
  not depend on other services.
- [app/orders/app.py](./app/orders/app.py) validates orders, fetches product
  data from the catalog, caches product details in Redis for 30 seconds, and
  persists orders in Redis. It exposes `/orders`, `/config`, `/healthz`, and
  `/metrics`. Its business counters include catalog-cache hits/misses, orders
  placed, and orders rejected by reason.
- [app/frontend/app.py](./app/frontend/app.py) renders the website and calls
  catalog and orders using Kubernetes Service DNS names. It reads
  `FEATURE_ORDERING` at process startup and has custom counters for order
  submission outcomes and dependency failures.
- [app/frontend/templates/index.html](./app/frontend/templates/index.html)
  displays products, order history, service/Pod identity, environment/version,
  HTTPS status, feature-toggle state, and dependency error messages.

### Image build files

Each service folder contains a `Dockerfile`, `requirements.txt`, and
`.dockerignore`.

- The three Dockerfiles use `python:3.11-slim`, install pinned requirements,
  copy source, run as UID 10001, and launch Gunicorn with one worker and four
  threads. One worker avoids separate process-local Prometheus counters being
  served inconsistently; scale by adding Pods.
- The catalog dependencies are Flask, Gunicorn, and the Prometheus exporter.
- Orders additionally needs `requests` and `redis`.
- Frontend additionally needs `requests`.
- `.dockerignore` keeps Python cache files, virtual environments, and logs out
  of the Docker build context.
- `pip install --no-cache-dir` avoids retaining pip's download cache.

## 4. Terraform and bootstrap

Terraform is deliberately split into two root modules because the Kubernetes
provider cannot be configured until the VM and cluster exist.

### Catalyst infrastructure: `terraform/infra-catalyst/`

- `main.tf` creates a purpose-built OpenStack network/subnet/router, firewall
  rules, SSH keypair, VM, separate data volume, floating IP, and derived
  `sslip.io` hostname. Ingress permits SSH from the configured CIDR and ports
  80/443; monitoring and Kubernetes API ports are not opened. The variable's
  default SSH CIDR is `0.0.0.0/0`, so verify the actual Terraform input/state
  and set your public IP `/32` if that was the intended firewall restriction.
- `variables.tf` contains region, VM/flavour, network, disk, login, and SSH
  source inputs/defaults.
- `outputs.tf` exports stable names used by later steps: public IP, shop host,
  SSH command, and admin user, plus convenience outputs.
- `provider.tf` pins the OpenStack provider and reads credentials from the
  environment.
- `.terraform.lock.hcl` records provider dependency selections.
- `.terraform/` is downloaded provider/module data; it is generated locally.
- `clouds.yaml`, `k8s-key`, and Terraform state/backup are local operational
  files, not hand-in files. They can contain credentials or sensitive
  infrastructure information. Keep them out of source control and submission.
- The root `otago-polytechnic~...-openrc.sh` is a cloud credential file. Never
  include or display it in a recording or submission.

### Platform module: `terraform/platform/`

- `main.tf` installs cert-manager, kube-prometheus-stack, and ingress-nginx
  with Helm. It configures Prometheus retention/storage and monitor/rule
  discovery, Grafana persistence, and an ingress controller using host networking.
- `variables.tf` holds kubeconfig, sensitive Grafana password, and chart
  versions.
- `provider.tf` configures Kubernetes and Helm from the VM's local kubeconfig.
- `outputs.tf` prints suggested monitoring port-forward commands and next
  deployment steps. Service names can vary with Helm release/chart versions;
  verify the actual services with `kubectl -n monitoring get svc`.
- Its `.terraform.lock.hcl` and `.terraform/` have the same provider-lock and
  generated-cache roles described above.

### Shared bootstrap

- [terraform/shared/cloud-init.yaml](./terraform/shared/cloud-init.yaml)
  installs Docker and MicroK8s, finds and mounts the dedicated data disk at
  `/datadisk`, enables DNS/registry/storage/Helm, and writes kubeconfig for the
  admin user. It is shared across cloud providers.

## 5. Kubernetes manifests

These are applied in order by [scripts/deploy.sh](./scripts/deploy.sh).

- `00-namespace.yaml` creates the isolated `shop` namespace.
- `01-config.yaml` creates a ConfigMap of non-secret app settings and a
  placeholder Secret. **Reapplying it resets the Secret to the placeholder**;
  avoid doing that after setting the real demo value.
- `02-redis.yaml` creates the Redis PVC, single-replica Deployment, and
  ClusterIP Service. Redis append-only mode writes under `/data`, mounted from
  the claim.
- `03-catalog.yaml` creates the catalog Deployment and ClusterIP Service. It
  is the worked YAML pattern for the other app deployments.
- `04-orders.yaml` creates the orders Deployment and ClusterIP Service,
  injecting non-secret settings from the ConfigMap and `DB_PASSWORD` from the
  Secret.
- `05-frontend.yaml` creates the frontend Deployment and ClusterIP Service.
  The current checked-in image reference is `localhost:32000/frontend:v2`.
- The checked-in catalog and orders manifests still refer to v1 images. You
  reported changing the live catalog Deployment to v2 for the single-service
  rollout; that live change is not automatically written back into
  `03-catalog.yaml`. Reapplying the manifest can put it back on v1.
- `06-tls.yaml` creates a bootstrap self-signed issuer, a root CA Certificate,
  and a CA ClusterIssuer that signs the website certificate.
- `07-ingress.yaml` requests the hostname-specific TLS certificate and routes
  external HTTPS traffic to the frontend. `scripts/render.sh` replaces
  `__SHOP_HOST__` with the actual public hostname.

The app Deployments request/limit CPU and memory, run non-root, drop Linux
capabilities, and use `/healthz` probes. Readiness checks whether the process
can answer its own health endpoint, not whether every dependency is available;
this lets the frontend report partial failure instead of disappearing when a
backend is down.

## 6. Monitoring

- [monitoring/servicemonitors.yaml](./monitoring/servicemonitors.yaml) tells
  Prometheus Operator to scrape `/metrics` on the catalog, orders, and
  frontend Services. The `release: monitoring` label matches the Helm release.
- [monitoring/alerts.yaml](./monitoring/alerts.yaml) defines eight alerts in
  availability, performance, and application groups. Expressions determine
  when a condition is true; `for` requires it to remain true before firing;
  severity labels and annotations describe urgency and context.
- [monitoring/grafana-dashboard.json](./monitoring/grafana-dashboard.json) is
  the importable Grafana dashboard titled “Shop Platform - RED and USE”. Its
  panels show application rate, 5xx ratio, p50/p95/p99 duration, cache hit
  ratio, business outcomes, dependency failures, replicas, container CPU and
  memory, ingress rate, and node CPU/memory.
- [monitoring/README-dashboard.md](./monitoring/README-dashboard.md) explains
  panel requirements and how to import/export/check the dashboard.

## 7. Scripts and documentation

### Scripts (run from the VM repository root unless noted)

- `scripts/check-progress.sh [catalyst]` checks whether required files still
  contain skeleton markers. It does not assess correctness.
- `scripts/build-images.sh v1` builds and pushes all three services to the
  local MicroK8s registry. For a single-service rollout, build/push only that
  service manually instead.
- `scripts/render.sh <host>` fills the hostname placeholder in the ingress
  manifest.
- `scripts/deploy.sh <host> [tag]` checks prerequisites, builds/pushes images,
  renders/applies manifests, waits for certificates and workloads, and applies
  monitoring objects. Read it before use because it changes live resources.
- `scripts/verify.sh <host>` performs cluster, workload, storage, config,
  endpoint, TLS, monitoring, and HTTPS checks. A successful run ends with
  `failed: 0`.
- `scripts/generate-load.sh <host> [seconds] [browse|order|errors|mixed] [concurrency]`
  drives requests for dashboard/performance evidence. `errors` creates 4xx,
  not 5xx.
- `scripts/failure-drill.sh <host>` performs disruptive dependency and scaling
  exercises, restoring replicas between stages. Run only when prepared to
  monitor and restore the live deployment.
- `scripts/evidence.sh <host>` writes command outputs into `evidence/`. Do not
  run it without editing/reviewing first: its Secret check writes the actual
  `DB_PASSWORD` into an output file.

### Reference documents

- `docs/CLOUD-CONTRACT.md` explains what the provider-specific Terraform stage
  must create and the portability boundary.
- `docs/INGRESS-AND-TLS-PRIMER.md` introduces ingress and cert-manager.
- `docs/examples/EXAMPLE-ingress.yaml` is a temporary learning example, not
  the assessed production ingress; do not leave it deployed.
- `docs/TROUBLESHOOTING.md` has common infrastructure, image, TLS, and
  monitoring diagnostics.
- `docs/CRITICAL-EVALUATION-TEMPLATE.md` gives Task 8 questions and required
  measurements. It is a template, not itself the completed report.
- `ID72001-Task8-Critical-Evaluation-REVISED.docx` is a report draft created
  from the results reported so far. Review it and add/verify evidence before
  submitting.

## 8. End-to-end request flow

1. The browser resolves the public shop hostname to the floating IP and opens
   HTTPS on port 443.
2. The ingress-nginx controller selects the Ingress rule by hostname, presents
   the `shop-tls` certificate, terminates TLS, and forwards HTTP inside the
   cluster to the frontend Service.
3. The frontend Service selects a ready frontend Pod. The frontend calls
   `catalog:5000` to list products and `orders:5000` to list existing orders.
4. When a user submits an order, the frontend sends it to the orders Service.
5. Orders checks Redis for cached product data. On a cache miss, it calls the
   catalog Service, caches the product for 30 seconds, writes the order to
   Redis, and returns the result.
6. Prometheus discovers the ServiceMonitors and scrapes each app's `/metrics`
   plus platform exporters. Grafana queries Prometheus to draw panels.
7. Prometheus evaluates PrometheusRules; firing alerts are sent to
   Alertmanager.

## 9. Safe test commands

### Basic cluster and workload checks — VM

```bash
cd ~/assessment3
kubectl get nodes
kubectl -n shop get pods -o wide
kubectl -n shop get svc,endpoints,pvc
kubectl -n shop get deployments
kubectl -n shop get certificates,ingress
```

Expected: node Ready; application Pods Running/Ready; Services have endpoints;
Redis PVC Bound; `shop-tls` Ready; shop Ingress exists.

### Test the public shop — VM or a machine with access to the hostname

```bash
curl -k -I https://shop.202-49-240-4.sslip.io/
curl -I http://shop.202-49-240-4.sslip.io/
```

`-k` skips certificate trust validation; use it only to test reachability.
HTTP should redirect to HTTPS. For certificate validation use
`curl --cacert ca.crt https://shop.202-49-240-4.sslip.io/` when you have
exported the correct root CA certificate.

### Test application endpoints from inside the cluster — VM

```bash
kubectl -n shop exec deploy/catalog -- python -c \
 'import urllib.request; print(urllib.request.urlopen("http://127.0.0.1:5000/products").status)'
kubectl -n shop exec deploy/orders -- python -c \
 'import urllib.request; print(urllib.request.urlopen("http://127.0.0.1:5000/orders").read().decode())'
kubectl -n shop exec deploy/orders -- python -c \
 'import urllib.request; d=urllib.request.urlopen("http://127.0.0.1:5000/metrics").read().decode(); print("cache metric:", "order_catalog_cache_lookups_total" in d)'
```

Avoid printing `printenv DB_PASSWORD`, the Secret's YAML, or Terraform state.
The orders `/config` endpoint can demonstrate that a Secret is present without
revealing its value.

### Build/push one service and update only that Deployment — VM

Example: catalog v2.

```bash
docker build -t localhost:32000/catalog-service:v2 ./app/catalog
docker push localhost:32000/catalog-service:v2
kubectl -n shop get pods -o wide
kubectl -n shop set image deployment/catalog catalog=localhost:32000/catalog-service:v2
kubectl -n shop rollout status deployment/catalog
kubectl -n shop get pods -o wide
```

Capture the before/after Pod lists. Do not use `build-images.sh` for this
particular demonstration because it rebuilds all services.

### Run a normal dashboard load test — VM

```bash
cd ~/assessment3
bash scripts/generate-load.sh shop.202-49-240-4.sslip.io 600 mixed 8
```

Watch Grafana in the browser. `mixed` includes browsing and order submissions.
This script uses `curl -k` because the certificate is signed by a private CA.

### Port-forward monitoring safely — VM and Laptop PowerShell

On the VM, discover the service names:

```bash
kubectl -n monitoring get svc | grep -E 'grafana|prometheus|alertmanager'
```

Then start a port-forward in a separate VM terminal for each service, using
the exact names from that output. Typical examples:

```bash
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093
```

From Laptop PowerShell, create SSH tunnels (keep that terminal open):

```powershell
ssh -i "C:\Year3\assessment3\terraform\infra-catalyst\k8s-key" `
  -L 3000:localhost:3000 -L 9090:localhost:9090 -L 9093:localhost:9093 `
  ubuntu@202.49.240.4
```

Open Grafana at `http://localhost:3000`, Prometheus at
`http://localhost:9090/alerts`, and Alertmanager at `http://localhost:9093`.
These interfaces remain private to the SSH tunnel.

### Final automated check — VM

```bash
cd ~/assessment3
bash scripts/verify.sh shop.202-49-240-4.sslip.io
```

Aim for `failed: 0`. Fix failures before capturing the final screenshot.

## 10. Credential and submission safety

The workspace includes local cloud credentials, a private SSH key, Terraform
state, and `clouds.yaml`. They are operational files, not assessment
deliverables. Keep them private and exclude them from Git, ZIP files, screen
recordings, and screenshots. Do not use `scripts/evidence.sh` without removing
or redacting its command that writes `DB_PASSWORD` to a file.
