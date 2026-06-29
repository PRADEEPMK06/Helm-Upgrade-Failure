# Task 5 – Helm Upgrade Failure (Immutable Field)

## Objective

The objective of this task is to understand why a Helm upgrade fails when attempting to modify immutable fields in a Kubernetes Deployment and learn the safe approaches to perform upgrades.

---

# Incident

A production deployment failed while performing a Helm upgrade.

**Command:**

```bash
helm upgrade payment-service .
```

**Error:**

```text
UPGRADE FAILED:
cannot patch "payment-service" with kind Deployment:
Deployment.apps "payment-service" is invalid:
spec.selector:
Invalid value:
field is immutable
```

---

# Why This Error Occurred

Kubernetes allows many Deployment properties to be modified after creation, such as:

* Container image
* Replica count
* Environment variables
* CPU and Memory resources

However, some fields are **immutable**, meaning they cannot be modified once the resource has been created.

One of those immutable fields is:

```yaml
spec:
  selector:
    matchLabels:
```

---

# What is `spec.selector.matchLabels`?

The Deployment selector tells Kubernetes which Pods belong to that Deployment.

For example:

```yaml
spec:
  selector:
    matchLabels:
      app: payment
```

The Pods created by the Deployment must have the same label.

```yaml
template:
  metadata:
    labels:
      app: payment
```

Relationship:

```text
Deployment
     │
     ▼
Selector
app=payment
     │
     ▼
Pod 1
Pod 2
```

The selector acts as the identity of the Deployment.

---

# Version 1

The Deployment was initially created as:

```yaml
selector:
  matchLabels:
    app: payment
```

Pods:

```yaml
labels:
  app: payment
```

The Deployment correctly manages the Pods.

---

# Version 2

During the Helm upgrade, the selector was changed to:

```yaml
selector:
  matchLabels:
    app: payment-v2
```

The Pod labels were also changed:

```yaml
labels:
  app: payment-v2
```

Now Kubernetes sees:

Old Deployment:

```text
Selector → app=payment
```

New Deployment:

```text
Selector → app=payment-v2
```

This changes the Deployment's identity.

---

# Why Kubernetes Rejects This Change

If Kubernetes allowed selector changes, the Deployment would stop managing the existing Pods.

Example:

Before:

```text
Deployment
      │
      ▼
Selector
app=payment
      │
      ▼
Pod A
Pod B
```

After changing the selector:

```text
Deployment
      │
      ▼
Selector
app=payment-v2
```

The existing Pods still have:

```text
app=payment
```

Therefore:

* Deployment no longer manages the Pods.
* Existing Pods become orphaned.
* Rolling updates fail.
* Scaling becomes inconsistent.
* Self-healing no longer works correctly.

To prevent these issues, Kubernetes makes the selector immutable.

---

# How Helm Performs an Upgrade

When running:

```bash
helm upgrade payment-service .
```

Helm performs the following steps:

1. Reads the current Helm chart.
2. Reads the existing Deployment from Kubernetes.
3. Compares both resources.
4. Sends a PATCH request to Kubernetes.
5. Kubernetes validates the changes.
6. Kubernetes detects that `spec.selector.matchLabels` has changed.
7. Kubernetes rejects the request because the selector is immutable.

This causes the Helm upgrade to fail.

---

# Immutable Fields in Kubernetes

Some commonly immutable fields are:

| Resource         | Immutable Field        | Reason                                         |
| ---------------- | ---------------------- | ---------------------------------------------- |
| Deployment       | `spec.selector`        | Identifies which Pods belong to the Deployment |
| StatefulSet      | `volumeClaimTemplates` | Protects persistent storage consistency        |
| Service          | `clusterIP`            | Keeps the Service endpoint stable              |
| PersistentVolume | Storage binding fields | Protects data integrity                        |

These fields define the identity of the resource and therefore cannot be changed after creation.

---

# How to Resolve the Error

## Method 1 – Keep the Selector Unchanged (Recommended)

The safest approach is to never modify:

```yaml
spec:
  selector:
    matchLabels:
```

Instead, update only mutable fields.

Example:

```yaml
containers:
- image: nginx:1.29
```

Other fields that can safely be updated include:

* Container image
* Replica count
* Environment variables
* Resource requests
* Resource limits
* ConfigMaps
* Secrets

This allows Helm to perform a successful rolling update.

---

## Method 2 – Delete and Recreate the Deployment

If changing the selector is absolutely necessary:

```bash
kubectl delete deployment payment-service

helm install payment-service .
```

Advantages:

* Simple
* Easy to perform

Disadvantages:

* Causes downtime
* Existing Pods are removed
* Users may experience service interruption

Suitable mainly for development environments or planned maintenance windows.

---

## Method 3 – Blue-Green Deployment (Recommended for Production)

Instead of modifying the existing Deployment, create a new Deployment.

Example:

Old Deployment:

```text
payment-service
```

New Deployment:

```text
payment-service-v2
```

Update the Service after verifying the new Deployment.

Before:

```text
Service
   │
   ▼
payment-service
```

After validation:

```text
Service
   │
   ▼
payment-service-v2
```

Advantages:

* No downtime
* Easy rollback
* Safe production deployments

---

## Method 4 – Canary Deployment

Deploy Version 2 alongside Version 1.

Example:

```text
90% → Version 1

10% → Version 2
```

Gradually increase traffic after testing.

Advantages:

* Reduced deployment risk
* Early detection of issues
* Easy rollback

---

## Method 5 – Rolling Update

Keep the selector unchanged.

Example:

```yaml
selector:
  matchLabels:
    app: payment
```

Only update:

```yaml
image: nginx:latest
```

Kubernetes automatically performs a rolling update.

Advantages:

* Zero downtime
* Automatic rollout
* Built-in Deployment strategy

---

# Best Practices

* Never modify `spec.selector.matchLabels` after creating a Deployment.
* Keep Deployment selectors and Pod labels consistent.
* Update only mutable fields during Helm upgrades.
* Use Blue-Green or Canary deployments when changing application labels or architecture.
* Test Helm upgrades in a staging environment before production deployment.
* Review changes before upgrading using Helm diff tools.

---

# Conclusion

The Helm upgrade failed because the Deployment selector was changed from `app: payment` to `app: payment-v2`.

The Deployment selector is an immutable field because it defines which Pods belong to the Deployment. Allowing this field to change would cause Kubernetes to lose track of the existing Pods, resulting in orphaned Pods, inconsistent rolling updates, and unreliable application management.

The safest solution is to keep the selector unchanged throughout the Deployment lifecycle. If a new selector is required, create a new Deployment using Blue-Green or Canary deployment strategies, or recreate the Deployment if downtime is acceptable.
