---
title: "Google lanza Gemini 4 Live: voz en tiempo real con 0,39 segundos de latencia y más de 2.000 voces"
author: "Nauta Lab"
pubDatetime: 2026-12-03T21:10:00Z
slug: gemini-4-live-voz-tiempo-real
featured: false
draft: false
tags:
  - IA
  - Google
  - Modelos
description: "Google presentó Gemini 4 Live y Live Translate: latencia inicial de 0,39 segundos, 2.000+ voces, video proactivo y traducción simultánea en más de 70 idiomas para agentes de voz."
---

![Ilustración editorial de una onda de sonido transformándose en un diálogo fluido entre una persona y un asistente de voz luminoso](../../assets/images/gemini-4-live-voz-tiempo-real.jpg)

Google anunció **Gemini 4 Live y Gemini 4 Live Translate**, la nueva generación de sus modelos de audio en tiempo real, y el número que define el lanzamiento es la latencia: **0,39 segundos hasta el primer audio**, más de 3x más rápido que Gemini 3.8 Live, que se demoraba más de un segundo en arrancar. En conversación hablada, esa diferencia se siente entre "asistente natural" y "robot con lag".

## Velocidad sin sacrificar el cerebro

El eterno tradeoff de los agentes de voz —rápidos pero tontos, o listos pero lentos— es lo que Google dice haber resuelto. Gemini 4 Live permite **ajustar el nivel de razonamiento según la situación**: respuestas ágiles para turnos simples, más "pensamiento" para tareas complejas. En su nivel alto de razonamiento, el modelo alcanza un **79,6% en Tau Voice v2** (contra 65,1% de la generación anterior) y, cuando una petición requiere tool calls en cadena, **reconoce al usuario de inmediato y sigue conversando mientras trabaja en paralelo**.

El modelo también estrena capacidades para desarrolladores en **Google AI Studio y la Gemini Live API**: más de **2.000 voces listas para producción**, réplica de voz personalizada para proyectos Tier 3 (con verificación de consentimiento verbal), y acentos locales en la app de Gemini para **EE.UU., Reino Unido, India, Indonesia, Corea del Sur y Brasil**.

## Video proactivo: el asistente que habla primero

La función más interesante es el **video proactivo**: Gemini 4 Live puede analizar una cámara o pantalla en vivo y **hablar cuando la escena cambia**, sin que le pregunten. Un caso de uso concreto ya en prueba: **Aira**, cuyo app conecta a personas ciegas o con baja visión con intérpretes visuales humanos, está testeando un prototipo que describe lo nuevo que entra al encuadre sin re-prompts. En los benchmarks públicos de interacción proactiva (OmniInteract, ProactiveVideoQA), el modelo lidera entre los sistemas de streaming reportados.

## Live Translate: del español al hindi a ritmo de conversación

**Gemini 4 Live Translate** reduce el arranque de la traducción en vivo **casi a la mitad** —de más de tres segundos a menos de dos— en **más de 70 idiomas**, con mejor precisión general y reducción automática de eco para uso manos libres en parlantes y wearables. Google lo posiciona en la frontera de Pareto entre calidad y latencia, con avances notables en pares estructuralmente distintos como inglés-hindi.

El despliegue ya comenzó: Gemini 4 Live está disponible en **Antigravity, la app de Gemini** y rodando en **Search** (con respuestas visuales generadas en tiempo real junto al audio); Live Translate llega a **Google Translate y Meet**. Ambos están en camino a los **lentes inteligentes con Gemini integrado** que Google acaba de anunciar. Si estás construyendo agentes de voz, la barra de entrada acaba de moverse.

**Fuentes:** [Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) · [9to5Google](https://9to5google.com/2026/12/02/gemini-4-live/) · [Ars Technica](https://arstechnica.com/ai/2026/12/google-reveals-gemini-4-live-and-gemini-4-live-translate-with-a-major-speed-boost/)
