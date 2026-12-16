---
title: "Gemini Decision 2: Google estrena un modelo que puntúa decisiones en vez de escribir respuestas"
author: "Nauta Lab"
pubDatetime: 2026-12-16T21:00:00Z
slug: gemini-decision-2-decisiones-probabilisticas
featured: false
draft: false
tags:
  - IA
  - Arquitectura
  - Google
  - Agentes
description: "Google lanza Gemini Decision 2, un modelo que devuelve probabilidades calibradas en lugar de texto: pensado para automatizar decisiones de agentes con confianza medible."
---

![Árbol de decisión luminoso con ramas y medidores de probabilidad sobre un flujo de datos](../../assets/images/gemini-decision-2-decisiones-probabilisticas.jpg)

## No escribe, puntúa

Google puso a disposición **Gemini Decision 2**, un modelo con una lógica distinta a la de un chatbot: en vez de generar texto, **devuelve probabilidades calibradas** para preguntas estructuradas. La idea es que el software (o un agente) reciba una respuesta tipo "sí, con 0.87 de confianza" y decida automáticamente si ejecuta una acción o escala el caso a un humano.

Cada pregunta devuelve una probabilidad con **cero tokens de salida generados**, lo que cambia el costo y la latencia respecto a un LLM tradicional. Es un movimiento directo al problema de fondo de los agentes: para automatizar decisiones de negocio no necesitas un párrafo, necesitas un número con una confianza medible.

## Qué cambia respecto a la versión 1

- **Rango completo [0, 1]:** Decision 1 se quedaba entre 0.01 y 0.99; la versión 2 cubre todo el rango (por ejemplo, un 0.004 para casos extremadamente improbables).
- **Confianza "spread-aware":** la confianza reportada ahora considera la dispersión, no solo el punto medio.
- **Menor latencia al mismo precio.**

El caso de uso típico es el que explica la propia documentación: con una probabilidad y un umbral, el sistema puede **automatizar la acción** o **derivar la incertidumbre** a revisión manual. Es exactamente el patrón que faltaba para que los agentes no se manden solos con un "creo que sí".

## Por qué importa para infraestructura

Para los que operan sistemas, esto es relevante: las decisiones de remediación, enrutamiento o escalamiento se pueden parametrizar con umbrales explícitos en vez de depender del "criterio" opaco de un LLM. Menos tokens, más determinismo y una confianza que se puede auditar. La línea entre "modelo de lenguaje" y "componente de decisión" se está separando, y este es un buen ejemplo.

**Fuentes:** [Google AI Studio — Gemini Decision 2](https://aistudio.google.com/docs/models/gemini-decision-2) · [Google Cloud — Decisions](https://docs.cloud.google.com/gemini/platform/models/gemini/decision) · [Unite.AI](https://www.unite.ai/google-releases-gemini-decision-2-for-probability-based-ai-decisions/)
