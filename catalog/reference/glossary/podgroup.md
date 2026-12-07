---
type: glossary-term
title: PodGroup
description: A PodGroup represents a set of Pods with common scheduling policy and constraints.
resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-podgroup
tags: [kubernetes, reference, glossary, core-object, workload]
generated: {by: 'process:okf-kubernetes-okfgen', at: "2026-12-07T16:57:33Z"}
sources:
  - id: k8s-docs-source
    resource: https://github.com/kubernetes/website/blob/1a529eb007f229af0261883815156abdab496655/content/en/docs/reference/glossary/podgroup.md
    title: 'Kubernetes website source: reference/glossary/podgroup.md'
  - id: k8s-docs
    resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-podgroup
    title: PodGroup | Kubernetes documentation
kubernetes_version: v1.37
source_commit: 1a529eb007f229af0261883815156abdab496655
source_path: content/en/docs/reference/glossary/podgroup.md
---

# PodGroup

A PodGroup is a runtime object that represents a group of Pods scheduled
together as a single unit. While the
[Workload API](/concepts/workloads/workload-api.md) defines scheduling policy
templates, PodGroups are the runtime counterparts that carry both the policy and
the scheduling status for a specific instance of that group.
