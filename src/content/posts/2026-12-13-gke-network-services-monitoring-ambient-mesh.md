---
title: "Google lanza monitoreo de red para el ambient mesh de GKE, sin sidecars ni agentes"
author: "Nauta Lab"
pubDatetime: 2026-12-13T12:50:00Z
slug: gke-network-services-monitoring-ambient-mesh
featured: false
draft: false
tags:
  - Kubernetes
  - Observabilidad
description: "Network Services Monitoring llega en preview a GKE: telemetría de capa 4 con contexto de aplicación para el ambient mesh, sin agentes ni cambios de código."
---

![Mapa de dependencias de microservicios en un clúster Kubernetes con flujos de red iluminados entre nodos](../../assets/images/gke-network-services-monitoring-ambient-mesh.jpg)

Google presentó **Network Services Monitoring en preview para GKE**, una pieza pensada específicamente para el **ambient networking** (el service mesh sin sidecars). La apuesta: que dueños de servicio, equipos de red, operadores de plataforma y SRE trabajen sobre la misma vista cuando un servicio de Kubernetes empieza a botar conexiones o a hacer timeout.

## Qué trae

- **Telemetría de capa 4 con contexto de aplicación**: mapea dependencias de un salto, superficie problemas de rendimiento y conecta los flujos de red con los servicios que los generan.
- **Sin agentes, sin cambios de código, sin SDKs**: muestra throughput, latencia, conteo de conexiones y tasas de error tal cual.
- **Métricas alineadas con OpenTelemetry**: se respetan las convenciones semánticas, lo que facilita correlacionar con el resto de la telemetría.
- **Contexto desde App Hub**: mapea aplicaciones, servicios y workloads, y distingue servicios activos de recursos inactivos registrados.

## Del dashboard al flujo en un clic

La gracia está en el flujo de troubleshooting: cuando las métricas de capa 4 muestran resets, timeouts o fallas TLS, puedes saltar directo a los datos de flujo de red con un solo clic (si VPC Flow Logs y Flow Analyser están habilitados). El resultado es una consulta pre-filtrada con identificadores compartidos de App Hub junto a cluster, namespace, workload, pod, nodo, IP, puerto y subnet.

Desde ahí también se pueden correr **Connectivity Tests** para inspeccionar reglas de firewall, network policies de GKE y rutas. O sea: varias herramientas de diagnóstico que antes vivían separadas, ahora en el mismo flujo de trabajo del monitoreo a nivel de servicio.

El lanzamiento calza con una tendencia más amplia: a medida que los entornos de Kubernetes crecen en complejidad, la red deja de ser la caja negra que se revisa solo cuando algo ya se rompió.

**Fuentes:** [SecurityBrief Asia](https://securitybrief.asia/story/google-unveils-gke-network-monitoring-for-ambient-mesh) · [Google Cloud](https://cloud.google.com/)
