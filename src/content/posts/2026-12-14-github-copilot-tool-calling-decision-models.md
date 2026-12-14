---
title: "GitHub Copilot encadena tools y decide en una sola pasada"
author: "Nauta Lab"
pubDatetime: 2026-12-14T20:45:00Z
slug: github-copilot-tool-calling-decision-models
featured: false
draft: false
tags:
  - IA
  - DevOps
  - GitHub
  - Agentes
description: "GitHub lanza en preview el tool calling programático y los decision models de Copilot: menos roundtrips de razonamiento y respuestas estructuradas en una sola pasada."
---

![Asistente de desarrollo encadenando múltiples herramientas y emitiendo una decisión estructurada en una sola pasada](../../assets/images/2026-12-14-github-copilot-tool-calling-decision-models.jpg)

## El problema: cuánta IA necesitas a las 2 AM

Cuando el checkout se cae diez minutos después de un deploy, lo primero que un ingeniero quiere es saber qué cambió, si el error está confinado a una región y quién es el dueño del servicio. Para eso no necesitas un razonamiento de horas: necesitas pasos **predecibles** y una decisión **confiable**. GitHub y Grafana vienen empujando justo esa idea: **IA más específica, no necesariamente más grande**.

## Tool calling programático

El **10 de diciembre**, GitHub puso en *public preview* el **tool calling programático** en Copilot. La idea: en lugar de hacer un *roundtrip* de razonamiento por cada paso, Copilot escribe un **programa corto en JavaScript** que llama varias herramientas, filtra el output y le devuelve al modelo solo lo relevante.

En la práctica, si ya sabes que después de consultar el ID del deployment viene el siguiente paso, no tiene sentido pagar una ronda extra de razonamiento. El programa corre en un **entorno restringido**, y cada llamada a herramienta sigue pasando por los **permisos y hooks** existentes del equipo. Menos latencia, menos tokens, y sin regalar control.

## Decision models

Dos días después, el **12 de diciembre**, GitHub sumó los **decision models** en *public preview*. Sirven para responder **preguntas estructuradas**, como "¿esto amerita escalar a on-call?". El SDK permite plantear **hasta 32 preguntas** contra el mismo contexto en una sola request.

La jugada es parecida a lo que hace Grafana por el lado de operaciones con su modelo **O11y-1 Flash** (27B, pesos abiertos) y su familia de "jueces" que evalúa si un agente hizo lo que se le pidió. Todo apunta a lo mismo: **separar el razonamiento pesado de las decisiones chicas y frecuentes**.

## Por qué importa

Para equipos de plataforma, esto cambia la conversación de "qué modelo uso" a **"qué decisiones diseño dentro de la plataforma"**. Y son decisiones que alguien te va a pedir justificar cuando llegue la cuenta. La tendencia es clara: agentes más baratos, con herramientas acotadas y evaluadores dedicados, en vez de un solo modelo gigante que intenta hacerlo todo.

**Fuentes:** [GitHub Changelog — Programmatic tool calling](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/) · [GitHub Changelog — Decision models](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot/) · [Platform Engineering](https://platformengineering.com/features/this-week-in-platform-engineering-december-14-2026/)
