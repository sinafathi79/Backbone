# Trivy
Trivy is an open-source, command-line security scanner for container images, filesystems, Git repositories, virtual-machine images, Kubernetes environments, and infrastructure-as-code. It combines several security functions—vulnerability detection, misconfiguration analysis, secret detection, license scanning, and SBOM generation—into one tool. [github](https://github.com/aquasecurity/trivy)

For your use case, the important command is:

```bash
trivy image IMAGE_NAME
```

For example:

```bash
trivy image nginx:1.27
```

## What Trivy is

Trivy performs mostly **static analysis**. It reads an image, filesystem, manifest, package database, lock file, or configuration file; it does not need to start the container or execute the application.

Its CLI follows this general structure:

```text
trivy <target> [options] <subject>
```

Examples:

```bash
trivy image nginx:1.27
trivy fs ./my-project
trivy config ./terraform
trivy rootfs /mnt/server-root
trivy k8s --report summary
trivy sbom application.cdx.json
```

A useful distinction is:

- **Target**: where Trivy looks, such as an image, filesystem, or Kubernetes cluster.
- **Scanner**: what Trivy looks for, such as vulnerabilities or secrets.
- **Subject**: the specific object being scanned, such as `nginx:1.27`, a directory, or a cluster context.

Trivy’s four primary scanners are:

1. Vulnerability scanner.
2. Misconfiguration scanner.
3. Secret scanner.
4. License scanner.

SBOM is not technically a scanner; it is an inventory/reporting format and can also be provided as an input to Trivy. [trivy](https://trivy.dev/docs/latest/references/terminology/)

## How it works

### Standalone architecture

The normal standalone workflow is conceptually:

```text
Target
  │
  ├── Image/Filesystem/Repository/Kubernetes reader
  │
  ├── Package and configuration analyzers
  │       ├── OS package analyzer
  │       ├── Language dependency analyzer
  │       ├── Secret analyzer
  │       └── IaC/configuration analyzer
  │
  ├── Component inventory / SBOM
  │
  ├── Vulnerability databases and security rules
  │
  ├── Matching, severity and filtering
  │
  └── Table, JSON, SARIF, SBOM or other report
```

The main stages are:

1. **Resolve the target**

   For an image, Trivy searches supported image sources. By default, it can look in the local Docker Engine, containerd, Podman, and then a container registry. It also supports image tar archives and OCI image layouts. [trivy](https://trivy.dev/docs/latest/guide/target/container_image/)

2. **Read the artifact**

   For a container image, Trivy reads:

   - Image manifests.
   - Image configuration.
   - Layer contents.
   - OS package databases.
   - Language-specific package files.
   - Environment variables and image metadata.
   - Embedded configuration and secret-bearing files.

   It does not normally run the image. Trivy treats the image as a collection of files, layers, metadata, and package information.

3. **Build an inventory**

   Trivy identifies installed components, including operating-system packages such as `dpkg`, `rpm`, and `apk` packages, plus application dependencies from ecosystems such as Python, Node.js, Java, Ruby, Go, Rust, PHP, .NET, and others. [trivy](https://trivy.dev/docs/latest/scanner/vulnerability/)

   This inventory is effectively an SBOM-like representation of the software found in the target.

4. **Match components against databases**

   Trivy compares discovered package names and versions against vulnerability information. It uses OS-vendor advisories where available. This is important for distributions such as Red Hat and Debian because vendors may backport security fixes without changing the upstream software version. [trivy](https://trivy.dev/docs/latest/scanner/vulnerability/)

5. **Run security rules**

   Misconfiguration checks are implemented primarily as Rego-based rules. The checks bundle contains rules for technologies such as Dockerfiles, Kubernetes, Terraform, CloudFormation, Helm, Azure ARM, and Ansible. [trivy](https://trivy.dev/docs/latest/scanner/misconfiguration/)

6. **Generate a report**

   Results can be displayed as a table or exported to formats such as JSON, SARIF, CycloneDX, SPDX, and other supported formats. This makes Trivy suitable for local administration, CI/CD pipelines, vulnerability dashboards, and policy gates.

### Databases, rules and cache

Trivy downloads and maintains several external assets:

| Asset | Purpose |
|---|---|
| Trivy vulnerability database | Vulnerability information for operating-system and application packages. |
| Java index database | Helps identify Java libraries inside JAR, WAR, PAR, and EAR artifacts. |
| Checks bundle | Rego-based misconfiguration rules. |
| VEX repositories | Information indicating whether a vulnerability is applicable or exploitable. |
| Scan cache | Previously analyzed package and layer information used to accelerate future scans. |

The vulnerability database and other assets are distributed through OCI registries and stored locally in Trivy’s cache directory. For container images, the scan cache can reuse analysis based on image and layer identifiers, which is particularly useful when several images share the same base layers. [trivy](https://trivy.dev/docs/latest/references/terminology/)

You should allow Trivy to update its databases regularly. An old Trivy binary with an old vulnerability database can produce incomplete results.

### Client/server architecture

Trivy also supports client/server mode:

```text
Trivy client  ─────HTTP/HTTPS─────>  Trivy server
     │                                  │
     │                                  ├── Vulnerability database
     │                                  ├── Database updates
     │                                  └── Vulnerability/license matching
     │
     ├── Image/file analysis
     ├── Secret scanning
     └── Misconfiguration scanning
```

The server maintains the vulnerability database, so multiple clients do not need to download the same database independently. The server can update the database in the background. [trivy](https://trivy.dev/docs/latest/guide/references/modes/client-server/)

The current client/server behavior is important:

| Scanner | Usually executed by |
|---|---|
| Vulnerability | Server |
| License | Server |
| Misconfiguration | Client |
| Secret | Client |

Misconfiguration and secret scanning remain on the client side so that sensitive source files and secrets do not need to be sent to the Trivy server. [trivy](https://trivy.dev/docs/latest/guide/references/modes/client-server/)

For one server scanning its own Docker images, standalone mode is normally simpler. Client/server mode becomes useful when many CI runners, hosts, or scanning locations share one centrally maintained database.

## What Trivy scans for

### Vulnerabilities

The vulnerability scanner identifies known vulnerabilities in:

- Operating-system packages.
- Language-specific dependencies.
- Package manager artifacts and lock files.
- Some Go and Rust binaries with embedded module information.
- Some non-packaged software when an SBOM or embedded component metadata is available.
- Kubernetes control-plane and node components when Kubernetes scanning is used.

Trivy reports information such as:

- CVE or advisory identifier.
- Package name.
- Installed version.
- Fixed version, if available.
- Severity.
- Vulnerability title and description.
- Severity source.
- Affected image layer, where applicable.

The result is not proof that the application is exploitable. It means that the detected component/version matches a known security advisory. Trivy’s default detection priority favors precision and tries to reduce false positives; a comprehensive mode can broaden detection at the cost of more noise. [trivy](https://trivy.dev/docs/latest/scanner/vulnerability/)

### Misconfigurations

The misconfiguration scanner checks configuration and IaC against security rules and best practices.

Examples include:

- Dockerfile using a mutable or unpinned base image.
- Dockerfile running as `root`.
- Missing Docker `HEALTHCHECK`.
- Kubernetes containers allowing privilege escalation.
- Kubernetes workloads running as root.
- Excessive Linux capabilities.
- Unsafe `hostPath` mounts.
- Terraform resources with public exposure.
- Cloud storage without encryption or access restrictions.
- Weak CloudFormation, Helm, Azure ARM, or Ansible configuration.

For IaC files, use:

```bash
trivy config ./infrastructure
```

Misconfiguration scanning is not enabled by default for the normal `image`, `fs`, and `repo` commands. You can explicitly enable it with:

```bash
trivy image --scanners vuln,misconfig,secret IMAGE_NAME
```



For a Docker image, image configuration can also be scanned separately:

```bash
trivy image --image-config-scanners misconfig IMAGE_NAME
```

Trivy converts relevant image configuration or history into a form that can be checked as Dockerfile-like configuration. [trivy](https://trivy.dev/docs/latest/guide/target/container_image/)

### Secrets

The secret scanner searches for exposed sensitive data, including:

- Cloud access keys.
- API tokens.
- GitHub and GitLab tokens.
- Slack tokens.
- Password-like values.
- Private keys.
- Other provider-specific credentials.

It scans plaintext files and can also inspect image configuration, environment variables, and image contents. Secret scanning is enabled by default for common image, filesystem, and repository scans. [trivy](https://trivy.dev/docs/latest/scanner/secret/)

For example, this may expose a secret:

```dockerfile
ENV AWS_SECRET_ACCESS_KEY=...
```

Even if the value is later removed in another Dockerfile layer, it may remain in the image history or an earlier layer. Therefore, Trivy findings should be treated as credential exposure: revoke and rotate the credential rather than only deleting it from the current Dockerfile.

### Licenses

The license scanner identifies licenses associated with:

- OS packages.
- Libraries installed by package managers.
- License files in the image or filesystem.

It can be useful for detecting packages under licenses that your organization does not permit. License scanning is generally disabled by default and can be enabled with:

```bash
trivy image --scanners license IMAGE_NAME
```

Trivy supports license analysis for package types such as `apk`, `apt`, `dnf`, `npm`, `pip`, and `gem`. [trivy](https://trivy.dev/docs/latest/scanner/license/)

## Trivy targets

The following are the main targets and commands:

| Target | Command | What it scans |
|---|---|---|
| Container image | `trivy image IMAGE` | Image layers, OS packages, application dependencies, secrets, and optionally image configuration and IaC content. |
| Local filesystem/project | `trivy fs PATH` | Source trees, dependency files, lock files, secrets, licenses, and optionally IaC misconfigurations. |
| Root filesystem | `trivy rootfs PATH` | A host root filesystem, unpacked server filesystem, or mounted filesystem. Useful for operating-system package and host analysis. |
| Git repository | `trivy repo URL` | A remote or local repository for dependencies, vulnerabilities, secrets, and optionally misconfigurations. |
| Virtual-machine image | `trivy vm FILE` | Local VM disk images, such as VMDK-style files, plus AWS AMIs and EBS snapshots.  [trivy](https://trivy.dev/docs/latest/guide/target/vm/) |
| Kubernetes cluster | `trivy k8s` | Kubernetes resources, workloads, image references, manifests, cluster configuration, control-plane components, node components, and security posture.  [trivy](https://trivy.dev/docs/latest/target/kubernetes/) |
| IaC/configuration | `trivy config PATH` | Dockerfiles, Kubernetes YAML, Terraform, CloudFormation, Helm, Azure ARM, Ansible, and related configuration. |
| SBOM | `trivy sbom FILE` | An existing SBOM for vulnerabilities and licenses. Supported formats include CycloneDX, SPDX, SPDX JSON, and related formats.  [trivy](https://trivy.dev/docs/latest/guide/target/sbom/) |

### Container image targets in detail

For your Docker server, `trivy image` can scan an image from:

- Local Docker Engine.
- Local containerd.
- Local Podman.
- A private or public OCI/Docker registry.
- A Docker image tar archive created with `docker save`.
- An OCI image layout.

Examples:

```bash
trivy image nginx:1.27
trivy image registry.example.com/team/app:1.4.2
trivy image registry.example.com/team/app@sha256:IMAGE_DIGEST
trivy image --input app-image.tar
```

Using an immutable digest is preferable in CI/CD because a tag such as `latest` can point to a different image later.

By default, Trivy scans the image’s file contents for vulnerabilities and secrets. It can also inspect image metadata. The current image documentation distinguishes between two image areas:

1. **Files inside image layers**
   - OS packages.
   - Application dependencies.
   - Secrets.
   - License files.
   - Embedded configuration.

2. **Image metadata/configuration**
   - Environment variables.
   - Entrypoint and command.
   - User configuration.
   - Image history.
   - Dockerfile-like instructions.

Image metadata misconfiguration and secret scanning are controlled separately with `--image-config-scanners`. [trivy](https://trivy.dev/docs/latest/guide/target/container_image/)

For multi-architecture images, specify the intended platform explicitly:

```bash
trivy image --platform linux/arm64 IMAGE_NAME
```

Otherwise, the selected platform may not be the one you intended to deploy. [trivy](https://trivy.dev/docs/latest/guide/target/container_image/)

### Kubernetes target

Kubernetes scanning is broader than simply scanning container images. Trivy separates:

- Cluster infrastructure, such as API server, kubelet, and add-ons.
- Cluster configuration, such as Roles and ClusterRoles.
- Application workloads, such as Deployments, Pods, and StatefulSets.

It scans both the referenced images and the Kubernetes resource definitions. It can also generate a Kubernetes Bill of Materials, called a KBOM. [trivy](https://trivy.dev/docs/latest/target/kubernetes/)

For continuous in-cluster scanning, the Trivy Operator is a separate Kubernetes integration. It is not required when you only want to scan Docker images on a standalone server.

## Installation types

Trivy’s official installation documentation distinguishes official installations from community-maintained installations. [trivy](https://trivy.dev/docs/latest/getting-started/installation/)

| Installation method | Best use | Important characteristics |
|---|---|---|
| Native release binary | Production servers and CI runners | Download one architecture-specific binary; easy to pin and avoids package-manager delays. |
| Debian/Ubuntu APT repository | Ubuntu and Debian servers | Official repository, package updates, and normal system package management. |
| RHEL/CentOS RPM repository | RHEL, CentOS, Rocky, AlmaLinux and similar systems | Official RPM repository and package-management integration. |
| Standalone `.deb` or `.rpm` | Offline or controlled installations | Download one package and install it manually. |
| Official install script | Quick installation | Convenient, but pin the version and review the script in controlled environments. |
| Official container image | CI jobs or systems where you do not want a host binary | Use Docker Hub, GHCR, or ECR images. Persist the cache for better performance. |
| Homebrew | Linux/macOS workstations | Official Homebrew method, usually less common for production servers. |
| Community packages | Arch, openSUSE, Nix, MacPorts, asdf, or mise | Convenient, but packaging and support are maintained by the respective community or project. |

The official container images are available from Docker Hub, GHCR, and AWS ECR. When scanning images stored in the host’s Docker Engine, the Trivy container needs access to the Docker socket and should use a persistent cache volume. [trivy](https://trivy.dev/docs/latest/getting-started/installation/)

A typical containerized invocation looks like:

```bash
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v trivy-cache:/root/.cache \
  aquasec/trivy:<pinned-version> \
  image nginx:1.27
```

Be careful with the Docker socket: access to `/var/run/docker.sock` is effectively highly privileged because a process with Docker daemon access can usually create privileged containers and access host resources. If the image is available from a registry, scanning the registry directly can avoid mounting the host Docker socket.

### Recommended method for your server

For an Ubuntu or CentOS server that locally runs Docker, I would normally choose one of these:

1. **Native APT/RPM installation** if you want standard operating-system package management.
2. **Pinned official binary** if you need strict version control in production or CI/CD.
3. **Official Trivy container** if you want no host installation and can manage Docker socket access safely.

For an initial Docker image scan, a sensible baseline is:

```bash
trivy image --scanners vuln,secret IMAGE_NAME
```

Then scan the Dockerfile separately:

```bash
trivy config .
```

This separation is usually clearer than expecting the image scan to fully evaluate the source Dockerfile. The image scan tells you what is inside the built artifact; the configuration scan tells you whether the Dockerfile and surrounding IaC are securely written.
