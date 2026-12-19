# kube-certificates-syncer

<div align="center">
  <img src=".github/logo.svg" alt="Kube Certificates Syncer logo" width="200" />
</div>

---

![GitHub Verified Creator](https://img.shields.io/badge/GitHub-Verified%20Creator-4493F8?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2IiBmaWxsPSJyZ2IoNjgsIDE0NywgMjQ4KSI%2BCiAgPHBhdGggZD0ibTkuNTg1LjUyLjkyOS42OGMuMTUzLjExMi4zMzEuMTg2LjUxOC4yMTVsMS4xMzguMTc1YTIuNjc4IDIuNjc4IDAgMCAxIDIuMjQgMi4yNGwuMTc0IDEuMTM5Yy4wMjkuMTg3LjEwMy4zNjUuMjE1LjUxOGwuNjguOTI4YTIuNjc3IDIuNjc3IDAgMCAxIDAgMy4xN2wtLjY4LjkyOGExLjE3NCAxLjE3NCAwIDAgMC0uMjE1LjUxOGwtLjE3NSAxLjEzOGEyLjY3OCAyLjY3OCAwIDAgMS0yLjI0MSAyLjI0MWwtMS4xMzguMTc1YTEuMTcgMS4xNyAwIDAgMC0uNTE4LjIxNWwtLjkyOC42OGEyLjY3NyAyLjY3NyAwIDAgMS0zLjE3IDBsLS45MjgtLjY4YTEuMTc0IDEuMTc0IDAgMCAwLS41MTgtLjIxNUwzLjgzIDE0LjQxYTIuNjc4IDIuNjc4IDAgMCAxLTIuMjQtMi4yNGwtLjE3NS0xLjEzOGExLjE3IDEuMTcgMCAwIDAtLjIxNS0uNTE4bC0uNjgtLjkyOGEyLjY3NyAyLjY3NyAwIDAgMSAwLTMuMTdsLjY4LS45MjhjLjExMi0uMTUzLjE4Ni0uMzMxLjIxNS0uNTE4bC4xNzUtMS4xNGEyLjY3OCAyLjY3OCAwIDAgMSAyLjI0LTIuMjRsMS4xMzktLjE3NWMuMTg3LS4wMjkuMzY1LS4xMDMuNTE4LS4yMTVsLjkyOC0uNjhhMi42NzcgMi42NzcgMCAwIDEgMy4xNyAwWk03LjMwMyAxLjcyOGwtLjkyNy42OGEyLjY3IDIuNjcgMCAwIDEtMS4xOC40ODlsLTEuMTM3LjE3NGExLjE3OSAxLjE3OSAwIDAgMC0uOTg3Ljk4N2wtLjE3NCAxLjEzNmEyLjY3NyAyLjY3NyAwIDAgMS0uNDg5IDEuMThsLS42OC45MjhhMS4xOCAxLjE4IDAgMCAwIDAgMS4zOTRsLjY4LjkyN2MuMjU2LjM0OC40MjQuNzUzLjQ4OSAxLjE4bC4xNzQgMS4xMzdjLjA3OC41MDkuNDc4LjkwOS45ODcuOTg3bDEuMTM2LjE3NGEyLjY3IDIuNjcgMCAwIDEgMS4xOC40ODlsLjkyOC42OGMuNDE0LjMwNS45NzkuMzA1IDEuMzk0IDBsLjkyNy0uNjhhMi42NyAyLjY3IDAgMCAxIDEuMTgtLjQ4OWwxLjEzNy0uMTc0YTEuMTggMS4xOCAwIDAgMCAuOTg3LS45ODdsLjE3NC0xLjEzNmEyLjY3IDIuNjcgMCAwIDEgLjQ4OS0xLjE4bC42OC0uOTI4YTEuMTc2IDEuMTc2IDAgMCAwIDAtMS4zOTRsLS42OC0uOTI3YTIuNjg2IDIuNjg2IDAgMCAxLS40ODktMS4xOGwtLjE3NC0xLjEzN2ExLjE3OSAxLjE3OSAwIDAgMC0uOTg3LS45ODdsLTEuMTM2LS4xNzRhMi42NzcgMi42NzcgMCAwIDEtMS4xOC0uNDg5bC0uOTI4LS42OGExLjE3NiAxLjE3NiAwIDAgMC0xLjM5NCAwWk0xMS4yOCA2Ljc4bC0zLjc1IDMuNzVhLjc1Ljc1IDAgMCAxLTEuMDYgMEw0LjcyIDguNzhhLjc1MS43NTEgMCAwIDEgLjAxOC0xLjA0Mi43NTEuNzUxIDAgMCAxIDEuMDQyLS4wMThMNyA4Ljk0bDMuMjItMy4yMmEuNzUxLjc1MSAwIDAgMSAxLjA0Mi4wMTguNzUxLjc1MSAwIDAgMSAuMDE4IDEuMDQyWiI%2BPC9wYXRoPgo8L3N2Zz4K)
[![Main - Continuous Integration](https://github.com/hoverkraft-tech/kube-certificates-syncer/actions/workflows/main-ci.yml/badge.svg)](https://github.com/hoverkraft-tech/kube-certificates-syncer/actions/workflows/main-ci.yml)
[![GitHub release](https://img.shields.io/github/v/release/hoverkraft-tech/kube-certificates-syncer)](https://github.com/hoverkraft-tech/kube-certificates-syncer/releases)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![GitHub Stars](https://img.shields.io/github/stars/hoverkraft-tech/kube-certificates-syncer?style=social)](https://github.com/hoverkraft-tech/kube-certificates-syncer)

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

The [example deployment](tests/manifests/deploy.yaml) pins a Linux AMD64 image
by version and digest. For a newer [release](https://github.com/hoverkraft-tech/kube-certificates-syncer/releases),
use the matching tag and digest from [Docker Hub](https://hub.docker.com/r/webofmars/certs-syncer/tags).

Review the [example manifests](tests/manifests) before applying them. Choose your
storage and namespace, and allow your cluster's API and DNS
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
