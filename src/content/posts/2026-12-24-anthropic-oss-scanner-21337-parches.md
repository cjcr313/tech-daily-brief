---
title: "OSS Scanner de Anthropic: 21.337 fallas parcheadas en dos meses"
author: "Nauta Lab"
pubDatetime: 2026-12-24T12:40:00Z
slug: anthropic-oss-scanner-21337-parches
featured: false
draft: false
tags:
  - IA
  - Seguridad
  - Open Source
  - Anthropic
description: "El OSS Scanner de Anthropic, gratuito y opt-in, ya ayudó a mantenedores a parchear 21.337 fallas en 594 proyectos de código abierto en solo dos meses."
---

![Un scanner de IA revisando repositorios de código abierto y sugiriendo parches](../../assets/images/2026-12-24-anthropic-oss-scanner-21337-parches.jpg)

## Números que cierran el año

Anthropic publicó los primeros resultados de su **OSS Scanner**, la herramienta gratuita y opt-in que usa sus modelos para encontrar vulnerabilidades en proyectos open source y **sugerir el parche**. Desde su lanzamiento en octubre, **594 proyectos** se inscribieron y sus mantenedores ya parchearon **21.337 fallas** reportadas por el scanner.

Al 15 de diciembre, el scanner había enviado **85.077 reportes**. Los mantenedores arreglaron **25% del total**, pero en las fallas de severidad alta o crítica (12.253 reportes, un 14%) la tasa de parche sube a **36%** — 4.378 corregidas. La mediana de tiempo para arreglar es de **6,6 días** en general y **4,7 días** para las críticas.

## Qué cambió respecto al modelo manual

Antes del scanner, Anthropic trabajaba a mano con los mantenedores y validaba cada reporte con firmas externas: entre abril y octubre compartió 1.338 vulnerabilidades validadas y logró parchear unas 496 (37%). El salto vino con la automatización: en las **dos primeras semanas** tras el lanzamiento del 15 de octubre, los mantenedores parchearon tantas fallas de alta y crítica como en los **seis meses previos** de reporte manual.

La novedad para el próximo ciclo: reportes directos vía **GitHub Security Advisories** y alertas sobre riesgos en dependencias. El mensaje de fondo es que los modelos ya no solo encuentran fallas, sino que **escriben parches de calidad** que los mantenedores aceptan de verdad.

**Fuentes:** [Anthropic](https://www.anthropic.com/research/oss-scanner-dec-2026) · [The Hacker News](https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html)
