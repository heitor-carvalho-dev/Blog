---
title: Exploring Kubernetes: From Concepts to Deployment
theme: DevOps
date: 2026-12-18
summary: My studies about kubernet
---

## What is Kubernet

Kubernetes is a technology used to manage containers.

## Services

### Kubectl

The CLI used to interact with Kubernetes by sending requests to the API.

### Scheduler

The service responsible for deciding where new pods should run (which node they should be assigned to).

### Controller Manager

Responsible for controlling the cluster and monitoring how its components are running.

### Node

The machine where the pods run.

### Pod

The environment inside a node where containers run.

### Kubelet

Runs on each node and checks whether the containers are running properly.

### etcd

The shared key-value store used to keep the cluster's data and configuration.

## Kubernetes Distributions

### [Kubernetes Vanilla](https://kubernetes.io)

The original Kubernetes distribution. It is also one of the hardest to set up and manage. It provides the standard Kubernetes experience without additional enterprise-specific tools or third-party integrations.

### [Minikube](https://github.com/kubernetes/minikube)

An easy-to-learn distribution that runs a local Kubernetes cluster using containers or virtual machines on your machine.

### [Kind](https://github.com/kubernetes-sigs/kind/)

A local Kubernetes cluster designed for testing Kubernetes.

### [K3s](https://github.com/k3s-io/k3s/)

A lightweight Kubernetes distribution designed for production workloads in unattended, resource-constrained, and remote environments, as well as IoT appliances.

### [OpenShift (Red Hat)](https://www.redhat.com/en/technologies/cloud-computing/openshift#self-managed-editions)

A platform built around Kubernetes, commonly used in enterprise environments and data centers.

### [AKS (Azure)](https://learn.microsoft.com/en-us/azure/aks/what-is-aks?WT.mc_id=AZ-MVP-5004796) / [EKS (AWS)](https://aws.amazon.com/eks/features/) / [GKE (Google)](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview?gclsrc=aw.ds)

Managed Kubernetes platforms provided by cloud providers.

## Kubernet File Example

### Deployment

```yaml
apiVersion: apps/v1								# kubernet API version
kind: Deployment 								# resource type
metadata:
  name: soul-society							# name of deployment
spec:											# deployment config
  replicas: 1									# number of desired replicas
  selector:										# define wich pods belong to this deployment
    matchLabels:
      apps: soul-society						# label used to identify the pods
  template:										# pod template
    metadata:
      labels:
        apps: soul-society						# must match the deployment selector
    spec:										# pod config
      containers:								
        - name: kubernetesplayground			# container name
          image: kubernetesplayground:latest	# container image
          imagePullPolicy: Never				# defines whether kubernetes should pull 
          ports:								# port config
            - containerPort: 8080
```





















