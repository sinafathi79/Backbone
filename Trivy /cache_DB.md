To scan images on an air-gapped Linux server, prepare the Trivy database on an internet-connected machine, transfer the cache or mirror the databases into an internal registry, and run Trivy with database-update checks disabled. The image itself must also be available locally, in a private internal registry, or as an image archive.

## 1. Trivy databases required

Trivy does not include all vulnerability information inside the binary. It normally downloads and maintains these external assets:

| Database | Used for |
|---|---|
| `trivy-db` | Operating-system and application vulnerabilities. |
| `trivy-java-db` | Identifying Java artifacts inside JAR files and similar archives. |
| `trivy-checks` | Misconfiguration and IaC checks. |

The vulnerability and Java databases are OCI artifacts. The checks bundle is also distributed as an OCI artifact, but a version of the checks bundle is embedded in the Trivy binary and can be used as an offline fallback. [trivy](https://trivy.dev/docs/latest/guide/configuration/db/)

`--offline-scan` is slightly different from `--skip-db-update`: it prevents Trivy from contacting remote package repositories, such as Maven Central, while identifying dependencies. It does not replace the vulnerability database and does not prevent database update attempts by itself. [trivy](https://trivy.dev/docs/latest/advanced/air-gap/)

## 2. Method A: Transfer the cache

This is usually the easiest option when the air-gapped server cannot access any internal registry.

### On the internet-connected machine

Use the same Trivy version on both machines if possible:

```bash
trivy --version
```

Create a temporary cache directory:

```bash
mkdir -p "$PWD/trivy-cache"
```

Download the vulnerability database only:

```bash
trivy image \
  --cache-dir "$PWD/trivy-cache" \
  --download-db-only
```

If your images contain Java applications, also download the Java database:

```bash
trivy image \
  --cache-dir "$PWD/trivy-cache" \
  --download-java-db-only
```

Trivy’s official database documentation supports both `--download-db-only` and `--download-java-db-only` for populating the cache without scanning an image. [trivy](https://trivy.dev/docs/latest/guide/configuration/db/)

Inspect the cache:

```bash
find "$PWD/trivy-cache" -maxdepth 2 -type f -print
```

You should normally see files such as:

```text
trivy-cache/db/trivy.db
trivy-cache/db/metadata.json
```

If Java scanning was enabled, you may also see:

```text
trivy-cache/java-db/trivy-java.db
trivy-cache/java-db/metadata.json
```

Create a transfer archive:

```bash
tar -C "$PWD/trivy-cache" -czf trivy-cache.tar.gz .
sha256sum trivy-cache.tar.gz
```

Transfer `trivy-cache.tar.gz` to the offline server using your approved transfer process.

### On the offline server

Create the cache directory:

```bash
sudo install -d -m 0750 /var/cache/trivy
```

Extract the database cache:

```bash
sudo tar -xzf trivy-cache.tar.gz -C /var/cache/trivy
```

If Trivy will run as your normal user instead of root, grant that user access:

```bash
sudo chown -R "$USER":"$(id -gn)" /var/cache/trivy
```

Test the database:

```bash
trivy \
  --cache-dir /var/cache/trivy \
  image \
  --skip-db-update \
  --skip-java-db-update \
  --offline-scan \
  --skip-check-update \
  alpine:latest
```

The important options are:

- `--skip-db-update`: do not try to update `trivy-db`.
- `--skip-java-db-update`: do not try to update the Java database.
- `--skip-check-update`: do not try to download the checks bundle.
- `--offline-scan`: do not contact remote package repositories during dependency analysis.
- `--cache-dir`: use the directory containing the transferred cache.

Trivy will fail or report that the database is unavailable if the cache is missing, corrupt, incompatible, or located somewhere other than the configured cache directory.

### Use a configuration file

Create `/etc/trivy/trivy.yaml`:

```yaml
cache:
  dir: "/var/cache/trivy"

scan:
  scanners:
    - vuln
    - secret
  offline: true

db:
  skip-update: true

java-db:
  skip-update: true

checks:
  skip-update: true
```

Then run:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  alpine:latest
```

If your installed Trivy version does not recognize one of the YAML sections, use the explicit CLI flags instead:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  alpine:latest
```

Using CLI flags is the safest approach when transferring a configuration between different Trivy versions.

## 3. Method B: Mirror databases internally

If the offline environment has an internal Harbor, GitLab Registry, Quay, or another OCI-compatible registry, mirroring the databases is usually better than manually copying cache files.

On a connected synchronization host, use a tool such as ORAS, Crane, or Regclient. The official Trivy documentation specifically describes self-hosting the OCI databases in an internal registry. [trivy](https://trivy.dev/docs/latest/guide/advanced/self-hosting/)

Conceptually, copy:

```text
ghcr.io/aquasecurity/trivy-db
ghcr.io/aquasecurity/trivy-java-db
ghcr.io/aquasecurity/trivy-checks
```

to internal locations such as:

```text
registry.internal/security/trivy-db
registry.internal/security/trivy-java-db
registry.internal/security/trivy-checks
```

For example, with ORAS:

```bash
oras cp \
  ghcr.io/aquasecurity/trivy-db:2 \
  registry.internal/security/trivy-db:2

oras cp \
  ghcr.io/aquasecurity/trivy-java-db:1 \
  registry.internal/security/trivy-java-db:1
```

Use the current checks-bundle tag or digest from the source registry rather than guessing a tag:

```bash
oras cp \
  ghcr.io/aquasecurity/trivy-checks:<tag-or-digest> \
  registry.internal/security/trivy-checks:<tag-or-digest>
```

Configure the offline server to use the internal repositories:

```bash
trivy image \
  --db-repository registry.internal/security/trivy-db:2 \
  --java-db-repository registry.internal/security/trivy-java-db:1 \
  --checks-bundle-repository registry.internal/security/trivy-checks:<tag> \
  alpine:latest
```

Alternatively, configure these repository locations in `trivy.yaml`:

```yaml
db:
  repository:
    - "registry.internal/security/trivy-db:2"

java-db:
  repository:
    - "registry.internal/security/trivy-java-db:1"

checks-bundle:
  repository: "registry.internal/security/trivy-checks:<tag>"
```

With this method, do not set `--skip-db-update` permanently. Trivy can update from the internal registry, while the synchronization process periodically imports fresh databases from the internet-connected zone.

Pay attention to OCI media types. Trivy databases do not always use ordinary container-image layer media types, so the registry and mirroring tool must preserve the original OCI artifacts correctly. [trivy](https://trivy.dev/docs/latest/guide/advanced/self-hosting/)

## 4. Run Trivy inside a container

If Trivy itself runs as a container, mount the prepared cache into the path used inside the Trivy container.

For a Trivy container scanning an image archive:

```bash
docker run --rm \
  -v "$PWD/trivy-cache:/root/.cache/trivy:rw" \
  -v "$PWD:/work:ro" \
  aquasec/trivy:<same-version> \
  image \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --input /work/application-image.tar
```

The cache must be mounted at the container’s Trivy cache path, or you can mount it elsewhere and specify it explicitly:

```bash
docker run --rm \
  -v "$PWD/trivy-cache:/trivy-cache:rw" \
  -v "$PWD:/work:ro" \
  aquasec/trivy:<same-version> \
  --cache-dir /trivy-cache \
  image \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --input /work/application-image.tar
```

To scan an image in the host Docker Engine, also mount the Docker socket:

```bash
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$PWD/trivy-cache:/root/.cache/trivy:rw" \
  aquasec/trivy:<same-version> \
  image \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  nginx:latest
```

Access to `/var/run/docker.sock` is highly privileged. A safer air-gapped design is often:

1. Build the image in the connected environment.
2. Export it with `docker save`.
3. Transfer the image archive and Trivy database cache.
4. Scan the archive with `--input`.

For example:

```bash
docker save -o application-image.tar registry.internal/team/application:1.0
```

Then on the offline server:

```bash
trivy image \
  --cache-dir /var/cache/trivy \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --input application-image.tar
```

## 5. Recommended update workflow

An offline database is only as current as the last approved transfer. A practical workflow is:

```text
Internet-connected sync host
        │
        ├── Update trivy-db
        ├── Update trivy-java-db if required
        ├── Update trivy-checks if required
        ├── Verify checksums/signatures
        │
        └── Transfer cache archive or OCI artifacts
                │
                ▼
Air-gapped server
        │
        ├── Install the matching Trivy version
        ├── Import the cache
        ├── Scan local images or image archives
        └── Use --skip-db-update and --offline-scan
```

Use the cache method when the offline server has no registry access at all. Use the internal-registry method when the server can access an internal OCI registry; it is easier to update and scale across multiple servers.

Remember that `--offline-scan` prevents external dependency lookups but does not make a stale vulnerability database current. For vulnerability scanning, regularly import a fresh `trivy-db`; otherwise, the scan can complete successfully while still missing recently published vulnerabilities.
