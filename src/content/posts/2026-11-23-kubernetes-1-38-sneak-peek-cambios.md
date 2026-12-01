---
title: "Kubernetes 1.38 asoma: kubectl se limpia, kuberc se estabiliza y cgroup v1 se despide"
author: "Nauta Lab"
pubDatetime: 2026-11-23T21:00:00Z
slug: kubernetes-1-38-sneak-peek-cambios
featured: false
draft: false
tags:
  - Kubernetes
  - DevOps
description: "El sneak peek oficial de Kubernetes v1.38 elimina variables obsoletas de kubectl, gradúa kuberc y sigue apretando la tuerca a cgroup v1. Checklist de lo que revisar antes de actualizar."
---

![Ilustración editorial del próximo release de Kubernetes: grúas robóticas ordenando contenedores luminosos en un muelle tecnológico](../../assets/images/kubernetes-1-38-sneak-peek-cambios.jpg)

El equipo de release de Kubernetes publicó hoy el tradicional *sneak peek* de la versión 1.38, y aunque suene a trámite administrativo, es lectura obligada si administras clusters: la lista no es larga pero pega donde más duele — kubectl, cgroups y webhooks de admisión. Todo lo descrito acá puede moverse antes del release oficial, aunque la experiencia dice que este tipo de cambios llegan para quedarse.

## Lo que desaparece en kubectl

Dos limpiezas directas para tu terminal:

- **Variables de entorno WebSocket fuera**: `KUBECTL_REMOTE_COMMAND_WEBSOCKETS` y `KUBECTL_PORT_FORWARD_WEBSOCKETS` dejan de existir. Desde v1.30 y v1.31 que WebSockets es el default para `exec`, `attach`, `cp` y `port-forward`, y estas variables eran el escape hacia SPDY. En 1.38 kubectl siempre intentará WebSockets primero, con fallback automático. Si tu CI las setea, ya no tendrán efecto alguno.
- **`kuberc` gradúa a estable**: la API `kubectl.config.k8s.io/v1` elimina el campo `name` como alias de `command` en los allowlists de plugins de credenciales (deprecado desde v1.36). Si tus entradas usan `name`, hay que pasarlas a `command` ahora, porque el archivo de preferencias de kubectl se separa definitivamente del kubeconfig.

## Cambios estructurales: cgroup v1 y webhooks

- **cgroup v1, cada vez más cerca del funeral**: desde v1.35 el kubelet se niega a iniciar en nodos cgroup v1 sin `failCgroupV1: false` en la configuración. Esa opción sigue disponible en 1.38, pero el mensaje oficial es claro: es un parche temporal, no una estrategia. La migración a cgroup v2 es tarea pendiente con fecha, no deuda eterna.
- **Webhooks de admisión dejan de ver requests de autenticación**: con `ExcludeAdmissionWebhookVirtualResources` activo por default desde v1.37, los webhooks ya no reciben escrituras virtuales de `TokenReview`, `SelfSubjectReview`, `SubjectAccessReview` y familia. Las configuraciones que aún nombran esos recursos generan warning de deprecación en cada arranque del API server. El feature gate se puede apagar por ahora, pero quedará lockeado al graduarse a estable.
- **Runtimes deben reportar su cgroup driver**: el sneak peek también lista como breaking change que los container runtimes ahora deben reportar el driver de cgroup que usan, cerrando la ambigüedad que hoy resuelve kubelet por su cuenta.

## El checklist práctico antes del upgrade

1. Escanea tus pipelines por las variables WebSocket y elimínalas.
2. Migra cualquier allowlist de kuberc de `name` a `command`.
3. Audita nodos antiguos con cgroup v1 y agenda la migración a v2.
4. Revisa tus ValidatingWebhook y MutatingWebhookConfiguration por reglas que nombren recursos `*Review`.

Cuatro ítems, cero glamour, y la diferencia entre un upgrade aburrido y un incidente con pager a las 3 AM.

### Update: 27 de noviembre de 2026

El *deep dive* de Palark sobre v1.38 confirma la fecha de release — **16 de diciembre** — y ya contabiliza **27 enhancements nuevos**, casi todos en alpha. Los destacados para quien planifica infra:

- **NUMA-aware Topology Manager** (KEP-6007): nueva estrategia `numa-allocation-strategy` (`most-allocated` / `least-allocated`) para consolidar o repartir workloads entre nodos NUMA, con scoring por CPUs, memoria y devices asignados. Directamente relevante para NFV y AI/ML.
- **cgroups escribibles para contenedores sin privilegios** (KEP-5474): nuevo campo `cgroupOptions` en `securityContext` para montar `/sys/fs/cgroup` en modo `Writable` — Docker-in-Docker y apps que gestionan recursos dinámicamente dejan de requerir trucos sucios, sin poder exceder los límites del Pod.
- **Unsharing de cgroup namespaces** (KEP-5714): control explícito sobre si los Pods privilegiados comparten el namespace de cgroup del host.
- Junto con ellos: distribución de perfiles de seguridad vía artefactos OCI, *two-phase eviction*, preemption consciente de DRA, contenedores dinámicos, `ulimits` por contenedor, load balancing ponderado para el kube-apiserver y autorización condicional.

La conclusión operativa se mantiene: 1.38 es un release de acumulación silenciosa — el sneak peek avisó lo que rompe, el deep dive confirma lo que suma. Agenda tu ventana de upgrade con calma, pero léete la lista completa antes.

**Fuentes:** [Kubernetes Blog](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/) · [DevOpsChat](https://www.devopschat.co/articles/kubernetes-v138-sneak-peek) · [Palark](https://palark.com/blog/kubernetes-1-38-release-features/)

### Update: 29 de noviembre de 2026 — Fecha de aterrizaje confirmada: 16 de diciembre

A una semana del release, los análisis de preparación de upgrade fijan el aterrizaje de v1.38 para el **16 de diciembre de 2026**. Y ordenan la canasta de funciones: las tres más cerca de estable son **kuberc** (que ya vimos arriba), **Pod-level resources** — recursos especificados a nivel de pod, no solo de contenedor, clave para cargas AI que piden memoria grande compartida — y **DRA con dispositivos particionables**, que permite compartir GPUs y aceleradores entre workloads con asignación dinámica. De regalo alfa: la API **EvictionRequest**, para pedir desalojos de pods de forma explícita y controlada.

Del lado de lo que rompe, el checklist suma dos ítems que el sneak peek no tenía: un **cambio de default en kubeadm** y el **reloj de remoción de IPVS en kube-proxy**, cuyo funeral formal el propio blog de Kubernetes ya programó (deprecación anunciada el 16 de noviembre, con timeline de deshabilitación y remoción en releases futuros). Si tu ventana de upgrade es diciembre o enero, el orden sigue siendo: migrar cgroup v2 primero, revisar los defaults de kubeadm después, y solo entonces entretenerse con las funciones nuevas. Como siempre con vistas de terceros: todo esto puede moverse antes del 16, así que trátalo como mapa, no como contrato.

**Fuentes:** [Shattered.io](https://shattered.io/kubernetes-1-38-dec-16-three-features-near-stable-upgrade-readiness-nov-29/) · [Kubernetes Blog (IPVS)](https://kubernetes.io/blog/2026/11/16/ipvs-removal/) · [Linuxiac](https://linuxiac.com/kubernetes-1-38-set-to-improve-resource-management-and-pod-evictions/)


### Update: 1 de diciembre de 2026 — 16 de diciembre confirmado y 1.37.3 como baseline

La fecha ya está en el calendario: **Kubernetes 1.38 está planificado para el miércoles 16 de diciembre de 2026**, lo que deja apenas dos semanas para preparar los clusters. Mientras tanto, el **1.37.3 (liberado el 25 de noviembre) es la versión más nueva que se puede correr en producción hoy**, y la línea de base contra la cual medir la actualización.

Con la fecha encima, los cuatro cambios a revisar primero son los que ya avisamos más **dos que ganaron protagonismo**: las variables de kubectl y el campo name de kuberc, el cambio de driver de cgroups del kubelet, los recursos a nivel de pod y el soporte de swap. Y ojo con el calendario de la eliminación de kube-proxy IPVS: la ventana de migración hacia nftables es el ítem con fechas más duras de todo el release, así que si tu plataforma aún usa IPVS en producción, diciembre es el mes para revisar el plan.

**Fuentes:** [Shattered.io](https://shattered.io/kubernetes-1-38-dec-16-four-changes-1-37-3-baseline-dec-1/) · [Platform Rocks](https://www.platform.rocks/en/blog/releases-kubernetes-1-37-3)
