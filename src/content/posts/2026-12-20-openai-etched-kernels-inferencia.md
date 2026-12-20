---
title: "Los modelos de OpenAI escribieron kernels para el chip de Etched y aceleraron la inferencia de DeepSeek"
author: "Nauta Lab"
pubDatetime: 2026-12-20T21:20:00Z
slug: openai-etched-kernels-inferencia
featured: false
draft: false
tags:
  - IA
  - Infraestructura
  - OpenAI
  - Hardware
description: "Los modelos de OpenAI escribieron un kernel de atención para el chip de Etched, llegaron al 97% del roofline en 28 horas y aceleraron la inferencia de DeepSeek."
---

![Chip acelerador de IA con kernels de código fluyendo desde un modelo, alcanzando el techo de rendimiento](../../assets/images/openai-etched-kernels-inferencia.jpg)

## Modelos escribiendo código de bajo nivel

OpenAI publicó un experimento con **Etched** que toca un nervio: sus modelos, con solo la documentación del modelo de programación y la arquitectura del chip, **escribieron y optimizaron un kernel de atención Gated MLA de Kimi-K3**. En **28 horas** llevaron el kernel al **97% del roofline** estimado para esa carga, es decir, al techo teórico de rendimiento del hardware.

No es código de juguete: el kernel resultó **numéricamente correcto** y, al aplicarlo, la decodificación de **DeepSeek-V3.1** se aceleró entre **27% y 116%**, según la configuración. En el caso más alto, más que duplicó la velocidad.

## Por qué importa

El roofline es la barrera que separa lo posible de lo desperdiciado. Que un modelo alcance el 97% de ese techo en un día, para un chip y un workload específicos, es una señal fuerte de que la IA ya no solo escribe aplicaciones: empieza a **optimizar el silicio** al nivel que antes era territorio exclusivo de ingenieros de kernels muy especializados.

La conexión con la conversación de la semana es inevitable: esto es exactamente el tipo de "auto-optimización" que Anthropic y el propio OpenAI vienen mirando con cautela. Un modelo que acelera la inferencia de otro modelo —DeepSeek, nada menos— es un ejemplo en vivo de la IA moviendo la frontera de la propia IA.

## El matiz

Hay que leerlo con calma: se trata de **un** kernel, para **una** carga puntual, en **un** chip. No es que los modelos ya reemplacen a todo el equipo de compiladores. Pero la dirección es clara: la parte más dura de la pila —la que pega directo al hardware— empieza a ser terreno de los modelos.

**Fuentes:** [OpenAI — From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched/) · [Chip Dispatch](https://chipdispatch.com/articles/etched-s-chip-hits-97-of-roofline-with-openai-written-kernels)
