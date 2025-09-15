# ARGOCD

Here’s a **detailed, structured set of notes** based on the article *“Understanding Argo CD: Running Argo CD in Production Part 2/7”* by Salwan Mohamed. It covers the setup, configurations, and best practices for deploying Argo CD at scale.

---

## ✅ **Argo CD Production Setup Notes**

### 📖 **Introduction**

* Argo CD is a GitOps continuous delivery tool for Kubernetes.
* A production-ready setup involves more than installing—it requires planning for high availability, observability, disaster recovery, security, and scaling.
* The guide covers from installation to advanced configurations.

---

### 📖 **1. High Availability Setup**

#### ➤ **Why HA?**

* Ensures deployment pipelines are resilient.
* Maintains uptime even if parts fail.
* Supports multi-tenant environments.

#### ➤ **HA Components**

* Redundant API servers.
* Multiple replicas for failover.
* Redis HA cluster for caching.
* PostgreSQL replication for state persistence.

#### ➤ **Installation Steps**

##### ✅ **Prerequisites**

```bash
minikube start --nodes=2 --memory=4096 --cpus=2 \
  --kubernetes-version=1.23.1 --driver=docker \
  --profile argocd-cluster
```

##### ✅ **Namespace Creation**

```bash
kubectl create namespace argocd
```

##### ✅ **CRDs Installation**

```bash
kubectl apply -k "https://github.com/argoproj/argo-cd/manifests/crds?ref=stable"
```

##### ✅ **HA Installation**

```bash
    kubectl create namespace argocd
    kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/ha/install.yaml
kubectl get pod -n argocd -w
```

#### ➤ **Verification**

Look for multiple pods such as:

* `argocd-server`, `argocd-repo-server`, `argocd-redis-ha`, etc.

---

### 📖 **2. GitOps Best Practices**

#### ➤ **Repository Structure**

✔ Separate application code and deployment manifests.

**Source Repository**:

```
src/
tests/
Dockerfile
.github/workflows/
```

**Deployment Repository**:

```
apps/
  ├── production/
  ├── staging/
  └── development/
infrastructure/
shared-configs/
```

#### ➤ **Problems with Mixing Code**

* Unnecessary deployments per commit.
* Complex histories.
* Security vulnerabilities.
* Large repository size.

#### ➤ **Repository Scaling**

* **Small Teams (<10)** → Mono-repo.
* **Medium Teams (10–50)** → Repo per team.
* **Large Organizations (50+)** → Repo per service.

#### ➤ **Immutable Manifests**

❌ Avoid latest or HEAD references.
✅ Pin to specific versions.

---

### 📖 **3. Scaling Considerations**

#### ➤ **Repo Server Optimization**

```yaml
args:
- --parallelismlimit=10
env:
- name: ARGOCD_EXEC_TIMEOUT
  value: "300s"
- name: ARGOCD_GIT_ATTEMPTS_COUNT
  value: "3"
```

#### ➤ **Storage Optimization**

Use Persistent Volumes for caching.

```yaml
volumeMounts:
- name: repository-data
  mountPath: /tmp
```

#### ➤ **Cache Settings**

```yaml
args:
- --repo-cache-expiration=1h
```

---

### 📖 **4. Cluster Bootstrapping**

#### ➤ **App of Apps Pattern**

A single application manages multiple applications.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app
spec:
  source:
    repoURL: ...
    path: apps
```

#### ➤ **ApplicationSet Controller**

Automate multiple app deployments.

**List Generator Example:**

```yaml
generators:
- list:
    elements:
    - cluster: engineering-dev
      url: ...
```

**Cluster Generator Example:**

```yaml
generators:
- clusters: {}
```

---

### 📖 **5. Monitoring and Alerting**

#### ➤ **Prometheus Setup**

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus-operator prometheus-community/kube-prometheus-stack -n argocd
```

#### ➤ **ServiceMonitor Example**

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: argocd-metrics
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: argocd-metrics
  endpoints:
  - port: metrics
```

#### ➤ **Key Metrics**

* Sync failures.
* API health.
* Git operation timeouts.
* Orphaned resources.

---

### 📖 **6. Disaster Recovery**

#### ➤ **Backup Creation**

```bash
docker run -v ~/.kube:/home/argocd/.kube --rm \
  argoproj/argocd:v2.4.8 argocd admin export > backup.yaml
```

#### ➤ **Restore**

```bash
docker run -i -v ~/.kube:/home/argocd/.kube --rm \
  argoproj/argocd:v2.4.8 argocd admin import - < backup.yaml
```

#### ➤ **Best Practices**

✔ Automate backups.
✔ Validate restores regularly.
✔ Define recovery objectives and downtime limits.

---

### 📖 **7. Security Hardening**

#### ➤ **Disable Default Admin**

```yaml
data:
  admin.enabled: "false"
```

#### ➤ **SSO Integration Example (GitHub)**

```yaml
dex.config:
  connectors:
  - type: github
    config:
      clientID: ...
      clientSecret: ...
      orgs:
      - name: your-company-org
```

#### ➤ **RBAC Example**

```yaml
data:
  policy.default: role:readonly
  policy.csv: |
    p, role:org-admin, applications, *, */*, allow
```

#### ➤ **Rate Limiting**

```yaml
env:
- name: ARGOCD_SESSION_FAILURE_MAX_FAIL_COUNT
  value: "5"
```

---

### 📖 **Troubleshooting**

#### ➤ **Performance Problems**

* Slow sync → Increase parallelism, optimize caching.
* High memory usage → Increase limits, split repos.

#### ➤ **Connectivity Issues**

* Git access → Check credentials.
* Cluster access → Verify permissions and network settings.

---

### 📖 **Production Readiness Checklist**

✔ HA deployed
✔ Persistent storage configured
✔ Resource limits defined
✔ Network policies enforced
✔ Admin disabled
✔ SSO configured
✔ RBAC defined
✔ Prometheus and Grafana enabled
✔ Backup procedures tested
✔ Runbooks in place
✔ Team trained
✔ Secrets managed securely

---

### ✅ **Conclusion**

* HA, observability, security, and disaster planning are critical.
* Start simple but plan for growth.
* Regular monitoring, testing, and team training ensure long-term reliability.

---

