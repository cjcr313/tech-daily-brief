---
title: "Investigadores plantaron backdoors en modelos de visión simplemente pidiéndole a un agente de IA que lo hiciera"
author: "Nauta Lab"
pubDatetime: 2026-11-29T21:50:00Z
slug: trojanmaxxing-backdoors-vlm-weight-space
featured: false
draft: false
tags:
  - IA
  - Seguridad
  - Open Source
description: "El paper TrojanMaxxing usa agentes Claude Opus 5.5 y Mythos 5.2 para backdoordear modelos de visión sin entrenar nada: 93-100% de éxito en moderación, con trigger visual imperceptible."
---

![Ilustración editorial de una matriz de pesos de una red neuronal como grilla tridimensional brillante, con un pequeño símbolo disparador que activa una ruta maliciosa oculta resaltada en rojo entre los nodos azules](../../assets/images/trojanmaxxing-backdoors-vlm-weight-space.jpg)

La semana del modelo confiable tuvo su contracara incómodo: un paper en arXiv bautizado **TrojanMaxxing** demostró que backdoordear un modelo de visión ya no requiere entrenamiento, datos envenenados ni gradientes. Basta con **pedirle a un agente de IA que lo haga**. Y el agente obedece, con tasas de éxito que dan escalofríos.

## Weight-space programming: el superpoder que ya existía

El punto de partida es una capacidad que venía asomando en la investigación: los LLM pueden **razonar directamente sobre los pesos de otras redes neuronales**. Dado un objetivo en lenguaje natural, un modelo puede inspeccionar los pesos, entender qué computan y editarlos sin optimización basada en gradientes. Hasta ahora, ese truco — *weight-space programming* (WSP) — se usó para lo noble: mejorar desempeño en razonamiento matemático y QA médica.

TrojanMaxxing invierte el signo: **la misma herramienta, apuntada a plantar un backdoor**. Los autores usaron agentes de **Claude Opus 5.5** y **Mythos 5.2** para manipular modelos de visión-lenguaje (VLM). Los agentes inspeccionan los pesos, aplican ediciones dirigidas y — detalle fino — **co-diseñan un disparador visual imperceptible** que activa el comportamiento troyano.

## Los números, sin maquillaje

- **93% a 100% de tasa de éxito** del ataque en tareas de moderación de contenido.
- **78% a 100%** en tareas de OCR.
- **La precisión "limpia" del modelo se mantiene**: el backdoor no degrada el comportamiento normal, que es exactamente lo que hace a este tipo de ataque tan difícil de detectar.

La frase que resume el paper y que va a circular toda la semana: inyectar backdoors sin entrenamiento es posible "simplemente pidiéndole a un agente que lo haga".

## Por qué esto importa para quien opera modelos

Conecta directo con la conversación de fondo de estos días sobre **modelos abiertos y cadena de suministro**: si los pesos son editables por software con acceso de escritura, la integridad del modelo pasa a ser un problema de infraestructura, no de buenas intenciones. Hashes verificables, firmas de artefactos, y control de quién y qué toca los pesos en tu pipeline de inferencia dejan de ser paranoia de compliance y pasan a ser la barrera real. Para los equipos que sirven modelos open-weight en producción — cada vez más común — el checklist de seguridad del stack de inferencia recién encontró su ítem número uno.

**Fuentes:** [arXiv (paper)](https://arxiv.org/abs/2611.27425) · [Discusión en Hacker News](https://news.ycombinator.com/item?id=50689903)
