---
title: "GKE escala a 5.000 nodos sin tickets de soporte y en menos de cinco minutos"
author: "Nauta Lab"
pubDatetime: 2026-12-04T21:20:00Z
slug: gke-5000-nodos-self-service
featured: false
draft: false
tags:
  - Kubernetes
  - Cloud
  - GCP
description: "Google Kubernetes Engine ahora escala a 5.000 nodos de forma self-service en menos de cinco minutos: control plane predictivo, throughput alto de pods y autoscaler optimizado."
---

![Ilustración editorial de un panel de control que dispara la expansión de una malla de nodos de contenedores desde pocos puntos hasta miles, en una estela acelerada](../../assets/images/gke-5000-nodos-self-service.jpg)

Escalar un clúster de Kubernetes a miles de nodos solía ser un trámite de otra época: abrir ticket de soporte, esperar que el equipo de ingeniería del proveedor revisara tu arquitectura y tocara flags ocultos del backend. **Google acaba de eliminar ese cuello de botella: GKE ahora escala a 5.000 nodos de forma self-service, en menos de cinco minutos y sin pedirle permiso a nadie.** Para HPC y batch masivo, esto cambia el juego operativo del día a día.

## Qué hay debajo del capó

Tres mejoras de plataforma hacen posible el salto, y todas apuntan al mismo enemigo: la fricción del control plane en el scale-up.

- **Control plane predictivo con memoria de ocho días**: GKE redimensiona automáticamente las VMs del Kubernetes Control Plane según la escala activa. El problema era el workload intermitente: un clúster que pasa de 100 nodos el fin de semana a 5.000 el lunes a primera hora tenía que esperar que el KCP "subiera escalones" detectando la carga. Ahora el sizing considera una **ventana histórica de ocho días**, y si tu patrón es picos diarios o semanales, el control plane se queda pre-dimensionado — listo para el burst sin warm-up manual.
- **Throughput de pods alto por defecto**: la creación masiva de pods, montaje de volúmenes y asignación de IPs requiere límites de QPS del API server que antes se desbloqueaban por ticket (kube-scheduler y kube-controller-manager incluidos). Desde ahora, la configuración de **alto throughput se activa sola al cruzar los 1.000 nodos**. Sin tickets, sin flags ocultos.
- **Velocidad sub-5-minutos**: el Cluster Autoscaler recibió aceleración específica para scale-ups grandes — más nodos por ciclo, MIGs más grandes, *fastpath bin packing* (el cambio ya es público en el repositorio de kubernetes/autoscaler) — junto a aprovisionamiento y readiness de nodos más rápidos.

## El workload que Google tiene en la mira

El caso de uso que motiva todo esto es el patrón *elástico extremo*: el equipo de datos que a las 7 AM necesita saltar de una línea base mínima a 5.000 nodos, ingerir y procesar montañas de datos durante el día, y **botar todo el clúster en la noche** para entregar insights al día siguiente. Cada segundo esperando compute es ingest retrasada y analytics atrasados.

La lectura estratégica es igual de interesante. Mientras AWS habla de AI Factories y silicio propio en re:Invent, Google apuesta a que la infraestructura para el cómputo elástico masivo — HPC, IA, batch — se pida como self-service y no como excepción arquitectónica. Menos high-touch, más API. Los clústeres gigantes dejan de ser un privilegio de enterprise con soporte premium y pasan a ser un SKU que cualquier equipo de platform engineering dispara desde su terminal.

Si adminstras GKE en serio: revisa tus presupuestos de autoscaling, porque el límite que te frenaba antes era proceso, no capacidad. Ahora ya no es ninguno de los dos.

**Fuentes:** [Google Cloud Blog](https://cloud.google.com/blog/products/containers-kubernetes/fast-self-service-gke-scaling-to-5000-nodes) · [kubernetes/autoscaler PR #9145](https://github.com/kubernetes/autoscaler/pull/9145)
