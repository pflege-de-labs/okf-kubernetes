---
type: glossary-term
title: Persistent Volume Claim
description: Claims storage resources defined in a PersistentVolume so that it can be mounted as a volume in a container.
resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-persistent-volume-claim
tags: [kubernetes, reference, glossary, core-object, storage]
generated: {by: 'process:okf-kubernetes-okfgen', at: "2026-12-07T16:57:33Z"}
sources:
  - id: k8s-docs-source
    resource: https://github.com/kubernetes/website/blob/1a529eb007f229af0261883815156abdab496655/content/en/docs/reference/glossary/persistent-volume-claim.md
    title: 'Kubernetes website source: reference/glossary/persistent-volume-claim.md'
  - id: k8s-docs
    resource: https://kubernetes.io/docs/reference/glossary/?all=true#term-persistent-volume-claim
    title: Persistent Volume Claim | Kubernetes documentation
kubernetes_version: v1.37
source_commit: 1a529eb007f229af0261883815156abdab496655
source_path: content/en/docs/reference/glossary/persistent-volume-claim.md
---

# Persistent Volume Claim

Claims storage [resources](/reference/glossary/infrastructure-resource.md) defined in a
[PersistentVolume](/reference/glossary/persistent-volume.md), so that the storage can be mounted as
a volume in a [container](/reference/glossary/container.md).

 

Specifies the amount of storage, how the storage will be accessed (read-only, read-write and/or exclusive) and how it is reclaimed (retained, recycled or deleted). Details of the storage itself are described in the PersistentVolume object.
