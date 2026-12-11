---
title: "OpenAI lanza GPT-6.3 Astra: escucha y ve de forma nativa para corregir lo que no gustó del 6.2"
author: "Nauta Lab"
pubDatetime: 2026-12-11T21:00:00Z
slug: openai-gpt-6-3-astra
featured: false
draft: false
tags:
  - IA
  - OpenAI
  - LLM
  - Agentes
description: "OpenAI lanza GPT-6.3 Astra a tres semanas del criticado 6.2: percepción nativa de audio y video, modo Persistent de 24 horas y 3× más uso para suscriptores de pago."
---

![Ilustración editorial de un modelo de IA percibiendo sonido y video de forma nativa, con ondas y fotogramas entrando a un núcleo brillante](../../assets/images/2026-12-11-openai-gpt-6-3-astra.jpg)

## Llega a apagar el incendio del 6.2

OpenAI lanzó hoy **GPT-6.3 Astra**, su nuevo modelo flagship, apenas tres semanas después de que su predecesor —GPT-6.2 Astra— se ganara críticas duras de desarrolladores y usuarios enterprise. La velocidad del golpe de timón no es casual: la compañía corre contra su propia reputación (y contra una IPO que se espera para el próximo año).

Sam Altman lo dijo sin vueltas: *"Claramente había cosas que no le gustaron a la gente del 6.2"*. El modelo anterior tenía, según él, una "brillantez punzante" (*spiky brilliance*), pero era incómodo de trabajar, escribía menos claro y entendía peor la intención. El 6.3 apunta directo a eso: más fácil de usar, mejor escritura y mejor comprensión de lo que quieres.

## Qué trae de nuevo

Hay dos novedades estructurales que valen la pena, más allá del pulido de UX:

- **Percepción nativa de audio y video.** Es la primera vez que un modelo Astra tokeniza el sonido directamente y codifica varios fotogramas de video a la vez. En el benchmark LVBench, eso derrumbó el costo de analizar video de una hora en ~95%: de **USD 5,11 a USD 0,26 por respuesta**, subiendo la precisión a 90,6%.
- **Modo "Persistent"** en Codex y la Responses API: el modelo puede correr de forma autónoma por horas (o más de un día) para probar hipótesis, construir tooling propio e iterar sobre resultados.

El precio se mantiene igual que el 6.2 (**USD 8 por millón de tokens de entrada, USD 40 por millón de salida**), con un boost de velocidad del 25% y **3× más uso incluido** de Astra para suscriptores de ChatGPT Plus, Pro y Business. Se está desplegando desde hoy en ChatGPT y Codex para planes Plus, Pro, Business, Edu y Enterprise.

## Los números

En benchmarks, GPT-6.3 Astra quedó primero en el índice **Vals v2.3** de trabajo profesional (71,7%) y superó a Gemini 4 Neon de Google y a Claude Fable 5.2 de Anthropic en **Terminal-Bench 4.1** (67,3%), a cerca de un décimo del costo estimado por tarea de Fable (USD 4,40 contra USD 49,98).

## Qué significa de fondo

El lanzamiento llega en un momento raro para la industria: hace 11 días Altman, Greg Brockman y Dario Amodei (Anthropic) publicaban ensayos sobre frenar los riesgos de la IA frontier. Mientras los laboratorios debaten "bajar el ritmo de la frontera", los ciclos comerciales de producto se aceleran. Y en seguridad, OpenAI dice que amplió sus evaluaciones antes del release: el 6.3 se comporta parecido al 6.2 en la mayoría de las pruebas de alineación.

Para el usuario de a pie, el resumen es simple: OpenAI escuchó, corrigió el rumbo y puso el foco en que el modelo sea un "daily driver" que de verdad se pueda usar.

**Fuentes:** [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/) · [CNBC](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html) · [VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode) · [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)
