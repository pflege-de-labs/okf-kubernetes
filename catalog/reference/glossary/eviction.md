---
type: glossary-term
title: Eviction
description: Process of terminating one or more Pods on Nodes
resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-eviction
tags: [kubernetes, reference, glossary, operation]
generated: {by: 'process:okf-kubernetes-okfgen', at: "2026-11-30T16:53:22Z"}
sources:
  - id: k8s-docs-source
    resource: https://github.com/kubernetes/website/blob/72259a5350eb751dc8c529f1f79df43205f987bd/content/en/docs/reference/glossary/eviction.md
    title: 'Kubernetes website source: reference/glossary/eviction.md'
  - id: k8s-docs
    resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-eviction
    title: Eviction | Kubernetes documentation
kubernetes_version: v1.37
source_commit: 72259a5350eb751dc8c529f1f79df43205f987bd
source_path: content/en/docs/reference/glossary/eviction.md
---

# Eviction

Eviction is the process of terminating one or more Pods on Nodes.

There are two kinds of eviction:
* [Node-pressure eviction](/concepts/scheduling-eviction/node-pressure-eviction.md)
* [API-initiated eviction](/concepts/scheduling-eviction/api-eviction.md)
