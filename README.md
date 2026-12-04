# kube-certificates-syncer

<div align="center">
  <img src=".github/logo.svg" alt="Kube Certificates Syncer logo" width="200" />
</div>

---

[![Main - Continuous Integration](https://github.com/hoverkraft-tech/kube-certificates-syncer/actions/workflows/main-ci.yml/badge.svg)](https://github.com/hoverkraft-tech/kube-certificates-syncer/actions/workflows/main-ci.yml)
[![GitHub release](https://img.shields.io/github/v/release/hoverkraft-tech/kube-certificates-syncer)](https://github.com/hoverkraft-tech/kube-certificates-syncer/releases)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## Overview

A Kubernetes daemon that watches Secrets in its namespace and writes matching
certificate data to files, with optional filename remapping.

Use it to copy cert-manager certificates into `/certs` for HAProxy hot reloads.

## Install

You need Git, `kubectl` connected to a Kubernetes cluster, permission to create
the namespace and its resources, and a default StorageClass for the certificate
volume. The syncer runs inside Kubernetes; Python and uv are not needed locally.

```sh
git clone https://github.com/hoverkraft-tech/kube-certificates-syncer.git
cd kube-certificates-syncer
```

Review the [example manifests](tests/manifests) before applying them: choose your
container image, storage and namespace, and allow your cluster's API and DNS
endpoints in the NetworkPolicy. The example uses the `certs-syncer` namespace;
the Secrets to watch must be in that same namespace.

```sh
kubectl apply -f tests/manifests/namespace.yaml
for resource in serviceaccount role rolebinding configmap pvc networkpolicy deploy; do
  kubectl apply -f "tests/manifests/${resource}.yaml"
done
kubectl -n certs-syncer rollout status deployment/certs-syncer
```

## Sync a certificate

Create a Secret from your own certificate and key, then enable synchronization:

```sh
kubectl -n certs-syncer create secret tls example-com --cert=/path/to/tls.crt --key=/path/to/tls.key
kubectl -n certs-syncer annotate secret example-com \
  certificate-syncer-enabled="true" certificate-syncer-dryRun="false"
kubectl -n certs-syncer exec deployment/certs-syncer -- ls -l /certs
```

The default configuration writes `/certs/example-com.crt` and
`/certs/example-com.crt.key`, then updates them when the Secret changes. For an
existing cert-manager Secret, run only the annotation command with its name.
Mount the same certificate volume into the application that consumes these files.
The volume must be writable by UID/GID 10001; the sample deployment sets `fsGroup`
for this. Use `kubectl -n certs-syncer logs deployment/certs-syncer` to troubleshoot.

The [ConfigMap](tests/manifests/configmap.yaml) controls annotation filters and
filenames. `tests/manifests/certs.yaml` contains synthetic test data and is
deliberately excluded from the installation commands above.

See the [development guide](docs/development/README.md) for local setup and checks.

## Contributing

Contributions are welcome. Read [Contributing](CONTRIBUTING.md) before proposing a change.
