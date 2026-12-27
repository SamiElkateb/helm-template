# base-template

A general Helm chart for Deployments, Services, ConfigMaps, volumes and Traefik ingresses.

## Usage

1. Copy [`values.template.yaml`](values.template.yaml) (current version, 0.10.0) to
   `values.yaml` and edit it. Every key is optional and explained in comments.
2. Install or upgrade:

```sh
helm upgrade --install my-release \
    https://github.com/SamiElkateb/helm-template/raw/main/.deploy/base-template-0.10.0.tgz \
    --values values.yaml
```

To render the manifests without installing, use `helm template` with the same arguments.

## Versions

- [`PATCHLOG.md`](PATCHLOG.md): features, `values.yaml` changes and migration steps for
  every published version, plus the known issues of the current version.
- [`templates/`](templates/): one example values file per published version
  (`templates/values-<version>.yaml`), to use with that version's archive in `.deploy/`.

## Development

```sh
make debug     # helm template chart/ with chart/values.yaml
make package   # package chart/ into .deploy/ and regenerate index.yaml
```

When releasing a new version, add its entry to `PATCHLOG.md`, save its example as
`templates/values-<version>.yaml`, and update `values.template.yaml` and the version in
this README.
