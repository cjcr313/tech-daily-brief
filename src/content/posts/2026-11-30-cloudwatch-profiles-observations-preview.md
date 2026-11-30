---
title: "CloudWatch estrena Profiles y Observations: profiling de código y detección de incidentes sin umbrales"
author: "Nauta Lab"
pubDatetime: 2026-11-30T13:12:00Z
slug: cloudwatch-profiles-observations-preview
featured: false
draft: false
tags:
  - Observabilidad
  - AWS
  - OpenTelemetry
description: "AWS anunció dos previews de CloudWatch: Profiles (profiling de código vía OpenTelemetry con flame graphs) y Observations (anomalías agrupadas con razonamiento causal, sin umbrales)."
---

![Ilustración editorial de un panel de observabilidad con gráficos de llama y señales de telemetría convergiendo en un único hallazgo brillante](../../assets/images/cloudwatch-profiles-observations-preview.jpg)

AWS andaba calladito en observabilidad mientras Grafana, Datadog y compañía se repartían los titulares. El 29 de noviembre rompió el silencio con **dos previews de CloudWatch** que apuntan a dolores bien distintos: **Profiles**, que baja el profiling de código al mismo estándar OpenTelemetry que ya usas para logs, métricas y trazas; y **Observations**, que aprende baselines y agrupa anomalías con razonamiento causal — sin que escribas un solo umbral. Ambos gratis mientras dure el preview, con el precio de después aún sin anunciar.

## Profiles: flame graphs con acento OTLP

Un perfil muestrea los call stacks del código en ejecución, para que veas qué funciones queman CPU o memoria. Lo interesante es el cómo:

- **Ingesta OpenTelemetry-nativa**: mandas los perfiles por OTLP — vía agente de CloudWatch (1.300075.0+, con el endpoint OTLP encendido, que viene apagado por defecto), vía un Collector de OTel, o directo al endpoint HTTP de la región con SigV4 o API key. Los profilers que no firman requests (como async-profiler) tienen que ir por agente o Collector.
- **EKS ya integrado**: el add-on v8.0.1+ (o Helm 8.0.0+) puede activar el profiler del agente ADOT para workloads Java.
- **En CloudWatch Omni**: flame graphs, salto directo desde un span lento de una traza al perfil del servicio, y un agente al que le preguntas en lenguaje natural. Los coding agents acceden vía la skill aws-observability del Agent Toolkit — o sea, tu agente de código puede ver qué funciones consumen más CPU en producción y optimizar contra medición, no contra análisis estático.
- **Detalles finos**: datos visibles 1–3 minutos después del primer export, retención de 7 días no configurable, disponible en todas las regiones comerciales salvo Tel Aviv, Bahrain y UAE.

El riesgo real no es de AWS sino del estándar: **OTel profiles sigue siendo señal Alpha** y el formato puede cambiar de forma incompatible. Si automatizas contra esto, asume refactor futuro.

## Observations: AIOps sin escribir reglas

Observations mira la telemetría que ya mandas, decide qué señales vigilar por servicio o agente de IA, aprende baselines, detecta anomalías y las **agrupa en "observaciones"** con título, resumen, razonamiento causal, servicios afectados y evidencia. Sin umbrales ni reglas de detección.

- **Contexto de agrupación**: dependencias entre servicios, más (opcional) código de GitHub y eventos de cambio de AWS — deploys y cambios de configuración. O sea: correlaciona el "se cayó" con el "qué cambiamos".
- **Severidad Alta/Media/Baja**: mide cuánto del sistema está en riesgo, no qué tan seguro está CloudWatch.
- **Tiempos de cocción**: anomalías desde ~2 horas, baselines estables tras ~24. Servicios con poco tráfico demoran más.
- **Consumo**: UI de Omni, API, notificaciones a PagerDuty o Slack, e investigación automática por severidad. Viene activado por defecto en los Omni spaces nuevos — revisa eso si no quieres sorpresas.
- **Regiones**: la doc oficial lista tres por ahora (us-east-1, us-west-2, eu-west-1), aunque el anuncio enlaza una lista más larga. Confía en la lista corta hasta que AWS acomode sus propias páginas.

## La lectura práctica

Profiles es la mitad más útil hoy: flame graphs nativos, el puente traza→perfil y agentes leyendo perfiles son ganancia inmediata. Observations, en cambio, merece el tratamiento esceptico que merece todo AIOps: córrelo en un espacio no productivo, míralo un mes y recién ahí decídele el pager a alguien. Y anota en el calendario el día que salga del preview, porque el precio posterior no está dicho y CloudWatch tiene historia con las facturas sorpresa.

**Fuentes:** [DEV Community – CloudWatch Profiles and Observations: Two Previews](https://dev.to/damogallagher/cloudwatch-profiles-and-observations-two-previews-both-free-for-now-4f0f) · [AWS – CloudWatch Profiles (docs)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Profiles.html) · [MWPro – CloudWatch Profiles Preview](https://mwpro.co.uk/blog/2026/11/30/amazon-cloudwatch-now-supports-profiles-preview/) · [MWPro – Observations for Incident Detection](https://mwpro.co.uk/blog/2026/11/30/observations-in-amazon-cloudwatch-for-proactive-incident-detection-preview/)
