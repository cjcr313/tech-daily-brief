---
title: "Cloudflare: las llamadas por ciberataques suben 3.000% por el hacking con IA"
author: "Nauta Lab"
pubDatetime: 2026-12-24T13:00:00Z
slug: cloudflare-aumento-3000-ataques-ia
featured: false
draft: false
tags:
  - Seguridad
  - Cloud
  - IA
  - Cloudflare
description: "Cloudflare reporta un salto de 3.000% en llamadas a su equipo de respuesta a incidentes: los atacantes ya usan agentes de IA autónomos y apuntan a entornos no productivos."
---

![Una ola de ataques automatizados golpeando servidores no productivos de una empresa](../../assets/images/2026-12-24-cloudflare-aumento-3000-ataques-ia.jpg)

## La cifra que enciende la alarma

Cloudflare reveló que las llamadas a su unidad **REACT** de respuesta a incidentes subieron **3.000% desde el 1 de diciembre**. La causa principal: atacantes —incluidos actores estatales— que usan **herramientas de IA autónomas** para ejecutar sus campañas contra objetivos de gobierno y empresas.

El dato calza con un reporte reciente de Reuters: las firmas de ciberseguridad están **rechazando víctimas** porque no dan abasto ante la ola de hackeos potenciados por IA. Cloudflare llama a estos marcos **AOF** (agentic offensive frameworks): automatizan la iteración de técnicas y la prueba masiva de credenciales hasta que algo entra.

## El nuevo punto débil: entornos no productivos

El hallazgo más accionable es el cambio de objetivo. Los ataques con IA tienden a ir **primero donde la defensa es más débil**: ambientes de staging, desarrollo, testing y QA. Esos sistemas suelen no tener el monitoreo, el parcheo ni los controles de acceso de producción.

La recomendación de Cloudflare es directa: **"los sistemas no productivos necesitan seguridad de nivel producción o, mejor, un edge con identidad"**. Y antes de eso, inventariar cada dominio, subdominio y endpoint de API, incluido el shadow IT y los dominios legacy conectados a internet. Para dimensionar el contexto: en el segundo trimestre de 2025, la infraestructura de Cloudflare detuvo un promedio de **190 mil millones de amenazas cibernéticas al día**.

**Fuentes:** [TechCrunch](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/) · [Cloudflare Blog](https://blog.cloudflare.com/)
