# 📘 GKE Workload Identity with Argo CD — Complete Guide

This document explains how to securely authenticate Kubernetes workloads running on Google Kubernetes Engine (GKE) to Google Cloud services (Firestore example) using **Workload Identity**, without using service account JSON keys, and in a way that is fully compatible with GitOps using Argo CD.

This approach follows Google-recommended best practices and is safe for production use.

---

## 🧠 Why Workload Identity?

Traditional authentication methods rely on long-lived service account JSON keys. These keys:
- Are easy to leak
- Are hard to rotate
- Are unsafe in GitOps workflows

Workload Identity replaces keys with identity federation.

### Benefits
- No secrets in Git
- No secrets in containers
- Short-lived credentials
- Automatic rotation
- Least-privilege IAM access

---

## 🧭 Architecture Overview

Pod  
→ Kubernetes Service Account (KSA)  
→ Workload Identity Pool  
→ Google Service Account (GSA)  
→ Firestore API  

---

## 🧱 Responsibility Model (CRITICAL)

| Layer | Managed By | Reason |
|-----|-----------|-------|
| GKE Cluster | gcloud / Terraform | Infrastructure |
| GCP IAM (GSA, roles, bindings) | gcloud / Terraform | Security |
| Kubernetes Service Account (KSA) | Argo CD (Git) | Application identity |
| Deployment / Pods | Argo CD (Git) | Runtime configuration |

⚠ Never manage Google Cloud IAM resources inside Argo CD.

---

# 🔧 Step-by-Step Setup (With Detailed Explanation)

## STEP 0 — Define Environment Variables

```bash
export PROJECT_ID="your-project-id"
export CLUSTER_NAME="your-cluster"
export CLUSTER_LOCATION="asia-south1"
export NAMESPACE="default"
export KSA_NAME="firestore-ksa"
export GSA_NAME="firestore-sa"
```

**Why this exists**
- Prevents copy-paste mistakes
- Makes commands reusable
- Required for automation and CI/CD

---

## STEP 1 — Enable Required Google Cloud APIs

```bash
gcloud services enable \
  container.googleapis.com \
  iam.googleapis.com \
  firestore.googleapis.com \
  sts.googleapis.com \
  --project $PROJECT_ID

```

### What each API does
- container.googleapis.com: GKE management
- iam.googleapis.com: Service accounts and IAM roles
- firestore.googleapis.com: Firestore access
- sts.googleapis.com: Security Token Service for identity exchange (mandatory)

⚠ If `sts.googleapis.com` is not enabled, Workload Identity will fail.

---

## STEP 2 — Enable Workload Identity on the GKE Cluster

```bash
gcloud container clusters update $CLUSTER_NAME \
  --location $CLUSTER_LOCATION \
  --workload-pool=$PROJECT_ID.svc.id.goog \
  --project $PROJECT_ID

```

### What this does internally
- Creates a Workload Identity Pool
- Enables OIDC federation
- Allows identities like:
  serviceAccount:PROJECT_ID.svc.id.goog[namespace/ksa-name]

### Verify
```bash
gcloud container clusters describe $CLUSTER_NAME \
  --location $CLUSTER_LOCATION \
  --format="value(workloadIdentityConfig.workloadPool)"

```

Expected output:
```
PROJECT_ID.svc.id.goog
```

---

## STEP 3 — Create Google Service Account (GSA)

```bash
gcloud iam service-accounts create $GSA_NAME \
  --display-name="Firestore access for GKE workloads" \
  --project $PROJECT_ID

```

**Why this exists**
- This is the IAM identity trusted by Google Cloud
- All permissions are attached here
- Pods will impersonate this account

---

## STEP 4 — Grant Firestore Permissions to the GSA

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:$GSA_NAME@$PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/datastore.user"

```

**Principle of least privilege**
- Use the smallest role possible
- Never use `roles/owner`

---

## STEP 5 — Create Kubernetes Service Account (KSA)

```bash
kubectl create serviceaccount $KSA_NAME \
  --namespace $NAMESPACE

```

**Why this exists**
- Kubernetes-native identity
- Pods run as this account
- This identity is mapped to the GSA

In GitOps, this resource must live in Git.

---

## STEP 6 — Bind KSA → GSA (IAM Trust)

```bash
gcloud iam service-accounts add-iam-policy-binding \
  $GSA_NAME@$PROJECT_ID.iam.gserviceaccount.com \
  --role="roles/iam.workloadIdentityUser" \
  --member="serviceAccount:$PROJECT_ID.svc.id.goog[$NAMESPACE/$KSA_NAME]"

```

**Why this is critical**
- Explicitly allows the KSA to impersonate the GSA
- Without this, authentication will fail with 403 errors

---

## STEP 7 — Annotate the Kubernetes Service Account

```bash
kubectl annotate serviceaccount $KSA_NAME \
  iam.gke.io/gcp-service-account=$GSA_NAME@$PROJECT_ID.iam.gserviceaccount.com \
  --namespace $NAMESPACE

```

**Why this is required**
- This annotation tells GKE which GSA to map at runtime

Verify:
```bash
kubectl describe serviceaccount $KSA_NAME
```

---

## STEP 8 — Deployment Must Use the KSA

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: firestore-app
spec:
  template:
    spec:
      serviceAccountName: firestore-ksa
      containers:
        - name: app
          image: gcr.io/PROJECT_ID/firestore-app:latest
```

⚠ If `serviceAccountName` is missing, Kubernetes uses the default service account and Workload Identity will not work.

---

## STEP 9 — Application Code (No Credentials)

```python
from google.cloud import firestore

db = firestore.Client()
```

**What happens internally**
1. SDK detects GKE
2. Calls metadata server
3. Metadata server validates KSA
4. Token exchanged using STS
5. Short-lived OAuth token issued
6. Firestore request succeeds

---

## STEP 10 — Debug & Verify

Check pod service account:
```bash
kubectl get pod POD_NAME -o jsonpath='{.spec.serviceAccountName}'
```

Verify GSA inside pod:
```bash
kubectl exec -it POD_NAME -- sh
```

```bash
curl -H "Metadata-Flavor: Google" \
  http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email

```

Expected output:
```
firestore-sa@PROJECT_ID.iam.gserviceaccount.com
```

---

## ❌ Common Mistakes

| Mistake | Result |
|------|--------|
| IAM managed in Argo CD | Security violation |
| Missing STS API | Silent auth failure |
| Wrong namespace | 403 Permission Denied |
| Missing annotation | Default service account used |
| JSON keys used | High security risk |

---

## 🧠 ELI10 Summary

Kubernetes tells Google **who the pod is**.  
Google decides **what it is allowed to do**.  
Tokens are **temporary, scoped, and secure**.

---

## 🏁 Final Notes

- This setup is production-grade
- Fully GitOps compatible
- Zero secrets
- Strong security posture


