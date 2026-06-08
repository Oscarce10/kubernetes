# Automated certificate issuance with cert-manager

This folder contains sample manifests and documentation for an automated certificate workflow using cert-manager.

## Purpose

Instead of manually generating a private key, CSR, and fetching an issued certificate, cert-manager can manage certificate creation and renewal automatically inside Kubernetes.

## Files

- `issuer.yaml` - creates a cert-manager `Issuer` that uses a CA secret.
- `certificate.yaml` - requests a client certificate for `user-name` and stores it in a Kubernetes secret.

## Prerequisites

1. Create the `pki` namespace to store all certificate-related resources.

```bash
kubectl create namespace pki
```

2. Install cert-manager in your cluster.

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
```

3. Make sure the cert-manager pods are running before continuing.

4. Create a CA secret that the `Issuer` can use.

If you want the certificate to be signed by the Minikube CA, create a secret from the local Minikube CA files:

```bash
kubectl create secret tls minikube-ca-key-pair \
  --cert=$HOME/.minikube/ca.crt \
  --key=$HOME/.minikube/ca.key \
  -n pki
```

> Use this only if you trust the Minikube CA key on your local machine.

If you have another CA, replace the secret creation command with your CA certificate and key.

## Apply the manifests

```bash
kubectl apply -f automated/issuer.yaml
kubectl apply -f automated/certificate.yaml
```

## Check certificate issuance

```bash
kubectl describe certificate user-name-cert -n pki
kubectl get secret user-name-tls -n pki
```

The secret `user-name-tls` should contain:

- `tls.crt` - the issued certificate
- `tls.key` - the private key

## Use the certificate with kubectl

Extract the files from the secret:

```bash
kubectl get secret user-name-tls -n pki -o jsonpath='{.data.tls\.crt}' | base64 --decode > user.crt
kubectl get secret user-name-tls -n pki -o jsonpath='{.data.tls\.key}' | base64 --decode > user.key
```

Then configure kubectl:

```bash
kubectl config set-credentials user-name --client-key=user.key --client-certificate=user.crt --embed-certs=true
kubectl config set-context user-name --cluster=minikube --user=user-name
kubectl config use-context user-name
```

## RBAC: Granting permissions to the user

Once the user is authenticated, you need to grant permissions using Kubernetes RBAC (Role-Based Access Control).

Two manifest files are provided:

- `role.yaml` - Creates a `Role` that allows all actions on pods in the `develop` namespace.
- `rolebinding.yaml` - Creates a `RoleBinding` that binds the role to the `user-name` user.

Apply both:

```bash
kubectl apply -f automated/role.yaml
kubectl apply -f automated/rolebinding.yaml
```

Now the `user-name` can perform all pod operations in the `develop` namespace:

```bash
k config use-context user-name
k get pods -n develop
k create pod ... -n develop
k delete pods <pod-name> -n develop
```

### Important notes on RBAC

- The `Role` is scoped to a namespace. If you need permissions in other namespaces, create additional `Role` and `RoleBinding` objects there.
- To grant cluster-wide permissions, use `ClusterRole` and `ClusterRoleBinding` instead.
- The `subjects.name` in `RoleBinding` must match the `CN` of the user certificate (`user-name`).
- The `verbs` list can be customized: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`.
- The manifest files (`role.yaml` and `rolebinding.yaml`) currently grant all pod verbs. Modify as needed for your use case.

## Notes

- This approach makes certificate issuance declarative.
- cert-manager renews the certificate automatically before expiration.
- The certificate will be valid only if the issuer CA is trusted by the Kubernetes API server for client authentication.
- If you need the certificate to authenticate as a Kubernetes user, the certificate must include a valid `CN`, such as `user-name`.

## ⚠️ Security Warning: CA Key Storage in Corporate Environments

**This setup stores the CA private key inside the cluster as a Kubernetes secret. This is NOT recommended for production or corporate environments.**

### Why this is a security risk

- If an attacker compromises the cluster, they gain access to the CA private key.
- With the private key, they can issue any certificate they want, impersonating any user or service.
- This completely compromises the Certificate Authority.

### Correct approach for production

In corporate environments, the CA private key must be:

- **Stored outside the cluster** in a protected location:
  - Hardware Security Module (HSM)
  - HashiCorp Vault
  - Corporate key management system
  - Isolated machine with restricted access

- cert-manager should **not sign certificates locally**, but instead send CSRs to an external signing service.

### Enterprise-grade alternatives

Instead of a local CA Issuer, use:

- **ACME Issuer** (Let's Encrypt, corporate ACME endpoints)
- **Vault Issuer** (HashiCorp Vault for centralized key management)
- **Venafi Issuer** (enterprise PKI management platform)
- **External Issuer** (custom API endpoint that signs certificates)

Example Vault Issuer:

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: vault-issuer
spec:
  vault:
    server: https://vault.corporate.internal:8200
    path: pki/sign/kubernetes
    auth:
      kubernetes:
        role: cert-manager
```

### Summary

- **Development/Lab (Minikube)**: The local CA secret approach is acceptable.
- **Production/Corporate**: Always keep CA keys outside the cluster and use enterprise signing services.

## When to use this mode

Use automated issuance when you want:

- fewer manual OpenSSL steps
- automatic renewal
- Kubernetes-native certificate lifecycle management

If you need full control over a one-off certificate, the manual process may still be preferable.
