---
title: "Kubernetes 1.38 sale el 16 de diciembre: qué trae y qué rompe"
author: "Nauta Lab"
pubDatetime: 2026-12-13T20:35:00Z
slug: kubernetes-1-38-rc1-novedades
featured: false
draft: false
tags:
  - Kubernetes
  - DevOps
  - Infraestructura
description: "Kubernetes 1.38 llega el 16 de diciembre: pod-level resources y DRA pasan a estables, se eliminan ~20 feature gates y hay nuevos defaults que rompen upgrades."
---

![Timón de un barco contenedor con engranajes y nodos de Kubernetes navegando hacia una nueva versión](../../assets/images/2026-12-13-kubernetes-1-38-rc1-novedades.jpg)

## Qué trae la 1.38

Kubernetes **1.38 llega el miércoles 16 de diciembre**. El release candidate `v1.38.0-rc.1` salió el 10 de diciembre, así que el contenido ya está prácticamente cerrado salvo fixes de última hora.

Lo que pasa a **estable**:

- **Pod-level resources** (recursos a nivel de pod, no solo de contenedor).
- **WebSockets** para `exec`, `attach` y `port-forward`.
- **kuberc**, las preferencias de `kubectl`.
- **WatchList** y validación más estricta de IP/CIDR.
- Varias funciones de **Dynamic Resource Allocation (DRA)**, claves para GPUs y dispositivos especializados.

Se activan por defecto (beta) cosas como señales de stop de contenedores, modo `emptyDir`, probes gRPC sobre TLS y HTTP/2, sysctls por defecto de pod, y afinidad de CPU/memoria en Windows.

## Qué rompe si no te preparas

La parte que importa antes de upgradear: **1.38 elimina cerca de 20 feature gates** que ya estaban bloqueados en GA. Y aquí está el detalle: **los componentes se niegan a arrancar si en `--feature-gates` nombran un gate que no conocen**.

Antes de tocar nada, busca en la config del kubelet, los manifests del control plane, la config de kubeadm y los scripts de bootstrap de nodos manejados si todavía referencias nombres como `SeparateTaintEvictionController`, `SupplementalGroupsPolicy`, `DynamicResourceAllocation` o los gates de Windows networking (`WinDSR`, `WinOverlay`, `WindowsHostNetwork`).

También hay notas urgentes de nodos: rangos `subuid` de user namespaces, parsing de archivos `env-file`, métricas de memoria en Windows y swap con pod-level resources.

## Lo nuevo en alpha (para ir mirando)

Como alpha llegan cosas interesantes: la **EvictionRequest API**, contenedores dinámicos, límites de PID por pod, pods **aislados de red**, perfiles de seccomp desde registros OCI, scheduling consciente de carga para Deployments y —ojo— **claves post-cuánticas (ML-DSA)** en los certificados de la plataforma.

## Cuándo llega a tu clúster manejado

Si estás en **GKE**, la Rapid channel suele tenerla en una semana. **EKS** tarda unas 5 a 6 semanas. **AKS** la lista recién para febrero de 2027. Revisa las release notes finales el 16 antes de mover nada.

### Update: 16 de diciembre

Confirmado: **Kubernetes 1.38 ya es GA**. El release oficial salió hoy con el nombre **"The Lotus of the Heart"** (Hridaya Kamalam), inspirado en los kolam del sur de la India. Los números finales: **69 mejoras en total — 12 a estable, 28 a beta y 29 a alpha**.

Lo que el anuncio destaca como las gradas a **estable** más importantes coincide con lo que veníamos siguiendo:

- **Pod-level resources + redimensionado in-place a nivel de pod** (KEP-2837 y KEP-5419), activados por defecto en nodos Linux.
- **DRA con dispositivos particionables** (KEP-4815): el gate "DRAPartitionableDevices" queda bloqueado en on, clave para particionar GPUs tipo MIG.
- **WebSockets** en kubectl (KEP-4006): los gates de API server y kubelet ya no se pueden desactivar.

También pasa a beta el **scheduling consciente de carga** (workload-aware scheduling). Ojo con el cambio de comportamiento de **swap** con pod-level resources si tus nodos usan "LimitedSwap", antes de actualizar.

**Fuentes:** [Kubernetes v1.38 release](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/) · [Kubernetes v1.38 release schedule](https://github.com/kubernetes/sig-release/tree/master/releases/release-1.38) · [CHANGELOG-1.38](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)
