---
title: "OpenAI afirma haber resuelto la conjetura de Birch y Swinnerton-Dyer"
author: "Nauta Lab"
pubDatetime: 2026-12-20T13:00:00Z
slug: openai-conjetura-birch-swinnerton-dyer
featured: false
draft: false
tags:
  - IA
  - Modelos
  - Open Source
description: "OpenAI publicó una supuesta demostración de la conjetura de Birch y Swinnerton-Dyer, uno de los Problemas del Milenio: un paper de ~900 páginas más una formalización en Lean."
---

![Pizarra con ecuaciones matemáticas y un modelo de IA dibujando una demostración formal, estilo editorial tech](../../assets/images/2026-12-20-openai-conjetura-birch-swinnerton-dyer.jpg)

## Qué subió OpenAI

OpenAI volvió a la carga con las matemáticas duras. El 19 de diciembre publicó en GitHub un paper de **896 páginas** titulado *"On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over Q"*, donde afirma haber demostrado la **conjetura de Birch y Swinnerton-Dyer (BSD)**, uno de los siete Problemas del Milenio del Clay Institute, con su premio de US$1 millón incluido.

La gracia no es solo el paper: lo acompañaron con una **formalización en Lean** (el proof assistant que verifica demostraciones de forma mecánica). Según los reportes, la prueba pasó **40 chequeos independientes de Lean en unas tres horas**, lo que la deja mucho más sólida que una simple afirmación escrita a mano.

Lo firma un **modelo interno sin nombre** de OpenAI, no un equipo humano identificable. La empresa ya había tocado otros cuatro Problemas del Milenio este año, así que esta sería la quinta vez que pone la mira en uno.

## Por qué hay que tomarlo con pinzas

Aunque el chequeo en Lean es un filtro serio, hay varios asteriscos:

- **No hay revisión por pares todavía.** La comunidad matemática recién está empezando a leer el manuscrito, y en estos casos la historia (Navier-Stokes, por ejemplo) enseña que entre "afirmamos" y "está demostrado" puede haber un abismo.
- El propio enunciado es engañoso: la versión que OpenAI dice resolver es la **igualdad del rango** para curvas elípticas sobre los racionales. La conjetura BSD completa es más amplia, así que conviene leer la letra chica de qué exactamente probaron.
- Que lo haga "un modelo" plantea la pregunta incómoda de siempre: ¿quién valida la validación cuando el autor no puede explicar su propio razonamiento?

Dicho esto, si la demostración resiste el escrutinio, sería un hito enorme: no solo por el problema en sí, sino porque consolidaría a los modelos como herramientas reales de investigación matemática formal, no solo como generadores de texto bonito.

**Fuentes:** [Tech Bytes](https://techbytes.app/posts/openai-claims-to-have-solved-another-prestigious-millennium-prize-problem/) · [Wikipedia: BSD](https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture) · [alphaXiv](https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture)
