Imagine we are in an environment without internet and we installed Trivy with Docker.And now we want to scan the containers and generate output or report from each container
Here both trivy databases are in Docker

```text
$REGISTRY/aquasecurity/trivy-db:2
$REGISTRY/aquasecurity/trivy-java-db:1
```

The important distinction is that these must be available through an OCI/Docker registry. Trivy does not use a database merely because `aquasec/trivy-db:2` appears in the local `docker images` output. The `--db-repository` and `--java-db-repository` options expect registry locations. [trivy](https://trivy.dev/docs/v0.58/guide/configuration/db/)

## 1. Prepare the internal registry

Your internal registry should contain:

```text
registry.internal/aquasecurity/trivy-db:2
registry.internal/aquasecurity/trivy-java-db:1
registry.internal/aquasec/trivy:0.58.0
registry.internal/team/application:<tag>
```

For example:

```bash
docker login "$REGISTRY"
```

The database artifacts should be mirrored using an OCI-compatible tool such as ORAS, Crane, or Regclient. Trivy databases are OCI artifacts and should not be treated as ordinary application containers. [trivy](https://trivy.dev/docs/latest/guide/advanced/self-hosting/)

Conceptually, the synchronization process is:

```text
Internet-connected host
        │
        ├── Pull trivy-db:2
        ├── Pull trivy-java-db:1
        ├── Pull trivy:0.58.0
        │
        └── Push them to the internal registry
```

For example, the internal database repositories should be reachable with:

```bash
docker pull "$REGISTRY/aquasecurity/trivy-db:2"
docker pull "$REGISTRY/aquasecurity/trivy-java-db:1"
```

If these commands work from the Jenkins environment, Trivy should also be able to retrieve them, provided that its registry credentials and CA certificates are configured correctly.

## 2. Recommended Jenkins command

Define a persistent cache directory on the Jenkins host:

```bash
export TRIVY_CACHE=/var/lib/jenkins/trivy-cache
mkdir -p "$TRIVY_CACHE"
```

A corrected version of your command is:

```bash
docker run --rm \
  -v "${WORKSPACE}:/app:rw" \
  -v "${TRIVY_CACHE}:/root/.cache/trivy:rw" \
  -v "${HOME}/.docker:/root/.docker:ro" \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --db-repository "${REGISTRY}/aquasecurity/trivy-db:2" \
  --java-db-repository "${REGISTRY}/aquasecurity/trivy-java-db:1" \
  --scanners vuln,secret \
  --format json \
  --output /app/trivy.json \
  "${REGISTRY}/${IMAGE}:${CI_COMMIT_SHORT_SHA}"
```

This command:

- Runs Trivy from your internal registry.
- Uses the internal `trivy-db:2`.
- Uses the internal `trivy-java-db:1`.
- Stores the Trivy cache outside the temporary container.
- Uses the Jenkins workspace for the report.
- Scans vulnerabilities and secrets.
- Creates `/app/trivy.json`, which becomes `${WORKSPACE}/trivy.json` on the Jenkins host.

Trivy supports alternative database repositories through `--db-repository` and `--java-db-repository`; multiple repository values can also be specified as fallbacks. [trivy](https://trivy.dev/docs/v0.58/guide/configuration/db/)

## 3. Registry authentication

The following mount makes the host Docker configuration available inside the Trivy container:

```bash
-v "${HOME}/.docker:/root/.docker:ro"
```

Before the Jenkins job, authenticate as the Jenkins user:

```bash
docker login "$REGISTRY"
```

Verify that the credential file exists:

```bash
cat "$HOME/.docker/config.json"
```

Do not print this file in Jenkins logs because it may contain registry credentials.

Alternatively, perform Trivy registry login inside a persistent configuration directory:

```bash
mkdir -p "$TRIVY_DOCKER_CONFIG"

cat "$REGISTRY_PASSWORD_FILE" | \
docker run --rm -i \
  -e DOCKER_CONFIG=/root/.docker \
  -v "$TRIVY_DOCKER_CONFIG:/root/.docker" \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  registry login \
  --username "$REGISTRY_USERNAME" \
  --password-stdin \
  "$REGISTRY"
```

Then use the same configuration directory during scanning:

```bash
docker run --rm \
  -v "${WORKSPACE}:/app:rw" \
  -v "${TRIVY_CACHE}:/root/.cache/trivy:rw" \
  -v "${TRIVY_DOCKER_CONFIG}:/root/.docker:ro" \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --db-repository "${REGISTRY}/aquasecurity/trivy-db:2" \
  --java-db-repository "${REGISTRY}/aquasecurity/trivy-java-db:1" \
  --format json \
  --output /app/trivy.json \
  "${REGISTRY}/${IMAGE}:${CI_COMMIT_SHORT_SHA}"
```

Trivy’s registry login command stores authentication using Docker’s registry configuration mechanism. [trivy](https://trivy.dev/docs/latest/guide/references/configuration/cli/trivy_registry_login/)

## 4. Do you need the Docker socket?

In your command, the target image is:

```text
$REGISTRY/$IMAGE:$CI_COMMIT_SHORT_SHA
```

That means Trivy is scanning the image from the internal registry. In this case, you normally do **not** need:

```bash
-v /var/run/docker.sock:/var/run/docker.sock
```

Use this simpler command for an image stored in the registry:

```bash
docker run --rm \
  -v "${WORKSPACE}:/app:rw" \
  -v "${TRIVY_CACHE}:/root/.cache/trivy:rw" \
  -v "${HOME}/.docker:/root/.docker:ro" \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --db-repository "${REGISTRY}/aquasecurity/trivy-db:2" \
  --java-db-repository "${REGISTRY}/aquasecurity/trivy-java-db:1" \
  --scanners vuln,secret \
  --format json \
  --output /app/trivy.json \
  "${REGISTRY}/${IMAGE}:${CI_COMMIT_SHORT_SHA}"
```

You need the Docker socket only when Trivy must scan an image stored in the local Docker Engine:

```bash
docker run --rm \
  -v "${WORKSPACE}:/app:rw" \
  -v "${TRIVY_CACHE}:/root/.cache/trivy:rw" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --image-src docker \
  --db-repository "${REGISTRY}/aquasecurity/trivy-db:2" \
  --java-db-repository "${REGISTRY}/aquasecurity/trivy-java-db:1" \
  --format json \
  --output /app/trivy.json \
  "${IMAGE}:${CI_COMMIT_SHORT_SHA}"
```

Mounting the Docker socket grants significant control over the Docker daemon, so avoid it when registry scanning is sufficient.

## 5. Completely offline scan with preloaded cache

If the Jenkins server cannot even reach the internal registry during the scan, database repository flags alone are not enough. Trivy must already have the databases in its cache.

On a connected preparation machine:

```bash
mkdir -p trivy-cache

docker run --rm \
  -v "$PWD/trivy-cache:/root/.cache/trivy" \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --db-repository "${REGISTRY}/aquasecurity/trivy-db:2" \
  --download-db-only
```

For Java images:

```bash
docker run --rm \
  -v "$PWD/trivy-cache:/root/.cache/trivy" \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --java-db-repository "${REGISTRY}/aquasecurity/trivy-java-db:1" \
  --download-java-db-only
```

Transfer the complete `trivy-cache` directory to Jenkins and mount it:

```bash
docker run --rm \
  --network none \
  -v "${WORKSPACE}:/app:rw" \
  -v "${TRIVY_CACHE}:/root/.cache/trivy:rw" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --image-src docker \
  --skip-db-update \
  --skip-java-db-update \
  --skip-check-update \
  --offline-scan \
  --scanners vuln,secret \
  --format json \
  --output /app/trivy.json \
  "${IMAGE}:${CI_COMMIT_SHORT_SHA}"
```

Use `--skip-db-update` and `--skip-java-db-update` only when the required databases are already present in the mounted cache. If the cache is missing or stale, the scan will either fail or produce results based on the last imported database snapshot. Trivy’s air-gap documentation recommends copying the complete cache, including database metadata, rather than only copying the database file. [trivy](https://trivy.dev/docs/latest/guide/advanced/self-hosting/)

## 6. Fail Jenkins on findings

To generate the report and fail the Jenkins step for high or critical vulnerabilities:

```bash
docker run --rm \
  -v "${WORKSPACE}:/app:rw" \
  -v "${TRIVY_CACHE}:/root/.cache/trivy:rw" \
  -v "${HOME}/.docker:/root/.docker:ro" \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --db-repository "${REGISTRY}/aquasecurity/trivy-db:2" \
  --java-db-repository "${REGISTRY}/aquasecurity/trivy-java-db:1" \
  --scanners vuln,secret \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  --format json \
  --output /app/trivy.json \
  "${REGISTRY}/${IMAGE}:${CI_COMMIT_SHORT_SHA}"
```

`--exit-code 1` causes the Docker command, and therefore the Jenkins step, to return a failure when matching findings exist. The JSON report is still written before the command exits. Trivy supports JSON and other report formats through `--format` and `--output`. [trivy](https://trivy.dev/docs/latest/configuration/reporting/)

The most suitable command for your exact internal-registry setup is therefore:

```bash
docker run --rm \
  -v "${WORKSPACE}:/app:rw" \
  -v "${TRIVY_CACHE}:/root/.cache/trivy:rw" \
  -v "${HOME}/.docker:/root/.docker:ro" \
  "${REGISTRY}/aquasec/trivy:0.58.0" \
  image \
  --db-repository "${REGISTRY}/aquasecurity/trivy-db:2" \
  --java-db-repository "${REGISTRY}/aquasecurity/trivy-java-db:1" \
  --scanners vuln,secret \
  --format json \
  --output /app/trivy.json \
  "${REGISTRY}/${IMAGE}:${CI_COMMIT_SHORT_SHA}"
```
