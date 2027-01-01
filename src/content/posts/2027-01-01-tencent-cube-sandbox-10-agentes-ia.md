---
title: "Tencent Cloud libera Cube Sandbox 1.0: sandbox open source con workspaces persistentes para agentes IA"
author: "Nauta Lab"
pubDatetime: 2027-01-01T12:00:00Z
slug: tencent-cube-sandbox-10-agentes-ia
featured: false
draft: false
tags:
  - Cloud
  - IA
  - Open Source
description: "Tencent Cloud liberó el preview de Cube Sandbox 1.0, plataforma open source para ejecutar código de agentes IA a escala, con workspaces persistentes y despliegue self-hosted."
---

![Sandbox aislado para agentes de IA con un workspace persistente que se reanuda entre pasos](../../assets/images/2027-01-01-tencent-cube-sandbox-10-agentes-ia.jpg)

Otro gigante se sube a la pelea por el sandbox de agentes. **Tencent Cloud** liberó el preview de **Cube Sandbox 1.0**, una plataforma **open source (Apache 2.0)** para ejecutar código y herramientas de agentes de IA a escala. El proyecto ya se había abierto en abril de 2026; lo nuevo es la 1.0 con una pieza que cambia la conversación: **workspaces persistentes**.

## Qué trae la 1.0

La gracia del anuncio es que el workspace de un agente **sobrevive entre pasos**. Un agente puede pausar, y retomar después el mismo entorno —archivos, estado, dependencias— incluso en otra máquina compatible. Eso ataca de frente el problema de siempre de los agentes: cada tool call que arranca desde cero es cómputo y tiempo tirado.

Los puntos clave:

- **Persistencia real**: workspaces que se pausan y reanudan entre ejecuciones y entre máquinas.
- **Self-hosted**: lo corres en tu propia infraestructura compatible, sin depender del cloud de Tencent.
- **Open source de verdad**: Apache 2.0, con `v0.9.1` como último release estable antes de la 1.0.
- **Aislamiento**: entornos aislados para ejecutar código no confiable, el requisito base de cualquier sandbox de agentes.

## Por qué importa

El mercado de sandboxes para agentes está que arde —GKE Agent Sandbox, AWS, Cloudflare, Perplexity— pero casi todo llega atado a un cloud específico. Una opción Apache 2.0 y self-hosted le pega justo al equipo que quiere control total (y que no quiere mandar sus secrets a un proveedor).

Es el mismo patrón que ya vimos con los modelos: los gigantes chinos abren el peso y compiten por adopción antes que por lock-in. Si Cube Sandbox madura, la pregunta deja de ser "qué cloud me da el sandbox" y pasa a ser "qué sandbox me da menos fricción". Para el operador, una alternativa open source en esta capa es una noticia que simplifica la ecuación.

**Fuentes:** [PR Newswire](https://www.prnewswire.com/news-releases/tencent-cloud-previews-cube-sandbox-1-0--an-open-source-sandbox-platform-for-ai-agents-at-scale-302975794.html) · [Data Phoenix](https://dataphoenix.info/news/tencent-cloud-cube-sandbox-one-preview)
