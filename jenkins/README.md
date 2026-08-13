# Kubernetes

Kubernetes (K8s) is an open-source system for automating deployment, scaling, and management of containerized applications.

A Kubernetes cluster adds a new automation layer to Jenkins. Kubernetes makes sure that resources are used effectively and that your servers and underlying infrastructure are not overloaded. Kubernetes' ability to orchestrate container deployment ensures that Jenkins always has the right amount of resources available.

Hosting Jenkins on a Kubernetes Cluster is beneficial for Kubernetes-based deployments and dynamic container-based scalable Jenkins agents.

Several strategies for such setup and maintenance are explored below, including:

 -  Direct use of kubectl and YAML files to configure certain aspects of the deployment.

 -  Use of the helm tool and Helm Chart files to manage a whole ecosystem. For example, both the controller AND a population of agents where actual work happens.

 -  Further use of the Jenkins Operator to manage operations for Jenkins on Kubernetes in the cluster.


