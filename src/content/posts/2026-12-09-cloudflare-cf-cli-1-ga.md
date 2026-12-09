---
title: "Cloudflare lanza cf CLI 1.0: 2.900 comandos listos para agentes de IA"
author: "Nauta Lab"
pubDatetime: 2026-12-09T18:30:00Z
slug: cloudflare-cf-cli-1-ga
featured: false
draft: false
tags:
  - DevOps
  - Cloudflare
  - Cloud
  - Open Source
description: "Cloudflare liberó cf 1.0, su nueva CLI con más de 2.900 comandos generados por esquema y pensada para desarrolladores y agentes de codificación."
---

![Ilustración editorial de una terminal de línea de comandos con engranajes de nube y un agente de IA escribiendo comandos](../../assets/images/2026-12-09-cloudflare-cf-cli-1-ga.jpg)

## Qué pasó

El 8 de diciembre Cloudflare marcó la **disponibilidad general de cf, su nueva CLI**, y la puso como el cliente recomendado para cualquier proyecto nuevo o existente. La apuesta es clara: reemplazar la vieja wrangler por una herramienta única que controle **todo** el stack de Cloudflare.

El número que resume la jugada: **más de 2.900 comandos**, generados automáticamente desde el esquema de la API de Cloudflare. No es un listado escrito a mano; es la superficie completa de la plataforma expuesta como CLI.

## Pensada para agentes, no solo para humanos

Lo más interesante no es el volumen, sino el diseño. cf llega con:

- **Salida JSON de primera clase** en todos los comandos, para que scripts y pipelines la consuman sin parseo frágil.
- Un **cloudflare.config.ts tipado** que reemplaza la configuración ad-hoc por algo con autocompletado y validación.
- Soporte para **Vite 8** y un modo pensado para **agentes de codificación** (con variable de entorno tipo AI_AGENT que ajusta el formato de salida a lo que un agente entiende mejor).

En resumen: Cloudflare está preparando su CLI para que la usen tanto un dev como un agente de IA que automatiza deploys. Es la misma jugada que vimos con otras herramientas de infraestructura este año.

## Qué significa para los equipos

Si ya usas wrangler, no hay pánico: convive, pero la migración es el camino. Si estás empezando, cf es el default. Para plataformas que arman CI sobre Workers, R2 o Pages, una CLI unificada con JSON nativo simplifica harto la automatización.

El patrón de fondo es el que se repite en todo el ecosistema: **interfaces de infraestructura diseñadas para ser consumidas por máquinas**, no solo por personas.

**Fuentes:** [Cloudflare Changelog](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) · [App Developer Magazine](https://appdevelopermagazine.com/cloudflare-cli-1.0-is-generally-available/) · [Emergent](https://emergent.sh/news/cloudflare-cf-cli-1-0-ships-2-900-agent-ready)