# Contributing

```sh
mise run check   # format, vet, build, unit tests, Helm lint
make build       # container image
```

## Running the test suite

All DNS providers **must** run the DNS01 provider conformance testing suite,
else they will have undetermined behaviour when used with cert-manager.

See [here](testdata/dynu/README.md) for testing details.

## Releasing image and Helm chart

The repository includes:

- `.github/workflows/release-image.yaml` for the container image
- `.github/workflows/release-helm-chart.yaml` for the Helm chart (OCI in GHCR)

Push a tag like `v1.2.3` to publish:

- Multi-arch image (`linux/amd64`, `linux/arm64`) to `ghcr.io/blackdark/cert-manager-webhook-dynu`
- Helm chart to `oci://ghcr.io/blackdark/charts/dynu-webhook` with chart version `1.2.3`

You can also run workflows manually from the Actions tab (`workflow_dispatch`).

For manual chart releases, pass `chart_version` (for example `1.2.3`) when starting the `release-helm-chart` workflow.
