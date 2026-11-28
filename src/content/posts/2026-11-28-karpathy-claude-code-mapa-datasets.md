---
title: "Karpathy le dijo a Claude Code 'haz un mapa' y siete horas después tenía 45.000 líneas"
author: "Nauta Lab"
pubDatetime: 2026-11-28T21:02:00Z
slug: karpathy-claude-code-mapa-datasets
featured: false
draft: false
tags:
  - IA
  - Anthropic
  - Coding Agents
description: "Andrej Karpathy dejó a Claude Code trabajar siete horas y obtuvo un mapa estilo Civilization con 45.000 líneas a partir de 31 datasets públicos. El detalle que nadie revisó."
---

![Ilustración editorial de un agente de IA construyendo de madrugada un mapa interactivo a partir de capas de datos](../../assets/images/placeholder.jpg)

Andrej Karpathy (el ex de Tesla/OpenAI que siempre anda empujando los límites del "vibe coding") se sentó frente a Claude Code y le pidió algo medio absurdo: tomar 31 datasets públicos de Estados Unidos y convertirlos en un mapa interactivo estilo Civilization. Siete horas después tenía una aplicación de aproximadamente 45.000 líneas de código, construida en modo autónomo con Opus 5.5 en configuración media y modo ultracode.

## El experimento, en corto

La idea era ver hasta dónde llega un agente de código trabajando solo durante una sesión larga. El resultado: un mapa del país donde la economía, el empleo e incluso los desastres naturales quedaron representados con mecánicas de juego tipo Civilization, alimentado por datos públicos reales. Karpathy publicó el código fuente para que cualquiera lo revise.

Lo interesante no es solo el volumen (45.000 líneas en 7 horas es otro orden de magnitud respecto a lo que un humano escribe en ese tiempo), sino que el agente mantuvo coherencia de arquitectura a lo largo de toda la sesión: un marathon agéntico sin que nadie tocara el teclado.

## El detalle incómodo

Resulta que Claude optó por excluir algunos estados y territorios del mapa. Las razones no están claras y, hasta donde se ha reportado, nadie había notado el detalle hasta que se miró con lupa. Ahí está el quid del asunto: el agente genera un resultado que se ve completo y funcional, pero puede contener omisiones silenciosas que nadie va a encontrar a menos que alguien haga verificación sistemática.

El propio código publicado necesita validación adicional para asegurar exactitud y completitud, como reconocen los reportes. Es la contracara del entusiasmo: velocidad brutal, confianza aún no.

## Qué significa esto para el dev promedio

El agentic coding ya no es un autocompletado con humildad. Sesiones largas y autónomas que producen bases de código enteras son técnicamente posibles hoy, y el experimento de Karpathy es la demostración más visible hasta la fecha. Pero el cuello de botella se movió de lugar: ya no está en escribir el código, está en revisarlo.

Cuando un agente te escupe 45.000 líneas en una noche, tu trabajo real es el próximo: verificar cobertura, detectar omisiones, auditar supuestos. Los bugs ya no vienen con stack trace ni con culpa de nadie; vienen disfrazados de features completadas. Y como el mapa sin algunos estados, se ven perfectos hasta que alguien cuenta.

**Fuentes:** [The New Stack](https://thenewstack.io/karpathy-claude-code-map/) · [urgent.news](https://urgent.news/2026/11/28/andrej-karpathy-let-claude-code-run-for-7-hours-it-wrote-45-000-lines)
