---
type: glossary-term
title: Pod Priority
description: Pod Priority indicates the importance of a Pod relative to other Pods.
resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-pod-priority
tags: [kubernetes, reference, glossary, operation]
generated: {by: 'process:okf-kubernetes-okfgen', at: "2026-12-07T16:57:33Z"}
sources:
  - id: k8s-docs-source
    resource: https://github.com/kubernetes/website/blob/1a529eb007f229af0261883815156abdab496655/content/en/docs/reference/glossary/pod-priority.md
    title: 'Kubernetes website source: reference/glossary/pod-priority.md'
  - id: k8s-docs
    resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-pod-priority
    title: Pod Priority | Kubernetes documentation
kubernetes_version: v1.37
source_commit: 1a529eb007f229af0261883815156abdab496655
source_path: content/en/docs/reference/glossary/pod-priority.md
---

# Pod Priority

Pod Priority indicates the importance of a [Pod](/reference/glossary/pod.md) relative to other Pods.

[Pod Priority](/concepts/scheduling-eviction/pod-priority-preemption.md#pod-priority) gives the ability to set scheduling priority of a Pod to be higher and lower than other Pods — an important feature for production clusters workload.
