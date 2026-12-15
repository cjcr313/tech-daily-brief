---
title: "OpenEverest 2.0: DBaaS modular sobre Kubernetes con inferencia de IA nativa"
author: "Nauta Lab"
pubDatetime: 2026-12-15T13:00:00Z
slug: openeverest-2-0-dbaas-kubernetes-ia
featured: false
draft: false
tags:
  - Kubernetes
  - Cloud
  - IA
  - Open Source
  - Bases de Datos
description: "El proyecto CNCF OpenEverest lanzó el primer alpha de su 2.0, una arquitectura modular de DBaaS en Kubernetes con inferencia de IA y bases vectoriales nativas."
---

![Base de datos modular sobre Kubernetes con bloques de servicios e inferencia de IA](../../assets/images/2026-12-15-openeverest-2-0-dbaas-kubernetes-ia.jpg)

OpenEverest, el proyecto open-source de **Database-as-a-Service (DBaaS) de la CNCF**, lanzó el **primer alpha de su versión 2.0**. El salto es conceptual: pasa de una plataforma relativamente rígida a una **arquitectura modular basada en plugins**, donde la comunidad y los vendors pueden meter cualquier base de datos, servicio de datos o workload de IA y recibir el mismo aprovisionamiento y ciclo de vida estandarizado.

## Qué trae el 2.0

La gran apuesta de esta versión es abrir el ecosistema sin romper la experiencia:

- **Arquitectura de plugins**: cada base de datos o servicio se integra como un módulo, en lugar de esperar a que el core del proyecto lo soporte de forma nativa.
- **Inferencia de IA nativa**: soporte para servir modelos y **bases vectoriales**, lo que lo mete de lleno en la conversación de workloads de agentes y RAG.
- **Menor costo operativo**: la promesa es bajar el costo frente a armar y mantener stacks equivalentes a mano.

## Quién ya lo usa

El caso de referencia que repite el anuncio es **Viettel**, el gigante de telecomunicaciones de Vietnam, que usa OpenEverest para sostener su **plataforma unificada de DBaaS sobre Kubernetes**. Ese respaldo, sumado al sello CNCF, le da al proyecto un argumento de adopción real en producción, no solo en demos.

La dirección es coherente con un momento donde Kubernetes se está convirtiendo en el plano de control por defecto para bases de datos y cargas de IA, y los operadores buscan una forma estandarizada de desplegarlas sin casarse con un solo vendor.

**Fuentes:** [OpenEverest (GlobeNewswire)](https://www.globenewswire.com/news-release/2026/12/14/3420753/0/en/openeverest-delivers-modular-approach-and-faster-delivery-for-databases-and-large-language-model-services-running-on-kubernetes.html) · [SD Times](https://sdtimes.com/data/openeverest-2-0-reimagining-kubernetes-dbaas-and-ai-workload-orchestration/)
