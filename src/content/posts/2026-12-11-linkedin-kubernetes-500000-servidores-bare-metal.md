---
title: "LinkedIn corre Kubernetes en 500.000 servidores bare-metal: los números de una migración gigante"
author: "Nauta Lab"
pubDatetime: 2026-12-11T13:00:00Z
slug: linkedin-kubernetes-500000-servidores-bare-metal
featured: false
draft: false
tags:
  - Kubernetes
  - Infraestructura
  - DevOps
description: "LinkedIn reveló cómo corre Kubernetes autogestionado en más de 500.000 servidores bare-metal: 5 millones de pods y clústeres de 6.000 nodos."
---

![Ilustración editorial de un enorme centro de datos con filas de racks de servidores etiquetados como nodos de Kubernetes, en tonos azules corporativos](../../assets/images/2026-12-11-linkedin-kubernetes-500000-servidores-bare-metal.jpg)

## La escala

LinkedIn reveló cómo opera **Kubernetes autogestionado sobre más de 500.000 servidores bare-metal**. La mayoría de sus cargas ya corren sobre K8s: servicios stateless, sistemas stateful, jobs batch y cargas de IA. Antes usaban un runtime y scheduler propios, que se volvieron caros y difíciles de evolucionar.

Los números que compartió Ronak Nathani, ingeniero principal del equipo de compute, impresionan: **cinco millones de pods**, más de **110.000 deployments por semana** y una migración central que cubrió **más de 25 millones de núcleos de CPU**. Durante la transición, las aplicaciones podían correr en ambas plataformas sin cambios.

## La arquitectura

LinkedIn divide la plataforma en tres capas: una **capa de máquinas**, el **manejo de clústeres Kubernetes** y las **plataformas de workload**. El *Compute Broker* asigna máquinas a pools y un *quota ledger* rastrea el compute consumido. Hacia arriba, los equipos de aplicación ven APIs que esconden buena parte de la maquinaria de Kubernetes.

Un detalle clave es el tamaño de los clústeres: LinkedIn prefiere clústeres de **unos 6.000 nodos**, por sobre los 5.000 que marca la guía oficial de Kubernetes para clústeres grandes. El control plane de producción corre **fuera de Kubernetes**, con discos SSD rápidos y una cuota de etcd de **32 GiB** en el backend (config que ya llevan más de un año en producción, sin ser recomendación general).

## Mantenimiento sin drama

Lo más interesante es cómo manejan el mantenimiento. Cada data center se divide en **20 zonas de mantenimiento**, y los cambios a la flota se ruedan de a una zona por vez, con validación por etapas. Si algo falla, frenan tras la primera zona y limitan el impacto a **~5% de un data center**.

El protocolo de disrupción coordina mantenimiento planificado y reparación de hosts: el manejo de clústeres pregunta a los *workload handlers* si puede aislar (cordon) un nodo; cada handler drena sus propias cargas; y solo cuando todos aprueban, la máquina pasa al sistema de mantenimiento. Para cargas stateful, el handler chequea con el *Application Cluster Manager* que sea seguro drenar el pod.

Resultado: **pueden parchear toda la flota sin intervención humana en menos de 30 días**. Y una máquina preparada se une a un pool en menos de dos minutos.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/linkedin-kubernetes-bare-metal/) · [LinkedIn Engineering](https://www.linkedin.com/blog/engineering/infrastructure/how-linkedin-runs-compute-self-managed-kubernetes-on-500000-bare-metal-servers)
