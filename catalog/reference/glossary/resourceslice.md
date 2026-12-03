---
type: glossary-term
title: ResourceSlice
description: Represents one or more infrastructure resources, like devices, in a pool of similar resources.
resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-resourceslice
tags: [kubernetes, reference, glossary, workload]
generated: {by: 'process:okf-kubernetes-okfgen', at: "2026-11-30T16:53:22Z"}
sources:
  - id: k8s-docs-source
    resource: https://github.com/kubernetes/website/blob/72259a5350eb751dc8c529f1f79df43205f987bd/content/en/docs/reference/glossary/resourceslice.md
    title: 'Kubernetes website source: reference/glossary/resourceslice.md'
  - id: k8s-docs
    resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-resourceslice
    title: ResourceSlice | Kubernetes documentation
kubernetes_version: v1.37
source_commit: 72259a5350eb751dc8c529f1f79df43205f987bd
source_path: content/en/docs/reference/glossary/resourceslice.md
---

# ResourceSlice

Represents one or more infrastructure resources, such as
[devices](/reference/glossary/device.md), that are attached to
nodes. Drivers create and manage ResourceSlices in the cluster. ResourceSlices
are used for
[dynamic resource allocation (DRA)](/concepts/resource-management/dynamic-resource-allocation.md).

When a [ResourceClaim](/reference/glossary/resourceclaim.md) is
created, Kubernetes uses ResourceSlices to find nodes that have access to
resources that can satisfy the claim. Kubernetes allocates resources to the
ResourceClaim and schedules the Pod onto a node that can access the resources.
