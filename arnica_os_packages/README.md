# Arnica OS-package classification test candidates

These images are additional candidates, distinct from the earlier Ubuntu 18.04,
Debian 10 and Alpine 3.12 images. They deliberately install OS-managed packages
using the distribution package manager so the package database is populated.

Build from this directory:

```bash
docker build -f Dockerfile.rocky8 -t arnica-os-rocky:8 .
docker build -f Dockerfile.almalinux8 -t arnica-os-almalinux:8 .
docker build -f Dockerfile.ubi9 -t arnica-os-ubi:9 .
docker build -f Dockerfile.ubuntu2204 -t arnica-os-ubuntu:22.04 .
docker build -f Dockerfile.debian12 -t arnica-os-debian:12 .
```

Inspect the inventories:

```bash
docker run --rm arnica-os-rocky:8
docker run --rm arnica-os-almalinux:8
docker run --rm arnica-os-ubi:9
docker run --rm arnica-os-ubuntu:22.04
docker run --rm arnica-os-debian:12
```

Tag for GHCR:

```bash
docker tag arnica-os-rocky:8 ghcr.io/jaswanti-gitgoat-prod/arnica-os-rocky:8
docker tag arnica-os-almalinux:8 ghcr.io/jaswanti-gitgoat-prod/arnica-os-almalinux:8
docker tag arnica-os-ubi:9 ghcr.io/jaswanti-gitgoat-prod/arnica-os-ubi:9
docker tag arnica-os-ubuntu:22.04 ghcr.io/jaswanti-gitgoat-prod/arnica-os-ubuntu:22.04
docker tag arnica-os-debian:12 ghcr.io/jaswanti-gitgoat-prod/arnica-os-debian:12
```

Push:

```bash
docker push ghcr.io/jaswanti-gitgoat-prod/arnica-os-rocky:8
docker push ghcr.io/jaswanti-gitgoat-prod/arnica-os-almalinux:8
docker push ghcr.io/jaswanti-gitgoat-prod/arnica-os-ubi:9
docker push ghcr.io/jaswanti-gitgoat-prod/arnica-os-ubuntu:22.04
docker push ghcr.io/jaswanti-gitgoat-prod/arnica-os-debian:12
```

Run one image from each family first (Rocky 8, Ubuntu 22.04) and inspect the
Arnica finding/component metadata before pushing/scanning the rest. Verify the
actual `OS Packages` boolean on the finding/component, not merely that a CVE
exists. These are candidates, not a guarantee of Arnica's internal boolean:
that depends on Arnica's package-type/distro mapping and finding-generation
logic. A vulnerability finding also depends on the image's exact package
versions and Arnica's advisory database.

Do not deploy test images to production. Keep them in an isolated QA registry.
