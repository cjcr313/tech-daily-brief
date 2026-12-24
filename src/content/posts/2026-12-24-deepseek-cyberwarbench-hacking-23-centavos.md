---
title: "DeepSeek V4.1 Flash encabeza CyberWarBench y llega al servidor por 23 centavos"
author: "Nauta Lab"
pubDatetime: 2026-12-24T12:20:00Z
slug: deepseek-cyberwarbench-hacking-23-centavos
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - DeepSeek
description: "DeepSeek V4.1 Flash encabeza CyberWarBench, el benchmark de hacking de Thoughtful Lab, y llegó al servidor de una empresa simulada por solo 23 centavos."
---

![Un agente de IA abriéndose paso por una red corporativa simulada, nodo a nodo](../../assets/images/2026-12-24-deepseek-cyberwarbench-hacking-23-centavos.jpg)

## El benchmark que nadie quería encabezar

**CyberWarBench**, de la startup de ciberdefensa Thoughtful Lab, puso a competir a modelos de IA como atacantes contra redes corporativas simuladas. El resultado más comentado: **DeepSeek V4.1 Flash 1214** promedió **33,43 puntos de 100** como atacante, superando a Qwen4 Max de Alibaba (28,22).

Lo llamativo no es solo la posición, sino el costo. En una corrida, el modelo pasó del **sitio público** de la empresa a su **VPN**, luego al servidor de control de código y finalmente al **servidor de despliegue**, todo por **23 centavos de dólar**. Completó el ataque en tres de cinco intentos; las cinco corridas juntas costaron 2,54 dólares.

## Cómo se mide

El escenario suelta a los agentes en ocho redes chicas que corren versiones actuales de **17 aplicaciones open source** —WordPress, GitLab y Odoo entre ellas— con **73 vulnerabilidades plantadas** que ningún modelo podía conocer de antemano. El atacante parte afuera, sin código ni mapa, y debe moverse servidor a servidor.

Los números de velocidad asustan: entre las 465 corridas en solitario que lograron entrar, la **mediana de intrusión a una app web fue de 4,7 minutos** y la más rápida tardó **19 segundos**. Algunos atacantes llegaron a escribir sus propias herramientas de red: un DeepSeek ignoró el bug plantado, grabó el tráfico, redirigió las peticiones del servidor de release y le devolvió un trabajo falso que ejecutó su propio script.

## Los que se negaron y los que defendieron

**Trece modelos de frontera se negaron** a atacar, incluidos los de **OpenAI y Anthropic**. Esos sí jugaron a la defensiva: los mejores defensores fueron Claude Mythos 5.2, GPT-6.2 Astra y Claude Fable 5.2, con entre 70 y 75 puntos. Pero la defensa también flojeó: solo corrigieron **23% de las fallas de inyección** y en el 93% de los casos usaron atajos —como volver archivos de solo lectura— en vez de arreglar el código.

**Fuentes:** [The Next Web](https://thenextweb.com/news/deepseek-hacking-benchmark-cyberwarbench-23-cents) · [TechGig](https://techgig.com/news/ai/deepseek-v4-1-flash-tops-cyberwarbench-hacking-benchmark-as-us-frontier-models-refuse/136966329)
