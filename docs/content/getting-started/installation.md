---
title: "Installation"
description: "Install vip from a release, with go install, or from source."
weight: 20
---

## Prebuilt binaries

Every [release](https://github.com/tamnd/vipshop-cli/releases) carries archives for Linux, macOS,
and Windows on amd64 and arm64, plus deb, rpm, and apk packages for Linux.
Download, unpack, put `vip` on your `PATH`, done. The `checksums.txt`
on each release is signed with keyless [cosign](https://docs.sigstore.dev/) if
you want to verify before running.

## With Go

```bash
go install github.com/tamnd/vipshop-cli/cmd/vip@latest
```

That puts `vip` in `$(go env GOPATH)/bin`, which is `~/go/bin` unless
you moved it. Make sure that directory is on your `PATH`.

## From source

```bash
git clone https://github.com/tamnd/vipshop-cli
cd vipshop-cli
make build        # produces ./bin/vip
./bin/vip version
```

## Container image

```bash
docker run --rm ghcr.io/tamnd/vip:latest --help
```

## Checking the install

```bash
vip version
```

prints the version and exits.
