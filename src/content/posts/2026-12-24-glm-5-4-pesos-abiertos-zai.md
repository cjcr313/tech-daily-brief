---
title: "Z.ai libera GLM-5.4: pesos abiertos para su modelo de 754 mil millones de parámetros"
author: "Nauta Lab"
pubDatetime: 2026-12-24T21:00:00Z
slug: glm-5-4-pesos-abiertos-zai
featured: false
draft: false
tags:
  - IA
  - Open Source
  - Modelos
  - GLM
description: "Z.ai libera los pesos abiertos de GLM-5.4, su modelo de 754 mil millones de parámetros con arquitectura Loop Transformer y licencia permisiva."
---

![Un modelo de IA con arquitectura de bucles recurrentes desplegándose en un clúster de servidores con licencia abierta](../../assets/images/2026-12-24-glm-5-4-pesos-abiertos-zai.jpg)

## El gigante chino que se abre

Z.ai cumplió y **liberó los pesos de GLM-5.4** este 23 de diciembre. Es su primer modelo *flagship* construido sobre la arquitectura **Loop Transformer**: un diseño de "profundidad recurrente" que re-ejecuta un bloque de 28 capas dos veces, logrando rendimiento de frontera sin los miles de millones de parámetros extra que usan sus rivales. El resultado son **754 mil millones de parámetros**, con contexto de **1 millón de tokens** y entrada de visión.

El peso de la descarga no es menor: **780 GB en formato MXFP8** (coma flotante de 8 bits con un factor de escala compartido). Nada de pesos "teóricamente abiertos" con letra chica: vienen con **licencia permisiva**, aunque con un tope de ingresos de **US$1.000 millones** para uso comercial, el mismo modelo de límite que ya usa la industria open-weight.

## Dónde correrlo y qué significa

Lo más relevante para equipos de infraestructura es que el despliegue está resuelto de entrada: Z.ai confirmó soporte para **SGLang, vLLM, TokenSpeed y Transformers**, así que no hay que esperar a que los runtimes "se pongan al día" con una arquitectura nueva.

El lanzamiento se suma a una seguidilla de movimientos open-weight desde China en 2026:

- DeepSeek V4.1-Flash sigue dominando Hugging Face en descargas y trending.
- MiniMax y Z.ai venían manteniendo GLM-5.4 "solo API" desde su lanzamiento de noviembre, bajo revisión de seguridad; ahora los pesos salen a la calle.
- La carrera por el modelo abierto más grande se recalienta justo cuando Occidente aprieta controles de exportación de chips.

Para quien quiera self-hosting de un modelo de frontera sin depender de una API cerrada, GLM-5.4 es ahora una de las opciones más serias sobre la mesa, asumiendo que tengas dónde meter 780 GB de pesos y el hardware para moverlos.

**Fuentes:** [Z.ai (X)](https://x.com/Zai_org/status/2135764857261838341) · [AlphaSignal](https://alphasignal.ai/news/z-ai-opens-glm-5-4-a-754b-model-that-loops-layers-to-beat-trillion-parameter) · [CellCog](https://cellcog.ai/blog/glm-5-4/) · [CASRAI](https://casrai.org/news/zai-glm-5-4-open-weights-licence-2026)
