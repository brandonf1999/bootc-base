# bootc-base

bootc-base is a minimal starting point for building [bootable container](https://github.com/containers/bootc) images. It ships a `Containerfile`, a `Taskfile`, and helper configuration to produce bootable disk artifacts for development or deployment.

## What Is bootc?
[bootc](https://github.com/containers/bootc) turns an OCI container image into an operating system image that can boot on bare metal, VMs, or the cloud. Instead of treating the image as just an application payload, bootc captures the entire root filesystem plus systemd units, letting you manage OS updates with familiar container tooling (`buildah`, `podman`, registries). Images built with bootc can be rehydrated into disk formats (qcow2, ISO, raw) and updated in place with `rpm-ostree` style workflows.

## Prerequisites
- A Linux host with `podman`, `buildah`, `bootc-image-builder`, and `task` (from [Taskfile.dev](https://taskfile.dev/#/)) installed
- Access to the `quay.io/centos-bootc/centos-bootc:stream10` base image
- Sufficient privileges to run privileged containers (`podman run --privileged`)

## Repository Layout
- `Containerfile` — defines the bootc image build (currently installs `vim` for debugging)
- `Taskfile.yml` — orchestrates the common build, push, and artifact generation workflows
- `config.toml` — user and SSH customization consumed by `bootc-image-builder`
- `artifacts/` — build outputs created by the image builder tasks (ignored from version control)

## Build & Publish
You can drive the build with either `Taskfile` targets or direct CLI commands.

### Using Taskfile
```bash
task build-image   # build the container image with buildah
task push          # push the image to the registry defined by $IMAGE
task qcow-image    # produce a qcow2 disk image under artifacts/
task iso-image     # produce an anaconda ISO installer under artifacts/
```

Override defaults by exporting variables before running the task (e.g. `export IMAGE=my.registry/bootc:dev`).

### Manual CLI
```bash
buildah build -t bootc-webserver -f Containerfile .
podman run --rm --name bootc-webserver -p 8080:80 bootc-webserver
podman exec bootc-webserver systemctl status nginx
```

The manual commands follow the same flow as the `Taskfile` while keeping the repository guidelines consistent.

## Producing Bootable Artifacts
The `qcow-image` and `iso-image` tasks invoke `bootc-image-builder` to create bootable disks. Artifacts are dropped under `artifacts/`:
- `artifacts/qcow2/` — qcow2 disk images
- `artifacts/bootiso/` — bootable ISO content
- `artifacts/manifest-*.json` — build metadata

These directories can grow large; delete them when no longer needed.

## Customization
Update `Containerfile` to add packages, services, or configuration files. Follow the repository guidelines:
- keep instructions ordered (base image → installs → service enablement → file copies)
- collapse package installs into a single `RUN` layer and end with `dnf clean all`
- place web assets under `content/` and copy them into `/usr/share/nginx/html`

Customize users and SSH keys in `config.toml`, which feeds `bootc-image-builder`.

## Testing & Verification
There is no automated test harness yet. After building and running the container:
```bash
curl http://localhost:8080
podman exec bootc-webserver journalctl -u nginx
```

For future smoke tests, add scripts under `test/` and gate them behind `podman run --rm bootc-webserver ./test/run-smoke.sh`.

## Contributing
Use imperative, ≤72 character commit messages and document manual verification steps. Pull requests should include the motivating issue, configuration changes, executed test commands, and evidence of nginx serving on the expected port.
