<div align="center">

# Dynu Webhook for cert-manager

**A cert-manager webhook that solves ACME DNS01 challenges with the Dynu DNS API.**<br>
Get Let's Encrypt and other ACME certificates, wildcards included, for domains on Dynu.

[![CI](https://github.com/BlackDark/cert-manager-webhook-dynu/actions/workflows/ci.yaml/badge.svg)](https://github.com/BlackDark/cert-manager-webhook-dynu/actions/workflows/ci.yaml)
[![License](https://img.shields.io/github/license/BlackDark/cert-manager-webhook-dynu)](LICENSE)

[Install](docs/install.md) · [Contributing](CONTRIBUTING.md)

</div>

## Why

[cert-manager](https://github.com/cert-manager/cert-manager) has no built-in solver for [Dynu](https://www.dynu.com/), so DNS01 challenges for Dynu domains can't be answered.

- **Wildcard certificates**: DNS01 works where HTTP01 cannot.
- **Helm or manifests**: a chart from GHCR, or a plain example deployment.
- **Scoped secret access**: limit the webhook to the Secrets you name.

## Install

With cert-manager already running:

```bash
helm upgrade --install dynu-webhook oci://ghcr.io/blackdark/charts/dynu-webhook \
  --version 0.0.1 --namespace cert-manager \
  --set groupName=acme.example.com \
  --set-json 'secretsNames=["dynu-api-key"]'
```

> [!IMPORTANT]
> Set `secretsNames`. Left empty, the webhook may read every Secret in the cert-manager namespace.

Then add your API key and an issuer, using the example files from a clone of this repository. The issuer's `groupName` must match the installed one: [docs/install.md](docs/install.md).

## More

- [Contributing](CONTRIBUTING.md): `mise run check` and releases. Issues and PRs are welcome.

---

<p align="center">
<a href="https://github.com/BlackDark/cert-manager-webhook-dynu/issues/new">Report a bug</a> · License: <a href="LICENSE">Apache-2.0</a><br>
<sub>This project is not affiliated with Dynu or cert-manager.</sub>
</p>
