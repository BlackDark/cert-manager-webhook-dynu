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

release-please keeps a release PR (close and reopen it to start CI). Merging it tags `vX.Y.Z` and publishes:

- Multi-arch image (`linux/amd64`, `linux/arm64`) to `ghcr.io/blackdark/cert-manager-webhook-dynu`
- Helm chart to `oci://ghcr.io/blackdark/charts/dynu-webhook` with chart version `X.Y.Z`

To publish an existing tag again, run either workflow from the Actions tab with that `tag`.

If publishing fails, use **Re-run failed jobs**, or run the failed workflow from `main` with the tag. **Re-run all jobs** publishes nothing, because the release already exists.
