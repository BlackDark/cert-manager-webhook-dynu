# Install

## Prerequisites

A Kubernetes cluster with cert-manager deployed. If you haven't already installed cert-manager, follow the guide [here](https://cert-manager.io/docs/installation/kubernetes/).

The manifests under `examples/` used below come from this repository, so clone it first:

```bash
$ git clone https://github.com/BlackDark/cert-manager-webhook-dynu.git
$ cd cert-manager-webhook-dynu
```

## Using regular manifests

An example webhook deployment, with its associated roles, role bindings, service and required TLS certificates, is provided in the file `examples/deploy/dynu-webhook.yaml`. The example manifest deploys to the `cert-manager` namespace:

```bash
$ kubectl apply -f examples/deploy/dynu-webhook.yaml
```

For another namespace, install with Helm instead of editing the manifest.

## Using Helm (from this repository)

```bash
$ helm upgrade --install dynu-webhook ./deploy/dynu-webhook \
  --namespace cert-manager \
  --set groupName=acme.example.com \
  --set certManager.namespace=cert-manager \
  --set certManager.serviceAccountName=cert-manager
```

If you want to scope secret access, set `secretsNames`:

```bash
$ helm upgrade --install dynu-webhook ./deploy/dynu-webhook \
  --namespace cert-manager \
  --set groupName=acme.example.com \
  --set certManager.namespace=cert-manager \
  --set certManager.serviceAccountName=cert-manager \
  --set-json 'secretsNames=["dynu-api-key"]'
```

## Using Helm (OCI chart from GHCR)

<!-- x-release-please-start-version -->

```bash
$ helm upgrade --install dynu-webhook oci://ghcr.io/blackdark/charts/dynu-webhook \
  --version 0.0.2 \
  --namespace cert-manager \
  --set groupName=acme.example.com \
  --set certManager.namespace=cert-manager \
  --set certManager.serviceAccountName=cert-manager
```

<!-- x-release-please-end -->

If you want to scope secret access, set `secretsNames`:

<!-- x-release-please-start-version -->

```bash
$ helm upgrade --install dynu-webhook oci://ghcr.io/blackdark/charts/dynu-webhook \
  --version 0.0.2 \
  --namespace cert-manager \
  --set groupName=acme.example.com \
  --set certManager.namespace=cert-manager \
  --set certManager.serviceAccountName=cert-manager \
  --set-json 'secretsNames=["dynu-api-key"]'
```

<!-- x-release-please-end -->

## Deploy an API Key Secret

The Dynu API key needs to be placed into a Kubernetes secret. The key can be created in the Dynu control panel under **API Credentials**. Encode it:

```bash
$ echo -n "your-api-key" | base64
```

Put the result into `examples/dynu-api-key.yaml`, then apply it in the namespace cert-manager reads `ClusterIssuer` secrets from (`cert-manager` by default):

```bash
$ kubectl apply -n cert-manager -f examples/dynu-api-key.yaml
```

The webhook can read Secrets only in `certManager.namespace`. If cert-manager uses another cluster resource namespace, or you use a namespaced `Issuer` elsewhere, create the Secret there and add a `Role` and `RoleBinding` that let the webhook's ServiceAccount `get` it.

## Deploy an Issuer

An example `ClusterIssuer` is provided in the `examples/letsencrypt-staging-issuer.yaml` file. It uses the Let's Encrypt staging server, but it can be adapted for the Let's Encrypt production server or other ACME servers. `Issuer` can be used instead of `ClusterIssuer` if you only want to issue certificates in a single namespace.

Its solver `groupName` must match the one the webhook was installed with: the example and the regular manifests use `acme.ukmetrics.ca`, the Helm commands above set `acme.example.com`.

## Deploy a Certificate

An example certificate manifest is provided in `examples/test-certificate.yaml`. Edit as required for production certificates.

## Check the Certificate

Use the following to check the deployed certificate, replacing _test-example-com-tls_ with the **secretName** you used in the previous step.

```bash
$ kubectl get secret test-example-com-tls -o json | jq -r '.data."tls.crt"' | base64 -d | openssl x509 -text -noout
```
