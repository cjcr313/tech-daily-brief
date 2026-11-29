---
title: "Antigravity CLI 1.5.17: los custom agents vía ACP consumen 4x tu cuota de Gemini y nadie lo documentó"
author: "Nauta Lab"
pubDatetime: 2026-11-29T21:55:00Z
slug: antigravity-acp-custom-agent-cuota-4x
featured: false
draft: false
tags:
  - DevOps
  - IA
  - Google
description: "Un issue con reproducción minimal muestra que Antigravity CLI 1.5.17 consume exactamente 4x la cuota de Gemini por token al usar custom agents vía ACP; el agente por defecto no se ve afectado."
---

![Ilustración editorial de una terminal de desarrollador con propulsor de cohete quemando cuatro corrientes paralelas de tokens brillantes hacia un embudo, con un medidor circular mostrando agotamiento rápido](../../assets/images/antigravity-acp-custom-agent-cuota-4x.jpg)

La historia más comentada del fin de semana en el mundo dev-tool no fue un lanzamiento sino un **issue de GitHub**: en **Antigravity CLI 1.5.17**, usar un custom agent vía ACP consume **exactamente 4.00 veces más cuota de Gemini por token** que en 1.5.16. Mismo agente, mismo modelo, mismo prompt. Y nada en las release notes lo menciona.

## El bug, medido con lupa

Lo que hace valioso al reporte (más de 500 puntos en Hacker News a esta altura) es el nivel de la reproducción, que huele a ingeniería de plataforma más que a queja de usuario:

- **Agente mínimo de prueba**: un custom agent sin herramientas, con prompt de una línea, en un directorio con solo un `.git/` — eliminada cualquier variable salvo el flag `--agent`.
- **Cliente ACP mínimo por stdio**: initialize → authenticate → session/new → session/set_model → session/prompt, sin servidores MCP ni extras.
- **Línea base medida dos veces**: `agy -p "/usage" --output-format json` hasta que dos lecturas consecutivas coinciden, comparando `remaining_fraction` de `gemini-weekly` y `gemini-5h` entre corridas.

Resultado: **4.00x por token** en ambas cuotas (semanal y de 5 horas) con custom agent, mientras el agente por defecto consume idéntico entre versiones. Un multiplicador tan redondo sugiere contabilidad interna de requests — el mismo prompt procesándose cuatro veces, o un conteo duplicado dos veces — más que consumo real de cómputo.

## Qué hacer mientras tanto

- Si usas custom agents por ACP, **quédese en 1.5.16** y frena el auto-update del binario (`AGY_CLI_DISABLE_AUTO_UPDATE=1`), que actualiza en silencio.
- Verifica tu propia línea base con `/usage` antes de culpar al modelo por la cuota que "se evaporó".
- Si editas código desde un IDE vía **Agent Client Protocol**, mide el consumo por versión de CLI: el protocolo es el mismo, la contabilidad no.

El detalle incómodo es el patrón: una regresión de consumo que no aparece en changelog y solo se detecta midiendo. Para equipos que están migrando sus editores y flujos a ACP, el monitoreo de cuota por cliente pasa a ser parte del trabajo — confía, pero audita.

**Fuentes:** [GitHub Issue #1890](https://github.com/google-antigravity/antigravity-cli/issues/1890) · [Discusión en Hacker News](https://news.ycombinator.com/item?id=50686688)
