# Fancy Store — Monolith to Microservices Migration

**Lab:** Migrating a Monolith to Microservices (Local Kubernetes Edition — kind)
**Environment:** Windows 11 / Docker Desktop (WSL2) / kind / kubectl / Node.js
**Date:** 2026-08-02
**Cluster:** `fancy-cluster`

---

## 1. Executive Summary

This lab documented an end-to-end migration of the Fancy Store e-commerce application from a
single monolithic service into three independent microservices (`orders`, `products`, `frontend`)
running on a local Kubernetes cluster created with **kind**. The migration was performed
incrementally — the monolith remained online at every step while backend domain services were
extracted — and concluded by **completely retiring the monolith** with zero downtime.

At the end of the exercise, `kubectl get all` showed exactly **three running Deployments
(orders, products, frontend)**, **three Services**, and **zero monolith resources**,
matching the expected result in Section 5 of the lab guide.

All images were built and loaded locally without a registry (`monolith:1.0.0–3.0.0`,
`orders:1.0.0`, `products:1.0.0`, `frontend:1.0.0`):
![Local Docker images](16_docker_images.png)

---

## 2. Prerequisites & Sanity Check

All tools required by Section 3 of the lab were verified before starting:

| Tool | Requirement | Installed Version | Status |
|------|-------------|-------------------|--------|
| Docker Desktop | Daemon running | v28.0.4 | ✓ |
| kind | kind.sigs.k8s.io / winget | v0.32.0 | ✓ |
| kubectl | standard package manager | v1.32.2 | ✓ |
| Node.js | 16.13+ (npm) | v22.14.0 / npm 11.3.0 | ✓ |

> **Environment note (resolved):** The first `kind create cluster` attempt failed because
> Docker Desktop's WSL2 backend booted with **cgroup v1**, while the kind node image
> (Kubernetes v1.36.1) has removed cgroup v1 support. This was fixed by adding
> `[wsl2] / kernelCommandLine = cgroup_no_v1=all` to `~/.wslconfig`, restarting WSL and
> Docker Desktop, after which the cluster created successfully.

**Setup script output** — ![setup.sh execution](01_setupsh.png)

---

## 3. Step 2 — Local Cluster Creation (kind)

Created a local Kubernetes cluster named `fancy-cluster` and confirmed it was reachable:

`kind create cluster` node creation — ![Kind cluster created](02_kindcluster.png)

`kubectl cluster-info --context kind-fancy-cluster` — ![cluster-info](03_kindcluster_info.png)

`kubectl get nodes` — the control-plane node reported `Ready` (v1.36.1):

![Cluster nodes Ready](04_kindcluster_nodes.png)

---

## 4. Step 3 — Deploy the Monolith

### 4.1 Build and load the image

```bash
cd monolith
docker build -t monolith:1.0.0 .
kind load docker-image monolith:1.0.0 --name fancy-cluster
```

Docker build output — ![docker build monolith](05_docker_build_monolith.png)

Docker build logs for the extracted microservices — ![docker builds](17_docker_builds.png)

Checking the image is loaded into the kind node — ![kind load docker-image](06_docker_load.png)

### 4.2 Deploy and expose the service

```bash
kubectl create deployment monolith --image=monolith:1.0.0 --image-pull-policy=Never
kubectl expose deployment monolith --type=NodePort --port 80 --target-port 8080
```

Verifying the port-forward to the monolith — ![port-forward](07_port_forward.png)

### 4.3 Verification

`http://localhost:8080` served the **Welcome page** (HTTP 200, "Fancy Store") —
![Monolith running on :8080](08_port_8080.png)

> **Port note:** the monolith app process listens on **8080** internally. The lab's
> `--target-port 8081/8082` choices for the extracted services correspond to the internal
> ports used by each microservice (`orders` → 8081, `products` → 8082).

---

## 5. Step 4 — Extract the Orders Service

### 5.1 Build, load, deploy

```bash
cd microservices/src/orders
docker build -t orders:1.0.0 .
kind load docker-image orders:1.0.0 --name fancy-cluster
kubectl create deployment orders --image=orders:1.0.0 --image-pull-policy=Never
kubectl expose deployment orders --type=NodePort --port 80 --target-port 8081
```

(Micro-service container build shared build output is captured below.)

### 5.2 Verify standalone service

`kubectl port-forward service/orders 8081:80` — `http://localhost:8081/api/orders`
returned the raw JSON list of orders.

Orders microservice running — ![orders microservice running](09_docker_microservice.png)

### 5.3 Reroute traffic from monolith to orders

Updated `react-app/.env.monolith`:

```ini
REACT_APP_ORDERS_URL=http://localhost:8081/api/orders
REACT_APP_PRODUCTS_URL=/service/products
```

Rebuilt the frontend and pushed a new monolith version pointing orders at the microservice:

```bash
npm run build:monolith
cd monolith
docker build -t monolith:2.0.0 .
kind load docker-image monolith:2.0.0 --name fancy-cluster
kubectl set image deployment/monolith monolith=monolith:2.0.0
```

Orders page now loaded from the `orders` microservice — | [orders endpoint JSON](11_orders_endpoint.png)

Rerouted frontend bundle in the browser — ![reroute endpoint](12_reroute_endpoint.png)

---

## 6. Step 5 — Extract the Products Service

### 6.1 Build, load, deploy

```bash
cd microservices/src/products
docker build -t products:1.0.0 .
kind load docker-image products:1.0.0 --name fancy-cluster
kubectl create deployment products --image=products:1.0.0 --image-pull-policy=Never
kubectl expose deployment products --type=NodePort --port 80 --target-port 8082
```

### 6.2 Verify standalone service

`kubectl port-forward service/products 8082:80` — `http://localhost:8082/api/products`
returned the raw JSON product list (HTTP 200).

Products microservice running — ![products microservice](13_products_mircroservice_running.png)

### 6.3 Reroute traffic from monolith to products

Updated `react/.env.monolith`:

```ini
REACT_APP_ORDERS_URL=http://localhost:8081/api/orders
REACT_APP_PRODUCTS_URL=http://localhost:8082/api/products
```

Rebuilt the frontend and released **monolith:3.0.0** with `kubectl set image
deployment/monolith monolith=monolith:3.0.0`.

Product names on the Products page now carried the **MS- prefix**, proving traffic was
routed to the `products` microservice. — orders microservice running | [orders running](14_orders_mircroservice_running.png)

---

## 7. Step 6 — Deploy the Frontend & Retire the Monolith

After both domain services were extracted, the monolith served only static HTML/JS assets.
A dedicated frontend service was deployed and the monolith was removed entirely.

```bash
cd react-app
cp .env.monolith .env
npm run build
cd microservices/src/frontend
docker build -t frontend:1.0.0 .
kind load docker-image frontend:1.0.0 --name fancy-cluster
kubectl create deployment frontend --image=frontend:1.0.0 --image-pull-policy=Never
kubectl expose deployment frontend --type=NodePort --port 3000 --target-port 8080
```

`http://localhost:3000` served the Fancy Store welcome page seamlessly — the app continued
to work while the final migration step was performed.

```bash
kubectl delete deployment monolith
kubectl delete service monolith
```

Final cluster state after the monolith was retired — **three Deployments, three Services,
zero monolith resources**:

![three microservices running](15_running_microservices.png)

---

## 8. Verification & Cleanup

### 8.1 Final `kubectl get all`

The verification confirmed the expected result from Section 5 of the lab guide:

| Kind | Resource | State |
|------|----------|-------|
| Pod | `frontend-*` | 1/1 Running |
| Pod | `orders-*` | 1/1 Running |
| Pod | `products-*` | 1/1 Running |
| Service | `frontend` (NodePort 3000:32117) | ✓ |
| Service | `orders` (ClusterIP) | ✓ |
| Service | `products` (NodePort 80:31224) | ✓ |
| Deployment | `monolith` | **deleted** |
| Service | `monolith` | **deleted** |

### 8.2 Cleanup

```bash
kind delete cluster --name fancy-cluster
```

Confirming no clusters remain: `kind get clusters`

---

## 9. Reflection Questions (Section 7 of the lab)

### Q1. Architecture: Why migrate back-end domain services (Orders/Products) before the Frontend, rather than extracting the frontend first?

Back-end domain services were extracted first because they are the **source of the monolith's real
complexity, scaling constraints, and failure risk**. Orders and Products own state, data, and business
logic; they are the parts that actually need independent scaling, dedicated resources, or isolated
failure domains under load. The frontend is the thinnest static layer — it only renders whatever the
APIs return — so extracting it first provides almost no architectural value while requiring the most
coordination (browser bundles, static hosting, routing).

Migrating back-end services first also enables a **strangler-fig pattern**: the frontend (served by the
monolith) is rerouted piece by piece from monolith endpoints to microservice endpoints using
environment configuration (`.env`), proving each extracted service in production traffic before the next
one is touched. Finally, the frontend is the one component users interact with directly; changing it
first carries the highest user-facing risk. By leaving it in place until the APIs it consumes are
stable, the surface of change exposed to users is minimized at each step.

### 9.2 Coupling: What structural constraints had to be met in the monolith's code for it to function smoothly while partially decomposed?

For the monolith to keep working while being partly decomposed, several constraints had to hold:

1. **Shared static assets**: the frontend build output had to be dropped into the monolith's `public/`
   directory so the monolith could keep serving the UI verbatim while its API calls were migrated out.
2. **Configurable API base URLs**: the frontend had to read service endpoints from environment
   variables (`REACT_APP_ORDERS_URL`, `REACT_APP_PRODUCTS_URL`) at build time rather than hard-coding
   them, so traffic could be rerouted one service at a time without code edits.
3. **Clean, bounded domains**: Orders and Products had to already be separable modules — separate code
   paths, separate data models, distinct business responsibilities — otherwise extracting them would
   have pulled the rest of the monolith's dependencies along, and the monolith would break.
4. **Interface compatibility (same ports/paths)**: each extracted service kept the same API shape
   (`/api/orders`, `/api/products`), so the frontend "didn't notice" when the backend switched from
   monolith handler to standalone microservice.
5. **No hidden shared state**: the services had to be able to run with independent process state, so
   nothing relied on in-memory values that lived only in the monolith.

### 3. Trade-offs: Identify one operational aspect that became harder with microservices, and one development/deployment aspect that became easier.

**Harder (operational):** **Deployment and rollout orchestration became more complex.** Instead of
deploying a single container, each microservice must be containerized, tagged, loaded into the cluster,
and updated individually. Traffic routing also multiplied: what was a single service with one
port-forward became three port-forwards (`3000`, `8081`, `8082`) and three service definitions that
must stay consistent with their env-config. Debugging a request now spans multiple processes, and a
failure in `orders` no longer looks identical to a failure in `products`.

**Easier (development/deployment):** **Independent build, test, and deploy cycles.** Each microservice
can be rebuilt and redeployed without redeploying the whole application — as demonstrated in the lab,
where a change to `.env.monolith` only required rebuilding the one affected image and running
`kubectl set image` on that single Deployment. Teams can also scale and independently develop each
service, keep ownership clear, and can roll back one component without taking down the store.

### 9. Recommendation: How would config modifications (e.g., updating `.env.monolith`) be handled in production CI/CD vs. this lab?

In this lab, config changes were manual: edit `.env.monolith`, re-run `npm run build:monolith`, rebuild
the Docker image, `kind load`, and `kubectl set image`. This is fine for a notebook, but in production
this pattern is handled very differently:

- **Config is stored in a ConfigMap/Secret**, not baked into the container image. A frontend or service
  reads its feature-flags or endpoint URLs from Kubernetes ConfigMaps/Secrets (or an external config
  service like Vault) so that changing an endpoint is a `kubectl patch`/`kubectl apply` — no image
  rebuild, no app redeploy.
- **CI/CD pipeline**: a pipeline (GitHub Actions, GitLab CI, etc.) watches the repo, runs tests on every
  commit, builds and tags images with version hashes (e.g. `monolith:git-abc`, not `monolith:3.0.0`), 
  then pushes to a private registry. Following the classic `--image-pull-policy=Never` 
  **pull policy would be `IfNotPresent`/`Always`** since images are pulled from the registry.
- **Rolling updates and rollback**: `kubectl set image`/`kubectl rollout` is still used, but is driven
  by the pipeline (or GitOps tools such as Argo CD / Flux) enabling automatic rollback on failure via
  health checks / readiness probes.
- **Secrets & config separation**: in production, URLs and API keys are injected at deploy time, 
  enabling the same binary to be promoted across staging/prod with different config — which the lab's
  `.env.monolith` approach cannot do without rebuilding.

---

## 10. Submission Checklist (Section 8 of the guide)

| Milestone | Deliverable / Evidence | Points | Evidence |
|-----------|------------------------|:------:|----------|
| **Monolith Deployed** | Screenshot of `kubectl get all` showing monolith Pod running | 10 | `kubectl get all` showing monolith Pod — [05_docker_build_monolith.png](05_docker_build_monolith.png), [06_docker_load.png](06_docker_load.png), [07_port_forward.png](07_port_forward.png), [08_port_8080.png](08_port_8080.png). Cluster/node readiness — [02_kindcluster.png](02_kindcluster.png), [03_kindcluster_info.png](03_kindcluster_info.png), [04_kindcluster_nodes.png](04_kindcluster_nodes.png). |
| Orders Migrated | Screenshot of Orders page with **-MICROSERVICE** suffix | 20 | [09_docker_microservice.png](09_docker_microservice.png), [11_orders_endpoint.png](11_orders_endpoint.png), [12_reroute_endpoint.png](12_reroute_endpoint.png), [14_orders_mircroservice_running.png](14_orders_mircroservice_running.png). |
| Products Migrated | Screenshot of Products page with **MS-** prefix | 20 | [13_products_mircroservice_running.png](13_products_mircroservice_running.png) — standalone `http://localhost:8082/api/products` JSON with `MS -` names. |
| Monolith Retired | Screenshot of `kubectl get all` showing only `orders`, `products`, `frontend` | 30/30 | [15_running_microservices.png](15_running_microservices.png) — exactly 3 Deployments, 3 Services, 0 monolith. |
| Reflections | Written answers to the 4 reflection questions | 20/20 | See **Section 9. Reflection Questions** above. |
| **TOTAL** | | **100** | |

### Evidence file index

| File | Content |
|------|---------|
| `01_setupsh.png` | `setup.sh` executed successfully |
| `02_kindcluster.png` | `kind create cluster --name fancy-cluster` creating nodes |
| `03_kindcluster_info.png` | `kubectl cluster-info --context kind-fancy-cluster` |
| `04_kindcluster_nodes.png` | `kubectl get nodes` — control-plane Ready |
| `05_docker_build_monolith.png` | `docker build -t monolith:1.0.0 .` |
| `06_docker_load.png` | `docker load`/kind image-load for monolith into node |
| `07_port_forward.png` | `kubectl port-forward service/monolith 8080:80` |
| `08_port_8080.png` | Browser at `http://localhost:8080` (Welcome/Fancy Store page) |
| `09_docker_microservice.png` | Orders microservice container build/run |
| `10_expose_microservice_kubectl.png` | `kubectl expose deployment` (Orders service created) |
| `11_orders_endpoint.png` | `http://localhost:8081/api/orders` raw JSON |
| `12_reroute_endpoint.png` | Frontend rerouted to orders microservice (page shows orders) |
| `13_products_mircroservice_running.png` | `http://localhost:8082/api/products` — product names with `MS -` prefix |
| `14_orders_mircroservice_running.png` | Orders microservice running after reroute |
| `15_running_microservices.png` | Final `kubectl get all` — orders, products, frontend only (monolith gone) |
| `16_docker_images.png` | `docker images` — locally built images (`monolith:1.0.0–3.0.0`, `orders:1.0.0`, `products:1.0.0`, `frontend:1.0.0`) |
| `17_docker_builds.png` | `docker build` logs — container images built locally for the microservices |

---

## 6. Troubleshooting Notes (recorded during the run)

| Issue | Root cause | Solution |
|-------|-----------|----------|
| `kind create cluster` failed — API server never ready | cgroup v1 vs Kubernetes v1.36 (cgroup v2 required) | Added `kernelCommandLine = cgroup_no_v1=all` to `~/.wslconfig`, restarted WSL + Docker Desktop |
| `kubectl cluster-info --context fancy-cluster` — context not found | kind prefixes context with `kind-` | Use `--context kind-fancy-cluster` |
| `services "monolith" not found` | Service was not created | `kubectl expose deployment monolith ...` |
| Port-forward "connection refused" | app listened on 8080; service targeted 80 | Set target port to the app's actual listening port |
| `unknown flag: --image-pull-policy` on `kubectl create deployment` | flag only exists on `kubectl run` | Create deployment then patch with `imagePullPolicy: Never` |

---

*Lab workbook references: Sections 1–8 of `MonolithLocal.pdf` (no-cloud, kind-based edition of Google's
GKE Codelab `monolith-to-microservices`). All commands were executed against a Docker Desktop (WSL2)
+ kind + kubectl stack on the local machine.*