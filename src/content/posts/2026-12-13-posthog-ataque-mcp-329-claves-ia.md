---
title: "Ataque encadenado a PostHog: se llevaron 329 claves de IA en texto plano"
author: "Nauta Lab"
pubDatetime: 2026-12-13T20:30:00Z
slug: posthog-ataque-mcp-329-claves-ia
featured: false
draft: false
tags:
  - Seguridad
  - Observabilidad
  - IA
  - MCP
description: "Entre el 6 y 8 de diciembre un atacante encadenó un bug del servidor MCP de PostHog con una SQL injection y robó 329 claves de IA en texto plano."
---

![Cadena de un candado abierto frente a un panel de observabilidad, con llaves de API cayendo como fichas sueltas](../../assets/images/2026-12-13-posthog-ataque-mcp-329-claves-ia.jpg)

## Qué pasó

Entre el **6 y 8 de diciembre**, un atacante encadenó varios bugs en **PostHog** para meterse a sus sistemas internos. No buscaba data de analytics: iba directo por **claves de proveedores de IA** (OpenAI, Anthropic, Google), que son oro puro porque te dejan correr modelos a costa del dueño de la cuenta.

El saldo: **329 claves de terceros robadas**, todas en **texto plano**, y acceso elevado que le permitió ver nombre y correo de **321 clientes**. PostHog lo reveló recién el 11 de diciembre, después de cerrar todos los vectores que conocía.

## Cómo entraron: la cadena

El ataque es un caso de libro de *chained vulnerabilities*. Primero usaron un **bug en el servidor MCP** de PostHog para mandar requests a servicios internos. Después explotaron una **SQL injection en un endpoint deprecado** y un bug de validación. Cada falla abría la puerta a la siguiente.

Las claves venían de tres fuentes, y ninguna es particularmente sexy:

- Clientes que **pegaron su API key** en el wizard de setup o en queries SQL.
- Usuarios de los clientes, cuyas claves quedaron en los **LLM traces** que los productos mandan a PostHog.
- Las funciones de IA del propio PostHog (resumen y agrupación de traces), que copiaban esos traces a su proyecto interno.

Cuando usas PostHog AI o AI Observability, PostHog guarda el **texto completo de prompts y respuestas**. Si una key va dentro, queda ahí.

## Qué se expuso (y qué no)

PostHog fue claro: **no hay evidencia** de que el atacante descargara eventos de analytics, session recordings ni otro dato de producto. Lo comprometido son las claves y los datos de contacto de esos 321 clientes (menos del **0,5%** de las organizaciones que usan el servicio).

La empresa ya contactó directo a los afectados y dice haber corregido **todos los bugs que el atacante usó**. Además suma protecciones para **escanear el texto plano y borrar claves** automáticamente.

## Qué hacer si usas PostHog

La lección no es nueva, pero pega distinto: **nunca pegues una API key en un prompt, trace o query**. Si usas PostHog AI u observabilidad de LLM, revisa qué metes en los prompts y **rota cualquier key** que haya podido pasar por ahí. Si PostHog te escribió, sigue los pasos del correo al pie de la letra.

**Fuentes:** [PostHog — PostHog got attacked](https://posthog.com/blog/posthog-attack-dec-2026) · [Hol.org — análisis del ataque](https://hol.org/blog/posthog-attack-dec-2026) · [ZeroTB — PostHog MCP breach](https://www.zerotb.ai/blogs/posthog-mcp-breach-llm-traces-soc-2/)
