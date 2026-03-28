# Istio — Complete Guide: Theory & Practice

> A step-by-step guide to understanding and deploying Istio as a Service Mesh on Kubernetes — from core concepts to a fully working observability stack.

---

## Table of Contents

1. [What is a Service Mesh?](#1-what-is-a-service-mesh)
2. [Why Do You Need a Service Mesh?](#2-why-do-you-need-a-service-mesh)
3. [Service Mesh vs Kubernetes Service](#3-service-mesh-vs-kubernetes-service)
4. [Service Mesh vs Ingress Controller](#4-service-mesh-vs-ingress-controller)
5. [How Istio Works](#5-how-istio-works)
6. [Istio Architecture](#6-istio-architecture)
7. [Key Concepts](#7-key-concepts)
8. [Prerequisites](#8-prerequisites)
9. [Installing Istio](#9-installing-istio)
10. [Enabling Sidecar Injection](#10-enabling-sidecar-injection)
11. [Deploying the Bookinfo Sample Application](#11-deploying-the-bookinfo-sample-application)
12. [Installing Observability Addons](#12-installing-observability-addons)
13. [Accessing the Kiali Dashboard](#13-accessing-the-kiali-dashboard)
14. [Generating Traffic](#14-generating-traffic)
15. [Verifying the Setup](#15-verifying-the-setup)
16. [Canary Deployment with Virtual Services & Destination Rules](#16-canary-deployment-with-virtual-services--destination-rules)
17. [Enforcing Strict mTLS](#17-enforcing-strict-mtls)
18. [Troubleshooting](#18-troubleshooting)
19. [Key Takeaways](#19-key-takeaways)

---

## 1. What is a Service Mesh?

A **Service Mesh** is a dedicated infrastructure layer that manages how services communicate with each other **inside** a Kubernetes cluster. It handles traffic management, security, and observability entirely on its own — meaning your application code never needs to change.

```
Without Service Mesh                With Service Mesh
────────────────────                ─────────────────
Service A ──→ Service B             Service A ──→ [Envoy] ──→ [Envoy] ──→ Service B
  (no visibility,                              ↑                  ↑
   no encryption,                           encrypts           observes
   no control)                              controls           retries
```

The most widely used service mesh is **Istio**.

> **East-West traffic** = Communication between services **inside** the cluster
> **North-South traffic** = User requests coming **into** or going **out of** the cluster

---

## 2. Why Do You Need a Service Mesh?

As your application grows into many microservices, managing how they all communicate becomes increasingly complex. A Service Mesh solves this by providing:

| Capability | What It Does |
|---|---|
| **Traffic Management** | Control routing, load balancing, retries, and circuit breaking |
| **Security** | Encrypt all traffic between services using mTLS |
| **Observability** | See metrics, traces, and logs for every request |
| **Reliability** | Automatic retries, timeouts, and circuit breaking |

All of this happens **without touching your application code**.

---

## 3. Service Mesh vs Kubernetes Service

A Kubernetes `Service` (defined in `service.yml`) is a basic building block that simply exposes and routes traffic to pods. A Service Mesh is an advanced optional layer built **on top** of it.

```
Kubernetes Service (service.yml)         Service Mesh (Istio)
────────────────────────────────         ───────────────────
Exposes pods inside the cluster          Manages HOW services talk to each other
Basic load balancing                     Advanced traffic control
No encryption                            mTLS encryption between services
No observability                         Full metrics, tracing, logging
Always required                          Added when architecture grows complex
```

> You always need `service.yml` — you only add a Service Mesh when your architecture grows complex enough to need it.

---

## 4. Service Mesh vs Ingress Controller

| Feature | Ingress Controller | Service Mesh |
|---|---|---|
| Traffic Direction | External → Internal (North-South) | Internal → Internal (East-West) |
| Purpose | Manages traffic at the cluster door | Manages traffic inside the cluster |
| Encryption | SSL termination | mTLS between services |
| Features | HTTP/HTTPS routing | Circuit breaking, observability, retries |

Simply put — **Ingress manages the front door, Service Mesh manages the hallways inside.**

---

## 5. How Istio Works

When a pod is deployed into a namespace labelled for Istio injection, Istio **automatically injects a second container** called a **Sidecar** alongside your application container inside the same pod. This sidecar is an **Envoy Proxy**.

```
Pod (without Istio)          Pod (with Istio)
───────────────────          ────────────────
┌─────────────────┐          ┌──────────────────────────────┐
│   your-app      │          │  your-app   │  istio-proxy   │
│   container     │          │  container  │  (Envoy)       │
└─────────────────┘          └──────────────────────────────┘
                                              ↑
                                        auto-injected sidecar
```

Since every single request passes through the Envoy sidecar, Istio can:

```
Encrypt it      ──→  mTLS security between services
Observe it      ──→  metrics, tracing, logging
Control it      ──→  retries, timeouts, routing rules
Authenticate it ──→  is this service trusted?
```

> The Envoy Proxy sidecar is Istio's secret weapon — it intercepts all inbound and outbound traffic, giving Istio **complete visibility and control** without your application ever knowing it is there.

### How Sidecar Injection Works — Admission Controllers

Istio uses a **Mutating Admission Controller** inside the Kubernetes API Server to automatically inject the sidecar.

```
kubectl apply deployment.yaml
        ↓
API Server receives request
        ↓
Mutating Admission Controller intercepts it
        ↓
Checks if namespace has label: istio-injection=enabled
        ↓
If YES → Automatically adds Envoy sidecar container to the pod spec
        ↓
Modified pod spec stored in etcd
        ↓
Pod runs with 2 containers (your app + Envoy sidecar)
```

There are two types of Admission Controllers:

- **Mutating** — modifies the request before it is stored (e.g. adds sidecar container)
- **Validating** — validates the request and rejects it if it violates policies

### Sidecar Injection vs Sidecar Behaviour — What Istio Does vs What You Configure

This is an important distinction that many beginners miss. The sidecar injection is fully automatic, but **what the sidecar does** is driven by the Istio configuration resources you define.

**Istio handles automatically (no action needed from you):**
```
✅ Injecting the Envoy sidecar into every pod
✅ Basic traffic proxying between services
✅ Default mTLS encryption (permissive mode)
✅ Basic metrics and telemetry collection
✅ Keeping sidecar config in sync via istiod
```

**You configure by creating Istio resources:**
```
kubectl apply -f virtual-service.yaml       ──→  HOW traffic is routed
kubectl apply -f destination-rule.yaml      ──→  HOW traffic behaves at destination
kubectl apply -f peer-authentication.yaml   ──→  WHICH security policies to enforce
```

Think of it like this:

```
Sidecar = a fully trained employee hired by Istio
          ready to work from day one

VirtualService       = the routing instructions you give them
DestinationRule      = the policies they must follow
PeerAuthentication   = the security rules they enforce
```

**Division of responsibility:**

| What | Who Does It |
|---|---|
| Injecting the sidecar | Istio does automatically ✅ |
| Basic proxying and encryption | Istio handles by default ✅ |
| Traffic routing rules | You define via `VirtualService` |
| Load balancing policies | You define via `DestinationRule` |
| Security policies (strict mTLS) | You define via `PeerAuthentication` |
| Circuit breaking thresholds | You define via `DestinationRule` |

> **Simply put** — Istio installs and runs the sidecar as a complete package. But the sidecar's behaviour — how it routes, secures, and controls traffic — is driven by the Istio configuration resources you apply to the cluster. The sidecar listens to whatever rules you set, and if you set none, it operates with sensible defaults.

---

## 6. Istio Architecture

Istio has two main planes:

```
┌──────────────────────────────────────────────────┐
│                  CONTROL PLANE                   │
│                                                  │
│   ┌──────────────────────────────────────────┐   │
│   │                 istiod                   │   │
│   │  - Manages all sidecar configurations    │   │
│   │  - Issues certificates (mTLS)            │   │
│   │  - Pushes routing rules to sidecars      │   │
│   └──────────────────────────────────────────┘   │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│                   DATA PLANE                     │
│                                                  │
│   Pod A                      Pod B               │
│   ┌────────────────┐         ┌────────────────┐  │
│   │ app │  envoy   │ ──────► │ app │  envoy   │  │
│   └────────────────┘         └────────────────┘  │
│        sidecars intercept all traffic            │
└──────────────────────────────────────────────────┘
```

### What Gets Installed in `istio-system`

When you install Istio, the following resources are created in the `istio-system` namespace:

| Resource | Type | Purpose |
|---|---|---|
| `istiod` | Pod / Deployment | The brain — control plane, manages all sidecar configs and certificates |
| `istio-ingressgateway` | Pod / LoadBalancer Service | Front door — handles all traffic **coming into** the cluster |
| `istio-egressgateway` | Pod / ClusterIP Service | Back door — controls all traffic **leaving** the cluster |
| ReplicaSets | ReplicaSet | Maintains the desired number of running pods per namespace |

> **Important:** ReplicaSets are **namespace-scoped** — they can only manage pods within their own namespace.

---

## 7. Key Concepts

### Virtual Services
A Virtual Service defines **where** incoming traffic should go. It acts like a smart traffic controller that routes requests to different versions of a service based on rules you define.

```yaml
# Example: Send 90% to v1, 10% to v2 (Canary Deployment)
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
spec:
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 90
    - destination:
        host: reviews
        subset: v2
      weight: 10
```

### Destination Rules
While Virtual Services control **where** traffic goes, Destination Rules control **how** that traffic behaves once it arrives.

```yaml
# Example: Define subsets (versions) and load balancing
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
spec:
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

> Virtual Services and Destination Rules always **work together as a pair**.

### mTLS (Mutual TLS)
Mutual TLS ensures all communication between services is **encrypted and mutually authenticated**.

```
Normal TLS                    Mutual TLS (mTLS)
──────────                    ─────────────────
Client ──→ Server             Client ◄──► Server
Server proves identity ✅     BOTH prove identity ✅
                              No unauthorized service
                              can intercept traffic ✅
```

### Circuit Breaking
Circuit breaking prevents one failing service from bringing down your entire application.

```
Service exceeds error threshold
        ↓
Circuit breaker OPENS
        ↓
Traffic to failing service STOPPED
        ↓
Rest of application stays healthy
        ↓
Circuit breaker checks if service recovers
        ↓
Traffic RESUMES when healthy ✅
```

### Gateways
A Gateway is the entry and exit point for traffic coming into or leaving the service mesh.

```
External Traffic
        ↓
Gateway (entry point)
        ↓
Virtual Service (routes to correct service)
        ↓
Service inside the mesh ✅
```

---

## 8. Prerequisites

Before installing Istio, ensure you have the following:

- A running Kubernetes cluster (this guide uses **Minikube**)
- `kubectl` installed and configured
- Minikube running:

```bash
minikube start

# Verify cluster is running
kubectl cluster-info
minikube status
```

---

## 9. Installing Istio

### Step 1 — Download Istio

The Istio package is downloaded to your **local machine**. It contains the `istioctl` CLI tool which is used to install and manage Istio on your cluster.

```bash
# Download and extract the latest Istio release
curl -L https://istio.io/downloadIstio | sh -

# Move into the Istio directory (replace with your version)
cd istio-1.29.1
```

The package contains:
```
istio-1.29.1/
├── bin/          ← istioctl CLI binary (runs on your local machine)
├── manifests/    ← Kubernetes YAML files (applied to your cluster)
├── samples/      ← sample applications and addon configs
└── tools/
```

### Step 2 — Add istioctl to your PATH

```bash
export PATH=$PWD/bin:$PATH

# Verify istioctl is available
istioctl version
```

To make this permanent, add it to your shell profile:

```bash
echo 'export PATH="$HOME/istio-1.29.1/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Step 3 — Install Istio on your Kubernetes cluster

```bash
# Install using the demo profile (includes Ingress and Egress Gateways)
istioctl install --set profile=demo -y
```

> The `demo` profile includes the full Istio control plane with Ingress and Egress Gateways.
> If you only want the control plane without gateways (lightweight setup), use:
> `istioctl install -f samples/bookinfo/demo-profile-no-gateways.yaml -y`

| Component | `--set profile=demo` | `demo-profile-no-gateways.yaml` |
|---|---|---|
| Istiod | ✅ | ✅ |
| Ingress Gateway | ✅ | ❌ |
| Egress Gateway | ✅ | ❌ |

### Step 4 — Verify the installation

```bash
# Check all Istio pods are running in istio-system namespace
kubectl get pods -n istio-system

# Expected output:
# istio-egressgateway-xxx    1/1   Running
# istio-ingressgateway-xxx   1/1   Running
# istiod-xxx                 1/1   Running

# Verify via istioctl
istioctl verify-install
```

---

## 10. Enabling Sidecar Injection

Istio does **not** automatically inject sidecars into every namespace. You must label the namespace where your application lives to enable automatic injection.

```bash
# For the default namespace
kubectl label namespace default istio-injection=enabled

# For a custom namespace (e.g. prod)
kubectl create namespace prod
kubectl label namespace prod istio-injection=enabled

# Verify the label was applied
kubectl describe namespace default
```

Output confirms:
```
Name:    default
Labels:  istio-injection=enabled   ← confirmed
```

> The label tells Istio's Mutating Admission Controller: *"Inject an Envoy sidecar into every new pod deployed in this namespace."*

---

## 11. Deploying the Bookinfo Sample Application

The Bookinfo application is a sample microservices app provided by Istio to demonstrate its features.

```bash
# Deploy the application
kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml

# Watch pods come up
kubectl get pods -w
```

Once running, you will see `2/2` in the READY column — confirming **two containers per pod** (your app + Envoy sidecar):

```
NAME                              READY   STATUS
details-v1-xxx                    2/2     Running   ← app + sidecar ✅
productpage-v1-xxx                2/2     Running   ← app + sidecar ✅
ratings-v1-xxx                    2/2     Running   ← app + sidecar ✅
reviews-v1-xxx                    2/2     Running   ← app + sidecar ✅
reviews-v2-xxx                    2/2     Running   ← app + sidecar ✅
reviews-v3-xxx                    2/2     Running   ← app + sidecar ✅
```

### Inspecting the Sidecar

```bash
# Describe a pod to see both containers
kubectl describe pod <pod-name>

# You will see two containers listed:
# - details (your app)
# - istio-proxy (Envoy sidecar)

# View sidecar logs
kubectl logs <pod-name> -c istio-proxy

# Inspect sidecar configuration
istioctl proxy-config all <pod-name>
istioctl proxy-config routes <pod-name>
istioctl proxy-config clusters <pod-name>
istioctl proxy-config listeners <pod-name>
```

### Access the Application

```bash
# Start port forwarding
kubectl port-forward svc/bookinfo-gateway-istio 8080:80

# Set GATEWAY_URL
export GATEWAY_URL=localhost:8080

# Test it returns 200
curl -s -o /dev/null -w "%{http_code}" http://$GATEWAY_URL/productpage
# Expected: 200
```

---

## 12. Installing Observability Addons

Istio provides addons for full observability. All addons must be installed in the `istio-system` namespace so Kiali can discover them.

```bash
# Install all addons
kubectl apply -f samples/addons/prometheus.yaml
kubectl apply -f samples/addons/grafana.yaml
kubectl apply -f samples/addons/kiali.yaml

# Wait for Kiali to finish rolling out
kubectl rollout status deployment/kiali -n istio-system
```

Verify all addons are running:

```bash
kubectl get pods -n istio-system
```

Expected output:
```
NAME                             READY   STATUS
istiod-xxx                       1/1     Running   ← control plane
istio-ingressgateway-xxx         1/1     Running   ← ingress
istio-egressgateway-xxx          1/1     Running   ← egress
prometheus-xxx                   2/2     Running   ← metrics collection
grafana-xxx                      1/1     Running   ← metrics visualisation
kiali-xxx                        1/1     Running   ← service mesh dashboard
```

> **Important:** Kiali depends on Prometheus for metrics. Without Prometheus in `istio-system`, the Kiali graph will not load.

---

## 13. Accessing the Kiali Dashboard

```bash
istioctl dashboard kiali
```

This opens Kiali at `http://localhost:20001/kiali`.

Navigate to **Graph** in the left menu and select **default** from the namespace dropdown.

---

## 14. Generating Traffic

The Kiali graph requires real traffic to render. With Istio's default sampling rate of 1%, you need at least **100 requests** before data appears.

```bash
# Send 100 requests to the productpage service
for i in $(seq 1 100); do curl -s -o /dev/null "http://$GATEWAY_URL/productpage"; done
```

After sending traffic, refresh the Kiali dashboard. You will see the live traffic graph showing the relationships between services:

```
productpage ──→ details
productpage ──→ reviews
reviews     ──→ ratings
```

---

## 15. Verifying the Setup

Use the following commands to confirm everything is working end to end:

```bash
# Istio components
kubectl get all -n istio-system

# Application pods (should show 2/2)
kubectl get pods -n default

# Namespace labels
kubectl describe namespace default | grep istio

# Current Kubernetes context and namespace
kubectl config get-contexts

# Confirm traffic reaches the app
curl -s -o /dev/null -w "%{http_code}" http://$GATEWAY_URL/productpage
# Expected: 200
```

---


---

## 16. Canary Deployment with Virtual Services & Destination Rules

Canary deployment is a strategy where you gradually shift traffic from a stable version to a new version, allowing you to test the new version with real traffic before fully committing to it.

### How it works in Istio:

```
Without Canary                    With Canary (90/10 split)
──────────────                    ─────────────────────────
100% traffic ──→ reviews v1       90% traffic ──→ reviews v1 (stable)
                                  10% traffic ──→ reviews v2 (canary)
```

> **Important:** VirtualServices and DestinationRules always work together as a pair. VirtualServices define **where** traffic goes, DestinationRules define the **subsets (versions)** that traffic can go to. Without DestinationRules, VirtualServices will fail because the subsets they reference do not exist.

---

### Step 1 — Create DestinationRules (defines the versions/subsets)

Save this as `destination-rules.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: productpage
spec:
  host: productpage
  subsets:
  - name: v1
    labels:
      version: v1
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
  - name: v3
    labels:
      version: v3
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: ratings
spec:
  host: ratings
  subsets:
  - name: v1
    labels:
      version: v1
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: details
spec:
  host: details
  subsets:
  - name: v1
    labels:
      version: v1
```

---

### Step 2 — Create VirtualServices (defines the traffic split)

Save this as `virtual-services.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: productpage
spec:
  hosts:
  - productpage
  http:
  - route:
    - destination:
        host: productpage
        subset: v1
      weight: 100
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 90        # 90% goes to stable v1
    - destination:
        host: reviews
        subset: v2
      weight: 10        # 10% goes to canary v2
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - route:
    - destination:
        host: ratings
        subset: v1
      weight: 100
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: details
spec:
  hosts:
  - details
  http:
  - route:
    - destination:
        host: details
        subset: v1
      weight: 100
```

---

### Step 3 — Apply both files

```bash
# Always apply DestinationRules first (VirtualServices depend on them)
kubectl apply -f destination-rules.yaml
kubectl apply -f virtual-services.yaml

# Verify they were created
kubectl get virtualservices
kubectl get destinationrules
```

---

### Step 4 — Generate traffic and observe in Kiali

```bash
# Send traffic to see the canary split in action
for i in $(seq 1 100); do curl -s -o /dev/null "http://$GATEWAY_URL/productpage"; done
```

Open Kiali dashboard and navigate to **Graph → default namespace**. You will see traffic flowing to both `reviews v1` and `reviews v2` at the configured ratio.

---

### Step 5 — Gradually increase canary traffic

As confidence in the new version grows, increase the weight incrementally:

```yaml
# Phase 1 — initial canary (low risk)
weight: 90   # v1 stable
weight: 10   # v2 canary

# Phase 2 — increase if stable
weight: 70   # v1
weight: 30   # v2

# Phase 3 — majority on new version
weight: 10   # v1
weight: 90   # v2

# Phase 4 — complete migration
weight: 0    # v1
weight: 100  # v2
```

Update and reapply the VirtualService each time:

```bash
kubectl apply -f virtual-services.yaml
```

---

### Step 6 — Clean up after practice

```bash
kubectl delete -f virtual-services.yaml
kubectl delete -f destination-rules.yaml
```

---

## 17. Enforcing Strict mTLS

By default, Istio runs in **PERMISSIVE** mode — meaning it can do mTLS but also accepts plain text traffic. This allows a gradual migration but is not fully secure. **STRICT** mode rejects any unencrypted traffic entirely.

### PERMISSIVE vs STRICT:

```
PERMISSIVE (default)
────────────────────
Service with sidecar    ──→ mTLS      ──→ ✅ accepted
Service without sidecar ──→ plain text ──→ ✅ also accepted (not secure!)

STRICT (enforced)
─────────────────
Service with sidecar    ──→ mTLS      ──→ ✅ accepted
Service without sidecar ──→ plain text ──→ ❌ REJECTED
```

| Mode | mTLS in Place | Plain Text Allowed | Fully Secure |
|---|---|---|---|
| `PERMISSIVE` | ✅ Yes | ✅ Yes | ❌ No |
| `STRICT` | ✅ Yes | ❌ No | ✅ Yes |

> **Think of it this way** — PERMISSIVE is having a lock on the door but leaving it unlocked. STRICT is actually locking the door and turning away anyone without the right key.

---

### Step 1 — Check current mTLS mode

```bash
kubectl get peerauthentication --all-namespaces
# If nothing is returned, Istio is running in PERMISSIVE mode (default)
```

---

### Step 2 — Verify plain text is currently accepted (PERMISSIVE)

```bash
# Run a test pod without a sidecar and try to reach a service
kubectl run test-pod --image=curlimages/curl --restart=Never --   curl -s http://productpage:9080/productpage
# In PERMISSIVE mode this succeeds ✅
```

---

### Step 3 — Apply STRICT mTLS across the entire mesh

Save this as `strict-mtls.yaml`:

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

Apply it:

```bash
kubectl apply -f strict-mtls.yaml
```

> Setting this in the `istio-system` namespace applies STRICT mTLS **mesh-wide** — covering every service in every namespace.

---

### Step 4 — Verify STRICT mode is active

```bash
kubectl get peerauthentication -n istio-system
```

Output:
```
NAME      MODE     AGE
default   STRICT   10s   ← strict mTLS is now enforced ✅
```

---

### Step 5 — Confirm plain text is now rejected

```bash
# Same test pod without a sidecar — should now be rejected
kubectl run test-pod --image=curlimages/curl --restart=Never --   curl -s http://productpage:9080/productpage
# In STRICT mode this fails ❌ — connection refused
```

---

### Step 6 — Verify mTLS is working between services

```bash
# Check mTLS status across the mesh
istioctl x describe pod <pod-name>

# Check injection status in namespace
istioctl x check-injection -n default
```

---

### Step 7 — Apply STRICT mTLS to a single namespace only (optional)

If you want to enforce STRICT mode only in one namespace instead of mesh-wide:

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default      # applies only to the default namespace
spec:
  mtls:
    mode: STRICT
```

---

### Step 8 — Clean up after practice

```bash
kubectl delete -f strict-mtls.yaml
```

---

## 18. Troubleshooting

### Pods show 1/1 instead of 2/2
The sidecar was not injected. Check the namespace label:
```bash
kubectl get namespace default --show-labels
# Must show: istio-injection=enabled
```

### Kiali graph shows no traffic
`GATEWAY_URL` was not set when traffic was generated. Re-export and resend:
```bash
export GATEWAY_URL=localhost:8080
for i in $(seq 1 100); do curl -s -o /dev/null "http://$GATEWAY_URL/productpage"; done
```

### Kiali shows Grafana or Prometheus unreachable
The addons are not installed in the correct namespace. Run:
```bash
kubectl apply -f samples/addons/prometheus.yaml
kubectl apply -f samples/addons/grafana.yaml
```

### `istioctl install` returns connection refused
Your Kubernetes cluster is not running or `kubectl` is not connected:
```bash
minikube status
kubectl cluster-info
```

### Kiali pod is in CrashLoopBackOff
Usually caused by a minikube networking issue. Restart minikube and delete the Kiali pod to force a fresh start:
```bash
minikube stop && minikube start
kubectl delete pod -l app=kiali -n istio-system
```

---

## 19. Key Takeaways

```
istioctl binary      ──→  runs on your LOCAL machine
istioctl install     ──→  installs Istio ON the cluster
istio-system         ──→  namespace auto-created for Istio components
Sidecar injection    ──→  requires namespace label: istio-injection=enabled
2/2 in READY column  ──→  confirms Envoy sidecar was injected
Kiali addons         ──→  must all be in istio-system namespace
GATEWAY_URL          ──→  must be set before sending traffic
```

---

## Architecture Summary

```
Your Laptop
└── istioctl (CLI tool)
        │
        │ installs & manages
        ▼
Kubernetes Cluster
└── istio-system/
    ├── istiod              ← control plane brain
    ├── ingress-gateway     ← external traffic entry point
    └── egress-gateway      ← external traffic exit point

└── default/ (or your namespace)
    ├── productpage pod
    │   ├── app container
    │   └── envoy sidecar   ← auto injected by Istio
    ├── details pod
    │   ├── app container
    │   └── envoy sidecar
    └── reviews pod
        ├── app container
        └── envoy sidecar
```

---

*Built and tested on Istio 1.29.1 with Minikube. For the official Istio documentation visit [istio.io](https://istio.io).*
