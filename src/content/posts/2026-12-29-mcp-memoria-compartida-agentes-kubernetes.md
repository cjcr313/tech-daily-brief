---
title: "Cómo correr memoria compartida MCP para agentes de código en Kubernetes"
author: "Nauta Lab"
pubDatetime: 2026-12-29T13:00:00Z
slug: mcp-memoria-compartida-agentes-kubernetes
featured: false
draft: false
tags:
  - Kubernetes
  - MCP
  - Agentes IA
  - Platform Engineering
  - Open Source
description: "ClickHouse detalla cómo correr un servidor MCP compartido de memoria e indexación para agentes de código sobre Kubernetes: réplicas stateless, leases y guardarrailes."
---

![Ilustración editorial de un servidor MCP compartido corriendo como réplicas stateless sobre Kubernetes con coordinación por leases](../../assets/images/2026-12-29-mcp-memoria-compartida-agentes-kubernetes.jpg)

Todos partimos igual con los agentes de código: un archivo Markdown en el repo o un servidor MCP en un contenedor corriendo en el laptop. Para un ingeniero y un repo, funciona. El drama llega cuando los desarrolladores y los agentes de CI necesitan handoff de sesiones compartido, memoria arquitectónica y un índice de código vivo entre varios repos. Ahí dejaste de mantener un plugin y pasaste a operar un servicio de plataforma.

**Mohammad Lareb Zafar**, ingeniero del equipo core de base de datos de **ClickHouse**, publicó en el blog de la CNCF una guía de los patrones que usaron para correr un servidor MCP compartido de memoria e indexación de código sobre Kubernetes. La tesis es simple: no necesitas un paradigma de orquestación nuevo, solo los primitivos estándar bien usados.

## Mantén el borde MCP stateless

El mejor early-call es sacar el estado de sesión de la memoria de los pods. Con el transporte HTTP streamable de MCP, cada llamada es un request HTTP con un mensaje JSON-RPC (o un batch de hasta 64), y detrás de un Deployment, Service e Ingress estándar todos los pods son réplicas idénticas: verifican tokens contra un secreto raíz compartido y escriben al backend común. Sin sticky sessions ni cookies de afinidad.

Esa statelessness hace aburridas las operaciones del día dos:

- **Rollouts** con `maxUnavailable: 0` y `maxSurge: 1`, gateados por un readiness probe sobre `/v1/health/ready`.
- **Drenado de nodos** con un PodDisruptionBudget y `unhealthyPodEvictionPolicy: AlwaysAllow`, un campo que la gente omite y después no entiende por qué un pod pegado en unready atascó el drenado.
- **Autoscaling** con HPA por CPU y un `stabilizationWindowSeconds` de 600, para que el scale-in no tire minutos de trabajo frío cuando los pods calientan mirrors de git.

## Coordina singletons con leases y aísla el indexing pesado

Aunque el deployment sea stateless, hay trabajos que deben correr una sola vez por cluster: migraciones, workers de fondo y publicación de config. La recomendación es usar un **lease respaldado por storage** en vez de carreras de init-containers: el primer pod que levanta una build nueva adquiere el lease y corre las migraciones mientras el resto espera.

Para el drift de configuración silencioso (un pod que arranca con otro modelo de embedding o dimensión de vector), cada réplica debe latir un fingerprint de sus settings must-match y del secreto raíz. Si un pod deriva, falla readiness y responde `503 CONFIG_DRIFT` cerrando la conexión, para que los reintentos caigan en pods sanos.

Y cuando el indexing de código crece hasta análisis con compilador, sácalo de los pods web: muévelo a un **StatefulSet** con `podManagementPolicy: Parallel`, PVCs de caché por worker y `persistentVolumeClaimRetentionPolicy: Delete`, para no dejar repos huérfanos en volúmenes de nube al hacer scale-down.

## Guarda el borde de red, secretos y herramientas

Un servidor de agentes compartido guarda credenciales de repo, llaves de firma y acceso a proveedores de modelos, mientras actúa sobre input dirigido por un LLM. Zafar recomienda partir por la red: una NetworkPolicy "metadata-guard" activa por defecto que bloquea los CIDRs de metadatos de instancia de nube (`169.254.169.254/32`, etc.), para que un SSRF o job rogue no raspe credenciales de nodo.

Los secretos se inyectan desde un secret manager externo (`existingSecret`), no desde los values del chart, y los pods extractores de documentos montan solo su propio token de servicio. En el borde MCP, acota el blast radius: no entregues el catálogo completo de herramientas a cada conexión; usa rosters por query string (`?toolset=core`, `?toolset=coding`, `?toolset=readonly`) con límites por caller.

## Observabilidad correlacionada: del call del agente al cluster

Las gráficas de latencia HTTP no te dicen por qué se pegó una sesión de agente ni qué pass de fondo subió el CPU de la base a las 3 AM. La receta es atar tres capas con un solo request ID: un ledger de operaciones (quién llamó qué herramienta, cuánto tardó, tokens usados), trazas OpenTelemetry exportadas a tu collector y Prometheus, y atribución de queries de storage inyectando el request ID en los comentarios SQL.

El checklist de readiness antes de pasar de piloto a servicio org-wide: probar el endpoint con dos o más réplicas sin sticky sessions, verificar `unhealthyPodEvictionPolicy: AlwaysAllow`, mantener bloqueado el egress a metadatos de nube, aislar workers de compilador en un StatefulSet y propagar request IDs con tests `promtool` en CI.

**Fuentes:** [CNCF Blog](https://www.cncf.io/blog/2026/12/29/running-shared-mcp-memory-for-coding-agents-on-kubernetes-stateless-replicas-lease-coordination-and-guardrails/) · [ClickHouse Loom](https://github.com/ClickHouse/loom)
