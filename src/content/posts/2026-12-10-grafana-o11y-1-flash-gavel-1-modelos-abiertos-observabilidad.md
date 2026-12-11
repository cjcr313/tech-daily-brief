---
title: "Grafana libera modelos open-weight para observabilidad y para juzgar agentes de IA"
author: "Nauta Lab"
pubDatetime: 2026-12-10T20:30:00Z
slug: grafana-o11y-1-flash-gavel-1-modelos-abiertos-observabilidad
featured: false
draft: false
tags:
  - Observabilidad
  - IA
  - Open Source
  - Agentes IA
description: "Grafana Labs publicó O11y-1 Flash y Gavel-1, modelos open-weight para correr agentes de observabilidad en tu propia infra y evaluar si un agente de IA hizo bien la pega."
---

![Ilustración editorial de un dashboard de observabilidad con un agente de IA analizando métricas y trazas](../../assets/images/2026-12-10-grafana-o11y-1-flash-gavel-1-modelos-abiertos-observabilidad.jpg)

## Qué lanzó Grafana

Grafana Labs se subió al carro del open-weight con dos familias de modelos pensadas para el mundo de la observabilidad. El anuncio tiene un mensaje claro: **puedes correr un agente de IA de observabilidad en tu propia infraestructura**, sin mandar la telemetría a un servicio externo.

- **O11y-1 Flash**: un modelo afinado sobre **Qwen3.8-27B** (27 mil millones de parámetros, visión-lenguaje), pensado para que los agentes armen dashboards, escriban queries y ayuden a investigar incidentes.
- **Gavel-1**: una familia de modelos que **juzgan si un agente de IA cumplió o no** con lo que le pediste. Sirve para decidir cuándo una conversación de agente pasa a revisión humana.

Ambos se publican bajo licencia **Apache 2.0**, y O11y-1 Flash llega en versiones BF16 y FP8.

## Cómo rinden, y con qué letra chica

Grafana reporta que O11y-1 Flash (en BF16) resolvió **52 de 64 tareas (81,3%)** en su benchmark interno o11y-bench, contra **64,1%** del mejor Qwen3.8-27B base en el leaderboard oficial. El modelo se afinó con 11.976 ejemplos de turnos de asistente generados desde sesiones de Grafana Assistant con datos sintéticos.

La letra chica es honesta: el modelo es **solo para self-hosted**, no está disponible en Grafana Cloud ni lo usa Grafana Assistant, y la propia compañía advierte que **puede generar queries incorrectas o interpretar mal la telemetría**. O sea, es material de I+D, no un reemplazo mágico.

En el lado de Gavel-1, el modelo grande (afinado desde **Decider 1.3**) está en preview privado en Grafana Cloud, mientras que **Gavel-1 Flash** y **Gavel-1 Nano** salen con pesos abiertos. Grafana dice que Gavel-1 marcó **88,2** en su test JudgeBench, contra **66,0** del modelo que usaba antes (Claude Haiku 5.5).

## Por qué importa

La jugada conecta dos tendencias que venían cruzándose: **agentes de IA** y **observabilidad**. Hasta ahora, la mayoría de los asistentes de monitoreo corren en la nube del proveedor; con pesos abiertos, un equipo puede levantar el agente en su propio clúster y quedarse con el control de los datos.

Para la industria es una señal clara: los proveedores de observabilidad están pasando de "venderte el dashboard" a "venderte la capa de inteligencia", y Grafana quiere jugar en los dos carriles a la vez —nube administrada y self-hosted abierto.

**Fuentes:** [Grafana Labs (comunicado)](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/) · [AI.info](https://ai.info/news/grafana-open-weight-observability-agent-models)
