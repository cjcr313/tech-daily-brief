---
title: "OpenAI apaga hoy seis modelos: GPT-5 y o3 dejan de responder en la API"
author: "Nauta Lab"
pubDatetime: 2026-12-11T13:00:00Z
slug: openai-apaga-gpt5-o3-api
featured: false
draft: false
tags:
  - IA
  - OpenAI
  - API
description: "OpenAI apagó hoy seis modelos de su API: GPT-5, GPT-5-mini, o3 y más. GPT-6.2-sol, GPT-6.1-terra y GPT-6-luna son los reemplazos. Revisa tu código."
---

![Ilustración editorial de un enchufe de API siendo desconectado de una fila de modelos de IA con letreros de retiro, en tonos cálidos](../../assets/images/2026-12-11-openai-apaga-gpt5-o3-api.jpg)

## Qué se apaga hoy

Hoy, 11 de diciembre, OpenAI corta el chorro a seis modelos de su API: **GPT-5, GPT-5-mini, GPT-5-nano, GPT-5-pro, o3 y o3-pro**. No es una degradación gradual: es un apagón. Los IDs hardcodeados y los snapshots dejan de responder en el día, y los fine-tunes heredan la fecha de baja del modelo base.

El aviso se dio con seis meses de anticipación (desde el 11 de junio), pero como siempre, el deadline llegó para varios con el código sin actualizar. Un censo de los 300 proyectos open source de IA más populares encontró que, a días del corte, **4 de 276 seguían usando un modelo en retirada**.

## Los reemplazos

OpenAI ya tiene nombre para cada hueco:

- **GPT-6.2-sol** → reemplaza a GPT-5, o3 y los modelos Pro (estos últimos vía reasoning.mode: pro en la Responses API).
- **GPT-6.1-terra** → reemplaza a GPT-5-mini.
- **GPT-6-luna** → reemplaza a GPT-5-nano.

Ojo con una trampa: **las fechas no son iguales en todas las nubes**. En Azure, GPT-5 sigue listado hasta el **9 de febrero de 2027**, y o3/o3-pro tenían fecha del 19 de noviembre. Si tu stack pasa por Azure, revisa el calendario de Azure, no el de OpenAI.

## Qué hacer ahora

Si tu código nombra alguno de estos seis modelos, hoy es el día de moverlo:

1. Reemplaza el ID del modelo por su sucesor en la tabla de arriba.
2. Revisa los fine-tunes: heredan la fecha del modelo base, así que también mueren.
3. Si estás en Azure, valida la fecha real de retiro en su propia documentación antes de asumir que ya no responde.

Y de regalo: **GPT-4o sigue con vida hasta el 14 de enero de 2027**, pero también está en la lista de despedida.

**Fuentes:** [The AI Controller](https://theaicontroller.substack.com/p/ai-daily-14-six-openai-models-switch) · [The Tech Bag](https://www.thetechbag.com/blog/openai-retires-gpt-5-o3-api-11-december-gpt-4o-14-january) · [DEV Community](https://dev.to/zealot2002/gpt-5-and-o3-are-marked-shut-down-today-the-deprecations-table-still-says-deprecated-and-the-hfl)
