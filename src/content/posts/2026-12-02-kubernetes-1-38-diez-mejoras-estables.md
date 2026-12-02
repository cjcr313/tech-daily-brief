---
title: "Kubernetes 1.38 aterriza el 16 de diciembre: las 10 mejoras que se gradúan a estable"
author: "Nauta Lab"
pubDatetime: 2026-12-02T13:15:00Z
slug: kubernetes-1-38-diez-mejoras-estables
featured: false
draft: false
tags:
  - Kubernetes
  - DevOps
  - DRA
description: "El tracker oficial confirma qué se gradúa a estable en Kubernetes 1.38, que llega el 16 de diciembre: DRA con particiones dinámicas, pods redimensionables en caliente y kuberc."
---

![Ilustración editorial de un muelle tecnológico con grúas robóticas ensamblando contenedores luminosos que convergen hacia una fecha de lanzamiento](../../assets/images/kubernetes-1-38-diez-mejoras-estables.jpg)

El calendario no perdona: Kubernetes 1.38 se libera el **16 de diciembre**, y con el code freeze ya encima, el tracker oficial de enhancements confirma la lista definitiva de lo que se gradúa a estable en este ciclo: **10 mejoras**, filtradas de las que iban en el milestone y sobrevivieron al corte. La base de comparación es 1.37.3, que llegó el 25 de noviembre como el release parcheado más reciente. Si el sneak peek de la semana pasada era la lista de lo que se saca, esta es la lista de lo que llega para quedarse.

## Las 10 mejoras confirmadas

**Las dos de DRA son las estrella del release.** Dynamic Resource Allocation sigue madurando a pasos agigantados:

- **DRA: dispositivos particionables (KEP-4815):** el scheduler puede partir hardware dinámicamente en vez de exigir particiones pre-creadas. El caso típico son las GPU NVIDIA con MIG: un workload pide un perfil específico vía ResourceClaim y el driver crea la partición después de la asignación. También sirve para scheduling multi-host de TPU, donde se necesitan grupos interconectados y no solo "N dispositivos". Los vendors ahora pueden anunciar opciones de partición superpuestas vía ResourceSlice, y Kubernetes se encarga de que nunca se asignen particiones incompatibles a la vez. La API de ResourceClaim no cambia.
- **DRA: condiciones de binding (KEP-5007):** mejor feedback sobre por qué un dispositivo se asignó o se dejó pendiente, lo que termina depurando buena parte de los misterios de scheduling con DRA.

**La otra grande es el redimensionado de pods en caliente:**

- **Recursos a nivel de pod (KEP-2837) + redimensionado vertical in-place a nivel de pod (KEP-5419):** hasta ahora el in-place resizing (beta desde 1.33) funcionaba solo por contenedor. Desde 1.38 puedes cambiar los requests y limits de CPU y memoria **del pod completo sin recrearlo**, siempre que los nodos corran cgroup v2. PodStatus gana los campos Resources y AllocatedResources espejo de los de contenedor, y cada resizePolicy decide si el contenedor se reinicia o no.

**El resto de la lista, en rápido:**

- **SPDY → WebSockets (KEP-4006):** la transición de protocolo para exec, attach y port-forward sigue su curso y pasa a estable. El retiro de las variables de escape de kubectl ya lo avisamos en el sneak peek.
- **kuberc (KEP-3104):** las preferencias de usuario de kubectl se separan definitivamente del kubeconfig en un archivo versionado propio. Un kuberc aplica sin importar qué kubeconfig tengas activo.
- **FutureConformance (KEP-5922):** los tests que serán requisitos de conformance futuros se anuncian con anticipación y corren en jobs separados con label [FutureConformance]. Suena burocrático pero es oro para Cilium, Calico y cualquier implementación out-of-tree: nadie quiere descubrir que dejó de ser conforme en el release que ya está en producción.
- **Validación IPCIDR:** IPs malas guardadas en objetos existentes dejan de bloquear updates de campos no relacionados. Puedes cambiar el selector de un Service aunque su clusterIP sea un desastre.
- **Informers con streaming (KEP de client-go):** los informers pueden recibir un stream de datos en vez de pedir por chunking, aliviando la carga de watch en clusters grandes.
- **Migración de mixin:** el proyecto mixin se muda de kubernetes-monitoring a la org de sigs, con redirects en los links existentes.

## Qué mirar antes de actualizar

El checklist honesto para quien ya está planeando el upgrade:

- **cgroup v2 sí o sí** para el resize a nivel de pod. Si tus nodos siguen en v1, esa mejora simplemente no existe para ti, y el kubelet ya se está quejando hace dos releases.
- **Revisa tus scripts de kubectl** por si setean las variables de WebSockets que ya no hacen nada.
- **Proveedores de red y distros:** mirar los jobs de FutureConformance antes de que los tests se vuelvan obligatorios, no después.
- **ResizePolicy por contenedor:** define bien qué se reinicia y qué no, porque el default (PreferNoRestart) puede no ser lo que quieres en workloads sensibles.

Una advertencia de contexto: 1.38 también agrega alrededor de **27 features en alpha**, así que el release es más largo de lo que la lista de estables sugiere. La regla de siempre aplica: estable para producción, alpha para leer la bola de cristal.

**Fuentes:** [Nigel Douglas (dev.to)](https://dev.to/nigel_douglas_edera/10-enhancements-graduating-to-stable-in-kubernetes-138-2cjl) · [Palark](https://palark.com/blog/kubernetes-1-38-release-features/) · [Tracker oficial de enhancements (Kubernetes)](https://github.com/orgs/kubernetes/projects/269/views/1)
