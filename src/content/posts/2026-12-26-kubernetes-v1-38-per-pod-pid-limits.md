---
title: "Kubernetes v1.38: límites de PID por Pod en alpha"
author: "Nauta Lab"
pubDatetime: 2026-12-26T21:00:00Z
slug: kubernetes-v1-38-per-pod-pid-limits
featured: false
draft: false
tags:
  - Kubernetes
  - Seguridad
description: "Kubernetes v1.38 estrena límites de PID por Pod (alpha): aísla workloads no confiables como sandboxes de agentes IA sin ahogar a los Pods de infraestructura."
---

![Límite de procesos por contenedor aislado en un nodo Kubernetes, evitando fork bombs de workloads no confiables](../../assets/images/2026-12-26-kubernetes-v1-38-per-pod-pid-limits.jpg)

Kubernetes v1.38 trae una feature alpha que llena un vacío viejo: ahora cada Pod puede definir su propio límite de PIDs, en vez de depender del tope a nivel de nodo que existe desde la 1.14.

## El problema del "talle único"

Cada nodo tiene un número finito de PIDs que se reparten entre todos los Pods y los daemons del sistema. Desde la 1.14, el kubelet permite fijar un presupuesto de PIDs por Pod con `podPidsLimit`, un techo que protege contra procesos desbocados y fork bombs.

El drama es que ese techo aplica igual para todos. Un clúster moderno mezcla workloads con necesidades muy distintas:

- **Workloads restringidos**: sandboxes de agentes IA o microservicios que ejecutan código no confiable y deberían quedar bien contenidos.
- **Pods de infraestructura**: agentes de monitoreo, colectores de logs y sidecars de service mesh que legítimamente necesitan más aire.

Subir `podPidsLimit` para darle holgura a la infraestructura también relaja el límite de los workloads no confiables. Bajarlo para contenerlos puede matar de hambre a los Pods legítimos. Sin granularidad por Pod, el admin queda obligado a elegir entre seguridad y funcionalidad.

## La solución: spec.resources.limits.pids

Con el feature gate `PerPodPIDLimit` habilitado, defines el límite directamente en el Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-sandbox
spec:
  resources:
    limits:
      pids: "512"
  containers:
  - name: agent
    image: sandbox-agent:latest
```

El kubelet aplica el menor entre el límite del Pod y el `podPidsLimit` del nodo. Un Pod solo puede restringir su presupuesto, nunca superar el techo del admin. Si pides 8192 y el nodo tiene tope 4096, se queda en 4096 y emite un evento `PIDLimitCapped`.

`pids` es un recurso "solo límite": `spec.resources.requests.pids` no existe y el API server lo rechaza. Si un Pod no define `limits.pids`, el comportamiento a nivel de nodo sigue igual que siempre.

## Casos de uso reales

La feature brilla justo donde más duele hoy:

- **Contener workloads no confiables**: un sandbox de agente IA o un runner de CI que ejecuta código del usuario se capea a un presupuesto bajo (256, por ejemplo). Aunque lo comprometan y dispare procesos en loop, la fork bomb queda contenida en el cgroup de ese Pod y no puede agotar los PIDs del nodo ni afectar a los vecinos.
- **Proteger la infraestructura**: un colector Fluent Bit o un proxy de service mesh corre al lado del sandbox sin `limits.pids`, usando el presupuesto completo del nodo.
- **Clústers multi-tenant**: los equipos de plataforma asignan presupuestos por tenant. Los de alta confianza reciben límites generosos; los de baja confianza, ajustados.

## Requisitos y límites

Necesitas Kubernetes v1.38 o posterior, el feature gate habilitado en kube-apiserver y kubelet, y nodos Linux con cgroup v2. En cgroup v1 el kubelet rechaza los Pods que definan `limits.pids`, y en Windows también, sin importar el estado del gate.

La feature se integra con el framework de Node Declared Features: el kubelet declara `PerPodPIDLimit` en `node.status.declaredFeatures` y el scheduler solo coloca los Pods con `limits.pids` en nodos que lo soportan.

**Fuentes:** [Kubernetes Blog](https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/) · [Kubernetes Docs](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
