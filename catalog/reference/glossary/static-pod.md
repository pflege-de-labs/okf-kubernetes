---
type: glossary-term
title: Static Pod
description: A pod managed directly by the kubelet daemon on a specific node.
resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-static-pod
tags: [kubernetes, reference, glossary, fundamental]
generated: {by: 'process:okf-kubernetes-okfgen', at: "2026-11-30T16:53:22Z"}
sources:
  - id: k8s-docs-source
    resource: https://github.com/kubernetes/website/blob/72259a5350eb751dc8c529f1f79df43205f987bd/content/en/docs/reference/glossary/static-pod.md
    title: 'Kubernetes website source: reference/glossary/static-pod.md'
  - id: k8s-docs
    resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-static-pod
    title: Static Pod | Kubernetes documentation
kubernetes_version: v1.37
source_commit: 72259a5350eb751dc8c529f1f79df43205f987bd
source_path: content/en/docs/reference/glossary/static-pod.md
---

# Static Pod

A [pod](/reference/glossary/pod.md) managed directly by the [kubelet](/reference/glossary/kubelet.md)
 daemon on a specific node,

without the API server observing it.

Static Pods do not support [ephemeral containers](/reference/glossary/ephemeral-container.md).
