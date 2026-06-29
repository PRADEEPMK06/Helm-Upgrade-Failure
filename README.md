# Task 5 - Helm Upgrade Failure (Immutable Field)

## Incident

Production deployment failed during a Helm upgrade.

Command:

```bash
helm upgrade payment-service .
```

Error:

```text
UPGRADE FAILED:
cannot patch Deployment:
spec.selector:
Invalid value:
field is immutable
```

---

## Cause

Version 1 of the Deployment uses:

```yaml
spec:
  selector:
    matchLabels:
      app: payment
```

Version 2 changes it to:

```yaml
spec:
  selector:
    matchLabels:
      app: payment-v2
```

Kubernetes does not allow changing the Deployment selector after creation because it is an immutable field.

Changing the selector would cause the Deployment to manage a different set of Pods, potentially leaving existing Pods orphaned.

---

## Safe Upgrade Approach

- Do not modify `spec.selector.matchLabels`.
- Keep selectors consistent across chart versions.
- Change only Pod template labels, image versions, replicas, or other mutable fields.
- If the selector must change:
  - Delete and recreate the Deployment, or
  - Create a new Deployment with a different name and migrate traffic gradually.

---

## Conclusion

The Helm upgrade failed because Kubernetes rejected a change to the immutable Deployment selector. The safest approach is to keep selectors unchanged throughout the Deployment lifecycle.