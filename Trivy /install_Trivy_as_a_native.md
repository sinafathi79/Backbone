For a Linux server, the simplest production setup is to install Trivy as a native package from Aqua Security’s official APT or RPM repository, then use a version-controlled `trivy.yaml` file for common CLI settings. You do not need to run `trivy server` for a single server; standalone CLI mode is sufficient.

## 1. Install Trivy

The official installation methods include Debian/Ubuntu packages, RHEL/CentOS RPM packages, release binaries, install scripts, and official container images. Community packages also exist for distributions such as Arch and openSUSE. [trivy](https://trivy.dev/docs/latest/getting-started/installation/)

### Ubuntu or Debian

Use the official APT repository:

```bash
sudo apt-get update
sudo apt-get install -y wget gnupg

wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] \
https://aquasecurity.github.io/trivy-repo/deb generic main" \
  | sudo tee /etc/apt/sources.list.d/trivy.list > /dev/null

sudo apt-get update
sudo apt-get install -y trivy
```

Verify:

```bash
trivy --version
```

The official repository method is preferable on a long-lived Ubuntu server because normal APT update mechanisms can manage future Trivy updates. For reproducible CI/CD environments, pinning a specific release binary is often better.

### RHEL, CentOS, Rocky or AlmaLinux

Create the official RPM repository:

```bash
sudo tee /etc/yum.repos.d/trivy.repo > /dev/null <<'EOF'
[trivy]
name=Trivy repository
baseurl=https://aquasecurity.github.io/trivy-repo/rpm/releases/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://aquasecurity.github.io/trivy-repo/rpm/public.key
EOF
```

Install Trivy:

```bash
sudo dnf clean all
sudo dnf makecache
sudo dnf install -y trivy
```

On older systems, use `yum` instead of `dnf`:

```bash
sudo yum install -y trivy
```

### Release binary

A release binary is useful when you need exact version control, offline installation, or do not want to configure an OS package repository.

First choose the version and architecture from the official GitHub release page. Then download the corresponding archive. For a 64-bit Intel/AMD Linux server, the pattern is:

```bash
VERSION=v<version>

curl -fL -o trivy.tar.gz \
  "https://github.com/aquasecurity/trivy/releases/download/${VERSION}/trivy_${VERSION#v}_Linux-64bit.tar.gz"

tar -xzf trivy.tar.gz trivy
sudo install -m 0755 trivy /usr/local/bin/trivy

trivy --version
```

For ARM64, use the ARM64 release asset instead of `Linux-64bit`.

In production, verify the checksum or signature published with the release before installing the binary.

### Official container image

You can run Trivy without installing a host binary:

```bash
docker run --rm \
  aquasec/trivy:<pinned-version> \
  --version
```

To scan an image stored in the host Docker Engine, mount both the Docker socket and a persistent Trivy cache:

```bash
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v trivy-cache:/root/.cache \
  aquasec/trivy:<pinned-version> \
  image nginx:latest
```

The Docker socket provides broad control over the Docker daemon, so treat this container as a privileged security tool. If possible, scan images directly from a registry instead of mounting `/var/run/docker.sock`. Aqua’s documentation also recommends mounting a persistent cache when using the official container image. [trivy](https://trivy.dev/docs/latest/getting-started/installation/)

## 2. Configure the CLI

Trivy can be configured in three ways, with this precedence:

1. Command-line flags have the highest priority.
2. Environment variables override the configuration file.
3. `trivy.yaml` provides default configuration. [trivy](https://trivy.dev/docs/latest/configuration/)

By default, Trivy looks for `trivy.yaml` in the current directory. For a server-wide configuration, keep the file under `/etc/trivy` and explicitly pass it with `--config`. [trivy](https://trivy.dev/docs/latest/guide/references/configuration/config-file/)

Create the configuration directory:

```bash
sudo install -d -m 0755 /etc/trivy
sudo install -d -m 0755 /var/cache/trivy
```

Create `/etc/trivy/trivy.yaml`:

```yaml
# /etc/trivy/trivy.yaml

cache:
  dir: "/var/cache/trivy"

db:
  no-progress: true
  repository:
    - "mirror.gcr.io/aquasec/trivy-db:2"
    - "ghcr.io/aquasecurity/trivy-db:2"

scan:
  scanners:
    - vuln
    - secret
  parallel: 5
  offline: false

vulnerability:
  ignore-unfixed: false
  severity-source:
    - auto

severity:
  - HIGH
  - CRITICAL

format: table
timeout: 10m0s
ignorefile: "/etc/trivy/.trivyignore"
exit-code: 0
```

Run Trivy with this configuration:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image nginx:latest
```

The configuration keys correspond to CLI flags. For example:

| YAML setting | Equivalent CLI option |
|---|---|
| `cache.dir` | `--cache-dir` |
| `scan.scanners` | `--scanners` |
| `severity` | `--severity` |
| `vulnerability.ignore-unfixed` | `--ignore-unfixed` |
| `format` | `--format` |
| `timeout` | `--timeout` |
| `exit-code` | `--exit-code` |
| `ignorefile` | `--ignorefile` |

The current Trivy configuration schema includes settings for cache, databases, image sources, Kubernetes, registry authentication, scanning, reporting, licenses, secrets, and misconfiguration checks. [trivy](https://trivy.dev/docs/latest/guide/references/configuration/config-file/)

### File permissions

If normal users should run Trivy without `sudo`, make the cache writable by the intended user:

```bash
sudo chown -R "$USER":"$(id -gn)" /var/cache/trivy
```

Alternatively, omit `cache.dir` and allow Trivy to use the user’s default cache directory, normally under the user’s home directory.

Do not make the cache directory world-writable:

```bash
sudo chmod 0750 /var/cache/trivy
```

### Environment variables

Any CLI option can generally be represented as an environment variable by:

- Adding the `TRIVY_` prefix.
- Converting letters to uppercase.
- Replacing hyphens with underscores.

Examples:

```bash
export TRIVY_CACHE_DIR=/var/cache/trivy
export TRIVY_TIMEOUT=10m
export TRIVY_SEVERITY=HIGH,CRITICAL
export TRIVY_EXIT_CODE=1
```

Command-line flags still override these values.

## 3. Configure Docker access

### Local Docker Engine

Check that the current user can access Docker:

```bash
docker ps
```

Then force Trivy to use the local Docker source:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --image-src docker \
  nginx:latest
```

If `docker ps` works only with `sudo`, Trivy will also generally need to be run with `sudo`:

```bash
sudo trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --image-src docker \
  nginx:latest
```

Adding a user to the `docker` group avoids `sudo`, but membership in that group is effectively privileged because it grants control over the Docker daemon.

### Rootless Docker

For rootless Docker, point Trivy to the user’s Docker socket:

```bash
trivy image \
  --docker-host unix:///path/to/rootless/docker.sock \
  nginx:latest
```

The exact socket path depends on the user and systemd configuration. Check it with:

```bash
echo "$DOCKER_HOST"
docker context ls
docker info
```

You can also configure it in YAML:

```yaml
image:
  docker:
    host: "unix:///path/to/rootless/docker.sock"
```

### Remote or private registries

If the image is not stored locally, scan it directly:

```bash
trivy image registry.example.com/team/application:1.2.3
```

For a private registry, authenticate using:

```bash
cat registry-password.txt | \
  trivy registry login \
  --username myuser \
  --password-stdin \
  registry.example.com
```

Then scan:

```bash
trivy image registry.example.com/team/application:1.2.3
```

`trivy registry login` stores credentials through the Docker configuration mechanism and is preferable to putting passwords directly in command-line arguments. [trivy](https://trivy.dev/docs/latest/advanced/private-registries/)

For reproducible scans, prefer an image digest:

```bash
trivy image \
  registry.example.com/team/application@sha256:<digest>
```

## 4. Initialize and update databases

The first vulnerability scan normally downloads the vulnerability database. You can pre-download it without scanning an image:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --download-db-only
```

Trivy can also download the Java database when Java dependency scanning is required:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --download-java-db-only
```

The database must be refreshed periodically. The `--skip-db-update`, `--skip-java-db-update`, and `--skip-check-update` options are intended for controlled or offline environments, not for normal daily scanning. [trivy](https://trivy.dev/docs/latest/configuration/db/)

For an air-gapped server, download the databases on an internet-connected machine, transfer the cache or database artifacts, and run with an appropriate offline configuration:

```yaml
scan:
  offline: true

db:
  skip-update: true
```

Do not enable offline mode unless you have an operational process for refreshing the databases.

To remove cached data:

```bash
trivy clean --scan-cache
trivy clean --vuln-db
trivy clean --all
```



## 5. Use the configured CLI

### Basic image scan

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --image-src docker \
  nginx:latest
```

Container image scanning enables vulnerability and secret scanners by default. The scanners can be controlled with `--scanners`; supported values include `vuln`, `misconfig`, `secret`, and `license`. [trivy](https://trivy.dev/docs/latest/guide/configuration/others/)

### Scan only vulnerabilities

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --scanners vuln \
  nginx:latest
```

### Scan vulnerabilities and secrets

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --scanners vuln,secret \
  nginx:latest
```

### Include license scanning

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --scanners vuln,secret,license \
  nginx:latest
```

### Scan the Dockerfile separately

Image scanning examines the built image. Scan the Dockerfile and surrounding IaC separately:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  config \
  .
```

### Produce JSON for automation

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --format json \
  --output trivy-image-report.json \
  nginx:latest
```

### Fail a CI/CD job

By default, Trivy returns exit code `0` even when findings exist. Set a non-zero exit code explicitly when using it as a CI/CD gate. [trivy](https://trivy.dev/docs/latest/guide/configuration/others/)

For example, fail on high or critical vulnerabilities:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  nginx:latest
```

To fail only when a fixed remediation is available:

```bash
trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --severity HIGH,CRITICAL \
  --ignore-unfixed \
  --exit-code 1 \
  nginx:latest
```

Be aware that `--ignore-unfixed` hides vulnerabilities for which no fixed version is currently available. It is useful for enforcement policies, but it should not replace a complete vulnerability report.

### Ignore findings carefully

Create `/etc/trivy/.trivyignore`:

```text
# Add reviewed vulnerability IDs here, one per line.
# Example:
# CVE-YYYY-NNNN
```

Use an actual reviewed CVE or advisory ID in place of the placeholder. Trivy supports both `.trivyignore` and `.trivyignore.yaml`; filtering should be documented with a reason, owner, and expiration date in your operational process. [trivy](https://trivy.dev/docs/latest/configuration/filtering/)

## Recommended server layout

A practical layout is:

```text
/etc/trivy/trivy.yaml       # Shared CLI defaults
/etc/trivy/.trivyignore      # Reviewed suppressions, if required
/var/cache/trivy/            # Vulnerability and scan cache
/usr/bin/trivy               # APT/RPM installation
```

A good initial test sequence is:

```bash
trivy --version

trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --download-db-only

trivy \
  --config /etc/trivy/trivy.yaml \
  image \
  --image-src docker \
  nginx:latest
```

For a single Linux server, this standalone arrangement is normally enough. Add Trivy client/server mode only when multiple machines or CI runners need to share a centrally maintained database and scanning service.
