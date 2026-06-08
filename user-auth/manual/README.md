# Kubernetes User Certificate Creation and kubeconfig Setup

This document explains the full process for generating a user certificate with OpenSSL, creating a Kubernetes CertificateSigningRequest object, retrieving the issued certificate, and configuring kubectl to use it.

## Overview

The workflow is:

1. Generate a private key for the user.
2. Create a Certificate Signing Request (CSR) containing the user identity.
3. Submit the CSR to Kubernetes using a YAML manifest.
4. Retrieve the signed certificate from the CSR object.
5. Configure kubectl credentials and context for the new user.

This is useful when you want a client certificate that authenticates to the Kubernetes API Server with a specific user identity.

## Step-by-step process

### 1. Generate the user's private key

```bash
openssl genrsa -out user.key 2048
```

- This creates a 2048-bit RSA private key.
- Keep this file private, because it is the secret key for the user.

### 2. Create the CSR with a user identity

```bash
openssl req -new -key user.key -out user.csr -subj "/CN=user-name"
```

- `user.key` is the private key created in step 1.
- `user.csr` is the Certificate Signing Request.
- `-subj "/CN=user-name"` sets the Common Name to `user-name`, which Kubernetes will use as the authenticated username.

### 3. Encode the CSR in Base64

```bash
cat user.csr | base64 | tr -d "\n"
```

- Kubernetes requires the CSR request field to contain the CSR in Base64 format.
- The `tr -d "\n"` removes line breaks so the Base64 text can be included cleanly in YAML.
- Note: Do not place the shell command itself into the YAML file. The YAML must contain the actual Base64 string.

### 4. Apply the CertificateSigningRequest manifest

Create a file named `certificate-signing-request.yaml` with content similar to:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: user-name
spec:
  request: <base64-encoded-csr>
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
```

Then apply it:

```bash
k apply -f certificate-signing-request.yaml
```

- `signerName: kubernetes.io/kube-apiserver-client` means the request is for a client certificate that can authenticate to the Kubernetes API server.
- `usages: [client auth]` indicates the certificate is intended for client authentication.

### 5. Retrieve the issued certificate from the CSR object

After the CSR is approved, retrieve the signed certificate:

```bash
kubectl get csr user-name -o jsonpath='{.status.certificate}' | base64 --decode > user.crt
```

- This command extracts the certificate from the CSR object status.
- The certificate is Base64 encoded in the object, so it is decoded into `user.crt`.

### 6. Configure kubectl credentials

```bash
k config set-credentials user-name --client-key=user.key --client-certificate=user.crt --embed-certs=true
```

- This registers the user credentials in your kubeconfig.
- `--embed-certs=true` stores the certificate data directly in the kubeconfig file, avoiding references to external files.

### 7. Create and switch to a kubectl context for the user

```bash
k config set-context user-name --cluster=minikube --user=user-name
k config use-context user-name
```

- This creates a context named `user-name` that uses the `minikube` cluster and the `user-name` credentials.
- `k config use-context user-name` makes this context active.

### 8. Test the new user

```bash
k get po
```

- If the certificate and context are configured correctly, kubectl should authenticate as `user-name`.
- If the certificate is not valid or the username is not recognized, you will see an `Unauthorized` error.

## RBAC: Granting permissions to the user

Once the user is authenticated, you need to grant permissions using Kubernetes RBAC (Role-Based Access Control).

Two manifest files are provided:

- `role.yaml` - Creates a `Role` that allows all actions on pods in the `develop` namespace.
- `rolebinding.yaml` - Creates a `RoleBinding` that binds the role to the `user-name` user.

Apply both:

```bash
kubectl apply -f manual/role.yaml
kubectl apply -f manual/rolebinding.yaml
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

## Important notes

- The CSR must include a valid identity such as `CN=user-name`. Kubernetes uses the certificate subject to determine the authenticated username.
- Deleting the CSR object with `kubectl delete csr <name>` does not remove the local certificate file or automatically revoke the certificate.
- If you want to stop using the certificate, remove `user.crt`, `user.key`, and the related kubeconfig context/user.
- The Base64 string in `certificate-signing-request.yaml` must come from the CSR file and not from the private key.

## Example command summary

```bash
openssl genrsa -out user.key 2048
openssl req -new -key user.key -out user.csr -subj "/CN=user-name"
cat user.csr | base64 | tr -d "\n"
k apply -f certificate-signing-request.yaml
kubectl get csr user-name -o jsonpath='{.status.certificate}' | base64 --decode > user.crt
k config set-credentials user-name --client-key=user.key --client-certificate=user.crt --embed-certs=true
k config set-context user-name --cluster=minikube --user=user-name
k config use-context user-name
```

This README describes the complete manual process for generating and using a Kubernetes client certificate with `kubectl`.