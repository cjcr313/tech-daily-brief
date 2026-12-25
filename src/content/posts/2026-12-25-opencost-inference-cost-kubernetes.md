---
title: "OpenCost 1.121 añade tracking de costos de inferencia a Kubernetes"
author: "Nauta Lab"
pubDatetime: 2026-12-25T13:03:00Z
slug: opencost-inference-cost-kubernetes
featured: false
draft: false
tags:
  - Kubernetes
  - FinOps
  - Open Source
  - IA
description: "OpenCost 1.121 (CNCF) incorpora tracking de costos de inferencia en Kubernetes, atribuyendo el gasto de cargas de IA por namespace y workload."
---

![Panel de costos de un clúster Kubernetes mostrando la atribución del gasto de workloads de inferencia de IA](../../assets/images/2026-12-25-opencost-inference-cost-kubernetes.jpg)

## Qué trae la 1.121.0

**OpenCost**, el estándar abierto de la CNCF (Apache 2.0) para asignación de costos en Kubernetes, liberó la versión **1.121.0** con una novedad que su propio equipo describe como *first-of-a-kind*: **tracking de costos de inferencia**.

¿Qué significa en concreto?

- **Atribución del gasto de inferencia de IA** (issue #4284): puedes ver cuánto cuesta cada servicio de inferencia —vLLM, modelos servidos con GPUs, etc.— desglosado por namespace y workload, y que **reconcilie con la factura real de infraestructura** para showback y chargeback.
- Un **servidor MCP para consultas agénticas** (issue #4461), para que los agentes puedan preguntar por costos sin frotar la API a mano.

## Por qué importa: FinOps llega a la era de la inferencia

Correr modelos en Kubernetes dejó de ser un experimento: hoy hay GPUs compartidas, DRA, MIG/MPS y workloads de inferencia compitiendo por el mismo silicio. El dolor número uno de los equipos de plataforma es simple: **¿cuánto me está costando cada modelo y quién lo paga?**

OpenCost ya era la pieza de referencia para costos de infraestructura en K8s. Con esto cierra el hueco que dejaba la ola de IA: atribuir el gasto de **inferencia**, no solo el de pods y nodos. Y al mantenerlo como estándar abierto (contra la alternativa comercial de Kubecost), le da a los equipos una opción libre para armar su FinOps de IA.

**Fuentes:** [CNCF — OpenCost](https://www.cncf.io/projects/opencost/) · [opencost/opencost — GitHub](https://github.com/opencost/opencost)
