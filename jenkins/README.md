# Jenkins on Kubernetes

A production-oriented Jenkins deployment on a single-node K3s Kubernetes cluster.

This project is intended for Kubernetes learning and testing, while following patterns that can be extended to production environments.

## Architecture

```text
                         Client
                           |
                     HTTPS :443
                           |
                           v
                 +-------------------+
                 | ingress-nginx      |
                 | TLS termination   |
                 +---------+---------+
                           |
                      HTTP :8080
                           |
                           v
                 +-------------------+
                 | Jenkins Service   |
                 | ClusterIP :8080   |
                 +---------+---------+
                           |
                           v
                 +-------------------+
                 | Jenkins Pod       |
                 | Jenkins :8080     |
                 +---------+---------+
                           |
                           v
                 +-------------------+
                 | PersistentVolume  |
                 | /var/jenkins_home |
                 +-------------------+

                 cert-manager
                      |
                      v
                TLS Certificate
                      |
                      v
                  TLS Secret
                      |
                      v
                 ingress-nginx
```

## Kubernetes resources

The deployment contains the following resources:

* Namespace
* ServiceAccount
* RBAC
* PersistentVolumeClaim
* Deployment
* Service
* Ingress
* cert-manager Issuer
* cert-manager Certificate

### Namespace

All Jenkins resources are isolated in the `jenkins` namespace.

### ServiceAccount / RBAC

Jenkins runs using a dedicated ServiceAccount instead of the default ServiceAccount.

RBAC permissions should follow the principle of least privilege.

### Storage

Jenkins stores its persistent data in:

```text
/var/jenkins_home
```

The directory is backed by a PersistentVolumeClaim.

This is important because Jenkins contains persistent state such as:

* Jobs
* Plugins
* Users
* Configuration
* Credentials
* Build metadata

The Pod filesystem should not be treated as permanent storage.

### Deployment

The Deployment manages the Jenkins Pod and ensures that the desired number of replicas is running.

For this single-node installation:

```text
replicas: 1
```

Jenkins is stateful, so increasing replicas does not automatically make Jenkins highly available.

### Service

The Service provides a stable internal endpoint for Jenkins:

```text
jenkins.jenkins.svc.cluster.local:8080
```

The Service selects Pods using the Jenkins Pod labels.

### Ingress

The Ingress exposes Jenkins externally using a hostname:

```text
jenkins.example.local
```

Traffic flow:

```text
Client
  |
  v
Ingress
  |
  v
Jenkins Service
  |
  v
Jenkins Pod
```

### TLS

cert-manager manages the TLS certificate.

For development, a self-signed certificate may be used.

For production, the Issuer should normally be replaced with an appropriate trusted CA or ACME configuration such as Let's Encrypt.

---

## Prerequisites

The following components must already be available in the cluster:

* K3s
* kubectl
* ingress-nginx
* cert-manager

Verify the cluster:

```bash
kubectl get nodes
```

Verify ingress-nginx:

```bash
kubectl get pods -n ingress-nginx
```

Verify cert-manager:

```bash
kubectl get pods -n cert-manager
```

---

## Deploy Jenkins

Apply the resources in order:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f serviceaccount.yaml
kubectl apply -f rbac.yaml
kubectl apply -f pvc.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f issuer.yaml
kubectl apply -f certificate.yaml
kubectl apply -f ingress.yaml
```

Check the resources:

```bash
kubectl get all -n jenkins
```

Check persistent storage:

```bash
kubectl get pvc -n jenkins
```

Check the certificate:

```bash
kubectl get certificate -n jenkins
```

Check the Ingress:

```bash
kubectl get ingress -n jenkins
```

---

## Jenkins initial admin password

Wait until the Jenkins Pod is running:

```bash
kubectl get pods -n jenkins
```

Then retrieve the initial admin password:

```bash
kubectl exec -n jenkins deployment/jenkins -- \
  cat /var/jenkins_home/secrets/initialAdminPassword
```

Use this password on the Jenkins initial setup page.

---

## Local DNS

For local testing, add the Ingress IP address to `/etc/hosts`.

Example:

```text
192.168.1.100 jenkins.example.local
```

Then access:

```text
https://jenkins.example.local
```

For production, use real DNS instead of `/etc/hosts`.

---

## Troubleshooting

### Check Pods

```bash
kubectl get pods -n jenkins -o wide
```

### Check Pod events

```bash
kubectl describe pod -n jenkins <pod-name>
```

### Check Jenkins logs

```bash
kubectl logs -n jenkins deployment/jenkins
```

### Check Service

```bash
kubectl get service -n jenkins
```

### Check Service endpoints

```bash
kubectl get endpoints -n jenkins
```

### Check Ingress

```bash
kubectl describe ingress jenkins -n jenkins
```

### Check certificate

```bash
kubectl describe certificate jenkins-tls -n jenkins
```

### Check cert-manager logs

```bash
kubectl logs -n cert-manager deployment/cert-manager
```

---

## Test Jenkins without Ingress

To isolate Ingress problems from Jenkins problems:

```bash
kubectl port-forward -n jenkins service/jenkins 8080:8080
```

Then open:

```text
http://localhost:8080
```

If this works but the Ingress does not, Jenkins and the Service are probably working and the problem is somewhere in the Ingress/DNS/TLS layer.

---

## Production considerations

This project is suitable as a learning and small-environment deployment, but additional work is required before using Jenkins for a critical production workload.

Consider:

* Pinning Jenkins image versions
* Resource requests and limits
* Readiness and liveness probes
* Pod security settings
* Least-privilege RBAC
* NetworkPolicies
* Reliable persistent storage
* Persistent-volume backups
* Disaster recovery
* TLS certificate automation
* External DNS
* Secret management
* Monitoring and logging
* Jenkins backup strategy
* Jenkins upgrade strategy
* Node failure handling
* High availability requirements

A single-node K3s cluster is inherently a single point of failure.

---

## Future improvements

The next iteration should introduce environment-specific configuration.

Recommended structure:

```text
base/
overlays/
├── development/
├── staging/
└── production/
```

Use Kustomize to manage differences such as:

* Hostnames
* Storage configuration
* TLS configuration
* Resource limits
* Environment variables
* Replicas
* Environment-specific settings

Sensitive values should be stored using Kubernetes Secrets or a dedicated external secret-management solution rather than committed to Git.

---

## Useful commands

```bash
kubectl get all -n jenkins
kubectl get pvc -n jenkins
kubectl get ingress -n jenkins
kubectl get certificate -n jenkins
kubectl get secret -n jenkins

kubectl logs -n jenkins deployment/jenkins

kubectl describe pod -n jenkins <pod-name>

kubectl exec -n jenkins deployment/jenkins -- \
  cat /var/jenkins_home/secrets/initialAdminPassword
```

---

## Learning objectives

This project demonstrates the following Kubernetes concepts:

```text
Namespace
   ↓
ServiceAccount
   ↓
RBAC
   ↓
PersistentVolumeClaim
   ↓
Deployment
   ↓
Pod
   ↓
Service
   ↓
Ingress
   ↓
TLS
   ↓
cert-manager
```

The next stage is to introduce **ConfigMaps, Secrets, Kustomize, and environment-specific overlays** so the same Jenkins application can be deployed to development, staging, and production with different configuration.

