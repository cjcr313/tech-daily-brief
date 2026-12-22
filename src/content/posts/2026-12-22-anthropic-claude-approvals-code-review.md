---
title: "Anthropic rehace su code review con Claude Approvals y corta los reverts en dos tercios"
author: "Nauta Lab"
pubDatetime: 2026-12-22T21:00:00Z
slug: anthropic-claude-approvals-code-review
featured: false
draft: false
tags:
  - DevOps
  - IA
  - Anthropic
  - Code Review
description: "El volumen de PRs de Anthropic se duplica cada 45 días y el code review humano reventaba. Claude Approvals, su motor de políticas, recortó los reverts en dos tercios."
---

![Flujo de revisión de código automatizado donde un motor de políticas decide qué cambios pasan sin aprobación humana, con ramas y checks de calidad](../../assets/images/2026-12-22-anthropic-claude-approvals-code-review.jpg)

## El cuello de botella

Anthropic contó su propio drama de ingeniería: el volumen de pull requests en el CLI de Claude Code y las apps web, desktop y móvil **se duplicó cada 45 días**. Entre junio y noviembre de 2026, los cambios mergeados por semana crecieron más de **12 veces**, de 3.099 a 38.876.

Con esa presión, los equipos cayeron en dos patrones insostenibles: algunos crearon "canales de stamp" en Slack para desbloquearse mutuamente, y otros mantuvieron reviews manuales estrictas que terminaron en **semanas de backlog**.

El punto clave que deja Mohamed Hegazy en el blog de Anthropic: sumar un revisor de IA **no resuelve nada si un humano igual tiene que aprobar cada commit**. Cita un estudio de Harvard sobre 655 empresas: los agentes de código subieron el volumen de PRs pero *alargaron* los tiempos de aprobación, pese a que el 79% de esas firmas ya usaban herramientas de code review con IA.

## Claude Approvals: políticas en vez de vibra

La respuesta fue **Claude Approvals**, un motor de políticas determinista (hoy en beta) que reemplaza la ensalada de workflows de GitHub y bots desconectados. Evalúa un set definido de checks y clasificadores finos sobre cada PR.

Tres decisiones de diseño que vale la pena mirar:

- En vez de marcar un archivo entero como "sensible", **clasifica el tipo de cambio** que se está haciendo.
- Detecta si los pushes posteriores a un feedback **alteran la intención o el riesgo** del PR: si el cambio sigue dentro del alcance de un comentario ya aprobado, aterriza sin re-aprobación.
- El dataset de evaluación no se armó con opiniones subjetivas, sino con **12 meses de outcomes reales**: incidentes en producción rastreados a commits, issues de GitHub en tendencia, reverts, regresiones fix-forward y promociones fallidas del canal canary a estable.

Optimizado contra ese dataset, su agente de Code Review **atrapó cerca del 80% de los incidentes históricos reales** a fines de septiembre de 2026.

## El loop de dos niveles

Para bajar el ruido, el sistema saltea drafts por defecto, marca patrones recurrentes una sola vez, ignora nits y problemas preexistentes, y restringe las rondas de seguimiento solo a lo nuevo.

La operación completa es un **loop de dos niveles**: el inner loop evalúa cada cambio con Code Review + escaneo de seguridad + clasificadores de riesgo y lo rutea a cero, uno o dos revisores humanos; el outer loop audita los outcomes de producción y retroalimenta el dataset.

La moraleja para cualquier equipo que esté sintiendo el mismo apretón: el revisor de IA es la mitad de la historia. La otra mitad es **decidir cuándo un humano ya no tiene que mirar**.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/ai-code-review/) · [Anthropic Blog](https://claude.dev/blog/our-prs-doubled-every-45-days/)
