# Scan via Trivy
Imagine we are in an environment without internet and we installed Trivy with Docker.
And now we want to scan the containers and generate output or report from each container
Here both trivy databases are in Docker?
***
In this air-gapped design, run Trivy as a Docker container, mount a persistent Trivy cache into it, mount the Docker socket so it can read local images, and disable all update/network lookups during scanning. The important detail is that `trivy-db` and `trivy-java-db` are OCI database artifacts, not normal database services; merely loading them with `docker load` does not automatically make the Trivy CLI use them. [trivy](https://trivy.dev/docs/latest/advanced/air-gap/)

## 1. Understand the architecture

The offline flow should look like this:

```text
Docker images on the server
          │
          │ Docker socket
          ▼
Trivy container
          │
          ├── /root/.cache/trivy/db
          ├── /root/.cache/trivy/java-db
          └── /reports
```

The Trivy container needs:

- Access to the local Docker daemon.
- A mounted cache containing `trivy-db`.
- A mounted Java cache if Java applications are scanned.
- A persistent output directory.
- No network access during the actual scan.

The databases can be provided in two ways:

1. A copied local Trivy cache.
2. An internal OCI registry containing mirrored Trivy database artifacts.

For a completely isolated server with no internal registry, use the local cache method.

## 2. Prepare the Trivy image and cache

### On an internet-connected machine

Use the same Trivy version on the connected and offline machines:

```bash
export TRIVY_VERSION=<version>
```

Pull the Trivy image:

```bash
docker pull aquasec/trivy:${TRIVY_VERSION}
```

Export it for transfer:

```bash
docker save \
  aquasec/trivy:${TRIVY_VERSION} \
  -o trivy-${TRIVY_VERSION}.tar
```

Create a cache directory:

```bash
mkdir -p "$PWD/trivy-cache"
```

Populate the vulnerability database using the Trivy container:

```bash
docker run --rm \
  -v "$PWD/trivy-cache:/root/.cache/trivy" \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --download-db-only
```

If the images contain Java applications, download the Java database too:

```bash
docker run --rm \
  -v "$PWD/trivy-cache:/root/.cache/trivy" \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --download-java-db-only
```

Trivy’s official air-gap documentation describes this approach: download the database into a cache directory, then copy the database files to the isolated environment. The cache includes both database files and metadata, so copy the entire directory rather than only `trivy.db`. [trivy](https://trivy.dev/docs/latest/guide/advanced/self-hosting/)

Check the cache:

```bash
find "$PWD/trivy-cache" -maxdepth 3 -type f -print
```

The structure should be similar to:

```text
trivy-cache/
├── db/
│   ├── metadata.json
│   └── trivy.db
└── java-db/
    ├── metadata.json
    └── trivy-java.db
```

The `java-db` directory is only required when Java dependency scanning is needed.

Transfer these items to the air-gapped server:

```text
trivy-<version>.tar
trivy-cache/
```

You should also transfer the application images, or make them available in the offline server’s local Docker Engine.

## 3. Load and configure the offline server

### Load the Trivy image

On the offline server:

```bash
docker load -i trivy-${TRIVY_VERSION}.tar
```

Confirm that it exists:

```bash
docker images aquasec/trivy
```

Create directories for the cache and reports:

```bash
sudo install -d -m 0755 /opt/trivy/cache
sudo install -d -m 0755 /opt/trivy/reports
```

Copy the prepared cache:

```bash
sudo cp -a trivy-cache/. /opt/trivy/cache/
```

Verify the database files:

```bash
find /opt/trivy/cache -maxdepth 3 -type f -print
```

If Trivy will run as a non-root user, grant that user access:

```bash
sudo chown -R "$USER":"$(id -gn)" /opt/trivy/cache
sudo chown -R "$USER":"$(id -gn)" /opt/trivy/reports
```

### Confirm local Docker images

List the images available locally:

```bash
docker image ls
```

List running containers and their images:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
```

If the image exists only in a tar archive, import it first:

```bash
docker load -i application-image.tar
```

## 4. Scan one image offline

First, run a scan against one local image:

```bash
docker run --rm \
  --network none \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/trivy/cache:/root/.cache/trivy \
  -v /opt/trivy/reports:/reports \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --image-src docker \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --scanners vuln,secret \
  --format table \
  nginx:latest
```

Explanation of the important options:

| Option | Purpose |
|---|---|
| `--network none` | Prevents the Trivy container from using the network. |
| `-v /var/run/docker.sock:...` | Allows Trivy to inspect images in the host Docker Engine. |
| `-v /opt/trivy/cache:/root/.cache/trivy` | Provides the offline vulnerability databases. |
| `-v /opt/trivy/reports:/reports` | Makes reports available on the host. |
| `--image-src docker` | Forces Trivy to use the local Docker Engine instead of trying another source. |
| `--skip-db-update` | Prevents vulnerability database update attempts. |
| `--skip-java-db-update` | Prevents Java database update attempts. |
| `--skip-check-update` | Prevents checks-bundle update attempts. |
| `--offline-scan` | Prevents remote dependency lookups, especially for Java. |
| `--scanners vuln,secret` | Scans vulnerabilities and secrets. |

The Docker socket gives the Trivy container powerful control over the Docker daemon. Mounting it is convenient, but it should be restricted to a trusted scanner container.

### Generate a JSON report

```bash
docker run --rm \
  --network none \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/trivy/cache:/root/.cache/trivy \
  -v /opt/trivy/reports:/reports \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --image-src docker \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --scanners vuln,secret \
  --format json \
  --output /reports/nginx-latest.json \
  nginx:latest
```

The report will be available on the host at:

```text
/opt/trivy/reports/nginx-latest.json
```

Trivy supports table and JSON output, among other report formats. [trivy](https://trivy.dev/docs/latest/configuration/reporting/)

### Generate a SARIF report

SARIF is useful for security platforms and code-scanning tools:

```bash
docker run --rm \
  --network none \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/trivy/cache:/root/.cache/trivy \
  -v /opt/trivy/reports:/reports \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --image-src docker \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --scanners vuln,secret \
  --format sarif \
  --output /reports/nginx-latest.sarif \
  nginx:latest
```

### Include image metadata checks

Vulnerability and secret scanning of image files are enabled by default, while image metadata checks are separate. To inspect Docker image configuration and metadata:

```bash
docker run --rm \
  --network none \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/trivy/cache:/root/.cache/trivy \
  -v /opt/trivy/reports:/reports \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --image-src docker \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --scanners vuln,secret \
  --image-config-scanners misconfig,secret \
  --format json \
  --output /reports/nginx-latest-full.json \
  nginx:latest
```

Trivy analyzes image contents and image metadata separately. Metadata scanning can detect issues in environment variables, image history, entrypoint configuration, and Dockerfile-like instructions. [trivy](https://trivy.dev/docs/latest/guide/target/container_image/)

## 5. Scan every running container

The following script scans every running container and creates one JSON report per container.

Create `scan-running-containers.sh`:

```bash
#!/usr/bin/env bash
set -u

TRIVY_IMAGE="aquasec/trivy:${TRIVY_VERSION:-<version>}"
CACHE_DIR="/opt/trivy/cache"
REPORT_DIR="/opt/trivy/reports"

mkdir -p "$REPORT_DIR"

docker ps --format '{{.Names}}|{{.Image}}' |
while IFS='|' read -r container_name image_name; do
    report_name="$(printf '%s' "$container_name" | \
        sed 's/[^A-Za-z0-9_.-]/_/g')"

    echo "Scanning container: ${container_name}"
    echo "Image: ${image_name}"

    docker run --rm \
      --network none \
      -v /var/run/docker.sock:/var/run/docker.sock \
      -v "${CACHE_DIR}:/root/.cache/trivy" \
      -v "${REPORT_DIR}:/reports" \
      "$TRIVY_IMAGE" \
      image \
      --image-src docker \
      --skip-db-update \
      --skip-java-db-update \
      --skip-check-update \
      --offline-scan \
      --scanners vuln,secret \
      --format json \
      --output "/reports/${report_name}.json" \
      --exit-code 0 \
      "$image_name"

    echo "Report: ${REPORT_DIR}/${report_name}.json"
done
```

Replace:

```bash
TRIVY_IMAGE="aquasec/trivy:${TRIVY_VERSION:-<version>}"
```

with your actual version, for example:

```bash
TRIVY_IMAGE="aquasec/trivy:0.x.y"
```

Make it executable:

```bash
chmod +x scan-running-containers.sh
```

Run it:

```bash
./scan-running-containers.sh
```

Reports will look like:

```text
/opt/trivy/reports/
├── api.json
├── nginx.json
└── worker.json
```

This scans the **container images** used by the running containers. It does not inspect runtime process memory, open ports, mounted volumes, or files created inside a running container after startup. Trivy’s image target analyzes image layers and image metadata. [trivy](https://trivy.dev/docs/latest/guide/target/container_image/)

## If the databases are only Docker images

If you see something like this:

```bash
docker images | grep trivy
```

and find:

```text
aquasecurity/trivy-db
aquasecurity/trivy-java-db
```

that alone is not enough. Do not expect this command to work:

```bash
trivy image --db-repository aquasecurity/trivy-db:2
```

unless that reference is available through an OCI-compatible registry. Trivy obtains its databases through OCI registry distribution, while the local Docker image store is not itself an OCI registry endpoint.

You have two correct options:

### Option A: Convert them into a Trivy cache

Populate the cache on a connected machine using:

```bash
docker run --rm \
  -v "$PWD/trivy-cache:/root/.cache/trivy" \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --download-db-only
```

Then transfer the complete `trivy-cache` directory as described above.

### Option B: Put them in an internal registry

Mirror the OCI artifacts into an internal registry:

```text
registry.internal/security/trivy-db
registry.internal/security/trivy-java-db
registry.internal/security/trivy-checks
```

Then use:

```bash
docker run --rm \
  --network internal-security-network \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/trivy/cache:/root/.cache/trivy \
  -v /opt/trivy/reports:/reports \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --image-src docker \
  --db-repository registry.internal/security/trivy-db:2 \
  --java-db-repository registry.internal/security/trivy-java-db:1 \
  --checks-bundle-repository registry.internal/security/trivy-checks:<tag> \
  --scanners vuln,secret \
  --format json \
  --output /reports/application.json \
  application:latest
```

The internal registry must preserve the special OCI media types used by Trivy’s databases. The official self-hosting documentation recommends OCI tools such as ORAS, Crane, or Regclient for copying these artifacts. [trivy](https://trivy.dev/docs/latest/guide/advanced/self-hosting/)

## Database freshness

An air-gapped scan uses the last database snapshot transferred into the environment. It cannot detect vulnerabilities published after that snapshot.

A normal maintenance process is:

```text
Connected synchronization host
        │
        ├── Download fresh trivy-db
        ├── Download trivy-java-db when needed
        ├── Update trivy-checks when needed
        ├── Verify the files or OCI artifacts
        │
        └── Transfer them to the air-gapped environment
                │
                ▼
Offline Trivy scanner
        │
        ├── Mount the updated cache
        ├── Run with --skip-db-update
        └── Generate image reports
```

For a completely offline server, the essential scan command is therefore:

```bash
docker run --rm \
  --network none \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/trivy/cache:/root/.cache/trivy \
  -v /opt/trivy/reports:/reports \
  aquasec/trivy:${TRIVY_VERSION} \
  image \
  --image-src docker \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --format json \
  --output /reports/container.json \
  <local-image>:<tag>
```
