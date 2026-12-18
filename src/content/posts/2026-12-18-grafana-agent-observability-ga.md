---
title: "Grafana Cloud lanza Agent Observability en GA para monitorear agentes de IA"
author: "Nauta Lab"
pubDatetime: 2026-12-18T13:00:00Z
slug: grafana-agent-observability-ga
featured: false
draft: false
tags:
  - Observabilidad
  - Grafana
  - IA
description: "Grafana Labs lleva a GA su Agent Observability para monitorear y evaluar agentes de IA, con guards, experimentos pre-release y métricas por agente, modelo y costo."
---

![Panel de monitoreo con grafos de llamadas entre agentes de IA, evaluaciones y métricas de latencia y costo](../../assets/images/2026-12-18-grafana-agent-observability-ga.jpg)

## Qué trae la GA

Grafana Labs sacó de preview su **Agent Observability** en Grafana Cloud. La idea es cubrir lo que el monitoreo clásico de servicios no ve: un agente puede responder distinto a la misma pregunta, dar respuestas **equivocadas con total confianza** sin lanzar error, o convertir un request en una cadena larga de llamadas a modelos y herramientas. Y como los agentes actúan sobre lo que leen, también abren la puerta al prompt injection y a la fuga de datos sensibles.

El servicio acepta **spans que siguen las convenciones semánticas de OpenTelemetry para IA generativa**, así que si ya tienes instrumentación no necesitas un SDK propietario. Rastrea **latencia, errores, uso de tokens y costo** por agente, modelo y conversación, con el gasto etiquetable por equipo, proyecto o ambiente. Detecta versiones del agente automáticamente a partir de cambios en el system prompt, lo que permite comparar calidad, costo y latencia entre revisiones.

## Guardas, experimentos y precios

La parte de **evaluación** mezcla jueces LLM con checks deterministas (regex, validación de JSON Schema), así no toda la barrera de calidad depende de una llamada a modelo. Los **experimentos offline** corren contra una línea base y pueden funcionar como gate de CI/CD. En sistemas multi-agente, cada conversación mapea los handoffs entre servicios y muestra qué pasos aguas abajo se vieron afectados cuando una salida falló una evaluación.

El **enforcement** lo hacen guards en el request path, antes de cada llamada al LLM: aplican regex y detección de PII para capturar o redactar datos sensibles y pueden bloquear tool calls riesgosas. Las métricas aterrizan en **Prometheus**, así que puedes armar dashboards, alertas de picos de costo o brechas de SLO. Las integraciones cubren agentes de código como **Claude Code, Codex, Cursor, GitHub Copilot y OpenCode**, con costo y uso de herramientas desglosados por usuario, repo o rama.

El pricing usa tres medidores: generaciones (cada llamada al modelo), tokens de evaluaciones/guards, y métricas/traces estándar. Free y Pro incluyen **30.000 generaciones y 25 millones de tokens** de evaluación/guard al mes.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/grafana-ai-agent-observability/) · [Grafana Labs](https://grafana.com/blog/agent-observability-faq-understand-the-value-of-monitoring-evaluating-and-improving-your-ai-agents/)
