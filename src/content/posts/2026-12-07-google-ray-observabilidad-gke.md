---
title: "Google le pone observabilidad a Ray en GKE: eventos de Kubernetes, fallas de nodo y perfiles TPU"
author: "Nauta Lab"
pubDatetime: 2026-12-07T20:15:00Z
slug: google-ray-observabilidad-gke
featured: false
draft: false
tags:
  - Observabilidad
  - Kubernetes
  - GKE
  - IA
description: "Cuatro mejoras de observabilidad para Ray en GKE: eventos de Kubernetes en el dashboard, reenvío de fallas de nodo, profiling de TPU y logs estructurados en Cloud Logging."
---

![Panel de control con rayos distribuidos sobre un clúster de Kubernetes, con alertas y líneas de tiempo iluminadas](../../assets/images/google-ray-observabilidad-gke.jpg)

Correr cargas de IA distribuidas en Kubernetes tiene un dolor crónico: cuando un job de Ray falla, nadie sabe si fue el código, Kubernetes o el hardware. Google acaba de atacar ese problema de frente con **cuatro mejoras de observabilidad para Ray en GKE**, repartidas entre los proyectos open-source Ray y KubeRay, y su operador Ray administrado.

## Eventos de Kubernetes directo en el dashboard de Ray

La primera es la que más dolores de cabeza ahorra. Desde **Ray 2.56**, el dashboard de Ray muestra los eventos de programación y ciclo de vida de los recursos RayCluster, RayJob y RayService; y desde **Ray 2.58** también los de pods individuales. Cosas como `FailedScheduling`, `OOMKilled` o `Evicted` ahora aparecen **en la misma línea de tiempo** que las tareas y actores de Ray.

El detalle técnico que lo hace elegante: Ray registra esto como un tipo `PlatformEvent` agnóstico a la plataforma, así que el mismo mecanismo podrá soportar otros schedulers a futuro. Adiós al saltar entre el dashboard de Ray, kubectl y los logs para descubrir por qué murió un worker.

## Fallas de nodo que por fin se conectan al workload

El segundo cambio ataca las fallas de hardware. **KubeRay 1.8** agrega un *node event forwarder* que detecta cuando un nodo de Kubernetes reporta una falla y **re-emite ese evento a los recursos RayCluster** que corren pods en ese nodo. En cristiano: fallas de GPU como los XID de NVIDIA o deadlocks de kernel —que normalmente quedan enterradas en el objeto del nodo en `kube-system`— ahora se asocian al actor de entrenamiento afectado.

## Perfiles TPU y logs estructurados

Las otras dos mejoras apuntan a rendimiento y análisis. Desde **Ray 2.57** puedes gatillar profiling de JAX desde la API del dashboard, sin tocar el loop de entrenamiento ni redeployar: una línea registra un profiler in-process, pides un perfil de cualquier worker TPU mientras el job sigue corriendo, y abres el trace en TensorBoard o en XProf del console de GCP.

Y con **GKE 1.37.1-gke.1442000**, los clústeres de Ray con recolección de logs habilitada emiten **logs JSON estructurados por defecto**: campos como `job_id`, `task_id`, `actor_id` y `worker_id` dejan de ser texto plano y pasan a ser atributos consultables en Cloud Logging.

El patrón de fondo es claro: la observabilidad de las cargas de IA está dejando de ser "tú revisa tus métricas y cruza los dedos" para convertirse en **una vista unificada que conecta app, infraestructura y hardware en un solo timeline**.

**Fuentes:** [IT Brief Asia](https://itbrief.asia/story/google-adds-ray-observability-tools-for-gke-workloads) · [KubeRay](https://github.com/ray-project/kuberay) · [Ray](https://docs.ray.io/)
