---
title: "Amazon largó Ergo: su primer modelo open-weight con 1,1 billones de parámetros y 2.200 tokens por segundo"
author: "Nauta Lab"
pubDatetime: 2026-12-01T21:08:00Z
slug: amazon-ergo-open-weights-trainium3sr
featured: false
draft: false
tags:
  - IA
  - Cloud
  - Open Source
  - AWS
description: "Amazon lanzó Ergo, su primer modelo open-weight: 1,1 billones de parámetros para coding y agentes, hasta 2.200 tokens/seg en Turbo con Trainium3SR y pesos descargables para blindar el contexto."
---

![Ilustración editorial de un cerebro de circuitos modulares emitiendo ráfagas ultrarrápidas sobre chips custom de un centro de datos](../../assets/images/amazon-ergo-open-weights-trainium3sr.jpg)

Si ayer la pregunta era cómo gobernar agentes, hoy AWS respondió con el músculo: **Amazon Ergo**, su primer modelo open-weight desarrollado internamente. **1,1 billones de parámetros** en arquitectura MoE dispersa, pensado para **coding y workflows agénticos de largo aliento**, con pesos descargables y una carta de presentación que más que modelo parece demostración de silicio: **2.200 tokens por segundo** en modo Turbo.

## Qué hay dentro de Ergo

La arquitectura es la de la frontera: **mixture-of-experts dispersa** — 256 expertos ruteados más un experto compartido por capa, de los cuales solo 8 se activan por cada token, para un total de 55 mil millones de parámetros activos. La ficha en Hugging Face (Amazon-FMR/Ergo) agrega contexto de **1 millón de tokens**, salida máxima de 128.000 y corte de conocimiento en junio de 2026.

La parte de investigación es la más notable: Amazon Frontier Model Research construyó el stack de entrenamiento desde cero, con un sistema **bitwise-determinista y tolerante a fallas** que sostuvo 96% de goodput y **cero loss spikes** de principio a fin. En eficiencia, Amazon estima que el base model corre **19,6 veces más eficiente en cómputo que Kimi K2 Base** en código y 5,9 veces en documentos, con la curva de scaling pegada al pronóstico hasta el cuarto decimal. Quien entrena modelos sabe que eso no es marketing: es disciplina.

## La velocidad como argumento comercial

- Sobre Trainium3 vía Bedrock, Ergo genera **más de 400 tokens/seg de salida** — cuando el rango típico del mercado se mueve entre 25 y 400, según un benchmark de Plotly sobre 79 modelos.
- Citadas por VentureBeat, mediciones de Artificial Analysis ubican a GPT-6 Astra en máximo esfuerzo en ~49 tokens/seg, a Gemini 4 Argon en ~78 y a Claude Opus 5.5 en ~115. Ergo estándar es **tres veces Opus 5.5**; en Turbo, **19 veces**.
- El secreto del Turbo es **Trainium3SR**, un sistema de inferencia disagregada: Trainium3 se hace cargo del prefill y un chip dedicado con SRAM ultrarrápida resuelve el decode — la fase donde hasta la HBM más cara se ahoga moviendo pesos para cada token.

El silicio ya es un negocio en sí mismo: el portafolio custom de Amazon (Trainium, Graviton, Nitro) superó los **US$25 mil millones de run rate anual** en el segundo trimestre y creció a triple dígito anual en el tercero. Jeff Bezos ya adelantó que Trainium4 viene con 10x el cómputo en 2027, y en la capa NVIDIA la misma keynote trajo las instancias EC2 P7 sobre arquitectura Vera Rubin.

## Por qué open-weight, y por qué ahora

La razón estratégica la puso TechCrunch: las empresas quieren proteger su **"exhaust"** — los prompts y el contexto que entregan a los modelos — sin depender de la buena fe de un proveedor cerrado. Hasta ahora, la respuesta open-weight de alto rendimiento venía casi exclusivamente de China (Kimi, DeepSeek); The New Stack lo dice sin rodeos: Ergo **nace para competir con Kimi y DeepSeek**. Con el endurecimiento regulatorio hacia lo chino en puerta, un open-weight de frontera made in USA llega justo.

La postura de Amazon es pragmática: Ergo se puede descargar y correr en infraestructura propia vía SGLang o vLLM (aunque está optimizado para el silicio de la casa), y dentro de Amazon ya se usa selectivamente. La frase del VP de chips Ron Diamant lo resuelve todo: "hay casos donde nos gusta usar Claude, y hay casos donde el tiempo por tarea y el costo por tarea son lo que hay que optimizar — y ahí usamos Ergo".

**Fuentes:** [TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/) · [VentureBeat](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips/) · [About Amazon — Ergo](https://www.aboutamazon.com/amazon-ergo) · [The New Stack](https://thenewstack.io/aws-ergo-model/) · [Trainium3SR](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
