# Kind (Kubernetes in Docker) + Ingress

This project creates a local Kubernetes cluster using **Kind** (Kubernetes in Docker) and deploys an NGINX ingress controller with a sample application and ingress rule.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Create Cluster

```bash
kind create cluster --config kind-config.yaml