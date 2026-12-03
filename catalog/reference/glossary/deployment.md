---
type: glossary-term
title: Deployment
description: Manages a replicated application on your cluster.
resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-deployment
tags: [kubernetes, reference, glossary, fundamental, core-object, workload]
generated: {by: 'process:okf-kubernetes-okfgen', at: "2026-11-30T16:53:22Z"}
sources:
  - id: k8s-docs-source
    resource: https://github.com/kubernetes/website/blob/72259a5350eb751dc8c529f1f79df43205f987bd/content/en/docs/reference/glossary/deployment.md
    title: 'Kubernetes website source: reference/glossary/deployment.md'
  - id: k8s-docs
    resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-deployment
    title: Deployment | Kubernetes documentation
kubernetes_version: v1.37
source_commit: 72259a5350eb751dc8c529f1f79df43205f987bd
source_path: content/en/docs/reference/glossary/deployment.md
---

# Deployment

An API object that manages a replicated application, typically by running Pods with no local state.

 

Each replica is represented by a [Pod](/reference/glossary/pod.md), and the Pods are distributed among the 
[nodes](/reference/glossary/node.md) of a cluster.
For workloads that do require local state, consider using a [StatefulSet](/reference/glossary/statefulset.md).
