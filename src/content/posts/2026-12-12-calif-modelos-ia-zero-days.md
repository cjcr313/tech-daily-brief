---
title: "Calif usa modelos aún no lanzados de OpenAI y Anthropic para cazar zero-days"
author: "Nauta Lab"
pubDatetime: 2026-12-12T21:00:00Z
slug: calif-modelos-ia-zero-days
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - OpenAI
  - Anthropic
description: "El startup de ciberseguridad Calif usó modelos aún no publicados de OpenAI y Anthropic para encontrar fallas en Java, macOS, iOS y PHP, incluido un exploit de cinco días."
---

![Investigador de seguridad frente a una terminal mientras una red neuronal ilumina vulnerabilidades en el código](../../assets/images/2026-12-12-calif-modelos-ia-zero-days.jpg)

## Modelos que aún no salen, cazando fallas reales

El startup de ciberseguridad **Calif**, liderado por **Thai Duong** (ex-Google Security, una de las mentes detrás de la criptografía en el navegador), reveló que está usando **modelos de acceso anticipado de OpenAI y Anthropic** —es decir, modelos que todavía no están disponibles para el público— para encontrar vulnerabilidades en software ampliamente usado.

¿El resultado? Un botín de fallas de alto perfil que incluye:

- Un **exploit de cinco días en macOS**, una falla de corrupción de memoria.
- Bugs en **Java**, encadenados en un caso con **Keycloak**.
- Una falla en **PHP** que, según los reportes, motivó alertas globales.
- Protecciones de **iOS/iPhone** y de **WeChat** también en la mira.

Según las síntesis de la noticia, uno de los hallazgos de PHP se logró usando **GPT-5.6 Sol**, el modelo de razonamiento de OpenAI.

## El debate que se enciende

La revelación cae justo en medio de una discusión cada vez más ruidosa sobre si los labs deberían **restringir la capacidad de sus modelos para romper código**. Un grupo de criptógrafos publicó en *Scientific American* una advertencia en sentido contrario: impedir que los investigadores usen modelos como Claude para "romper códigos" hace más difícil encontrar nuevas vulnerabilidades, y a la larga puede ser **más riesgoso**.

El caso Calif es el argumento perfecto para ese lado: los mismos modelos que podrían ser un arma en manos de atacantes también son, en manos de defensores, una herramienta para encontrar y cerrar fallas antes de que se exploten. La delgada línea entre *red team* y ataque vuelve a quedar en el centro de la conversación.

## Lo que hay que mirar de cerca

Lo más interesante no es solo que una IA encuentre bugs —eso ya pasa—, sino que **los modelos más capaces para hacerlo aún no están lanzados**. Eso sugiere que los labs están sentados sobre capacidades de descubrimiento de vulnerabilidades que el público todavía no conoce, mientras el ecosistema discute exactamente cuánto de esa capacidad debería estar disponible, para quién y bajo qué controles.

**Fuentes:** [Startup Fortune](https://startupfortune.com/elite-hackers-say-unreleased-openai-and-anthropic-models-now-help-them-break-apple-and-java-software/) · [Scientific American](https://www.scientificamerican.com/article/scientists-call-out-anthropic-openai-saying-preventing-ai-from-codebreaking-is-riskier-in-the-long-term/) · [BigGo Finance](https://finance.biggo.com/news/8244ed41-2af1-431e-9cee-1947087a0ffa)
