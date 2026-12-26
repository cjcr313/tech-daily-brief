---
title: "Cloudflare Radar 2026: los bots ya generan el 60% del tráfico web"
author: "Nauta Lab"
pubDatetime: 2026-12-26T13:00:00Z
slug: cloudflare-radar-2026-bots-dominan-internet
featured: false
draft: false
tags:
  - Seguridad
  - Cloudflare
  - IA
  - Observabilidad
description: "El informe anual de Cloudflare confirma que los bots generan el 60% del tráfico HTML, Claude lidera las peticiones de agentes de IA y el 73% de las conexiones HTTPS ya usan cifrado post-cuántico."
---

![Flujo de tráfico en una red global donde bots y agentes de IA dominan sobre los humanos](../../assets/images/2026-12-26-cloudflare-radar-2026-bots-dominan-internet.jpg)

## El 2026 en que los bots dejaron atrás a los humanos

Cloudflare publicó su **Radar 2026 Year in Review**, y el titular es contundente: por primera vez, **alrededor del 60% de todas las peticiones HTML** que pasan por su red vienen de bots, no de personas. La tendencia no es un espejismo de fin de año: en un conjunto de sitios con tráfico estable, las peticiones automatizadas subieron **94%** entre enero y noviembre, mientras las humanas crecieron "solo" 27%.

Dentro de ese tráfico verificado de bots, la composición cambió de forma notable. Los **crawlers de búsqueda** se triplicaron hasta rondar el 19% en noviembre, y los **crawlers de entrenamiento de IA** se mantuvieron cerca del 18% (con un peak de 25,5% en agosto). Google sigue siendo la fuente dominante de bots autoidentificados, pero su tajada cayó de 37% a 26% durante el año, mientras crecían los bots de OpenAI y Apple.

## Claude lidera (por ahora) el tráfico de agentes en tiempo real

El dato más interesante para el mundo de la IA es el de los **agentes en tiempo real**: esos bots que salen a buscar una página porque alguien acaba de hacer una pregunta. Son la porción más chica del tráfico de bots verificado (apenas 1% en noviembre), pero es el segmento que más dice sobre hacia dónde va la web.

Ahí, **Anthropic Claude superó a ChatGPT en septiembre** y cerró el año liderando con el **50% de las peticiones de agentes de IA** en promedio durante el Q4. Ojo con la letra chica: OpenAI mantiene la huella dominante en el resto de la telemetría de Cloudflare, y en **AI Gateway** sus modelos —jev y gpt-6-luna— fueron los más populares del año.

## Cifrado post-cuántico y una internet más resiliente

Más allá de los bots, el informe deja dos buenas noticias de infraestructura:

- **Post-cuántico:** el 73% de las conexiones HTTPS de humanos ya usan acuerdo de claves/cifrado post-cuántico, frente al ~60% de principios de año.
- **Enrutamiento:** el 70% de las rutas IPv4 ya están cubiertas por una *Route Origin Authorisation* (ROA), y los despliegues de ASPA se multiplicaron por ~50.

Y un guiño a la conectividad por satélite: **Starlink** ya está entre los 5 proveedores más grandes de 114 países y es el mayor en 14.

## La otra cara: la mayoría de las caídas no son culpa de la red

El dato que más duele para los equipos de ingeniería: de las **137 caídas de internet** registradas en 2026, **102 (tres de cada cuatro) fueron por cortes de energía, guerra o acción gubernamental** —factores completamente fuera del control de un equipo de redes. Es el recordatorio anual de que, por mucho que se invierta en resiliencia, la internet sigue siendo tan frágil como la electricidad y la política que la sostienen.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/cloudflare-radar-2026/) · [Cloudflare Radar 2026](https://blog.cloudflare.com/radar-2026-year-in-review/)
