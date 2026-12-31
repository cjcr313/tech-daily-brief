---
title: "Anthropic lanza Claude Opus 5.6 y Sonnet 5.6 con salvaguardas reforzadas"
author: "Nauta Lab"
pubDatetime: 2026-12-31T13:00:00Z
slug: claude-opus-5-6-sonnet-5-6-anthropic
featured: false
draft: false
tags:
  - IA
  - Anthropic
  - Modelos
  - Seguridad
description: "Anthropic lanza Claude Opus 5.6 y Sonnet 5.6, más inteligentes para código, análisis y diseño, con salvaguardas reforzadas en biología, ciberseguridad y criptografía."
---

![Modelos de lenguaje avanzados con capas de protección en biología, ciberseguridad y criptografía](../../assets/images/2026-12-31-claude-opus-5-6-sonnet-5-6-anthropic.jpg)

Anthropic cerró el año con un lanzamiento doble: Claude Opus 5.6 y Claude Sonnet 5.6, dos modelos "mucho más inteligentes" para código, análisis y diseño, que llegan con un paquete de salvaguardas inusualmente agresivo en áreas de alto riesgo. La gracia es que ambos mantienen el mismo precio que sus antecesores, así que la mejora no viene con recargo.

## Opus 5.6: más profundo, mismo precio

Opus 5.6 es una mejora sustancial sobre Opus 5.5. Anthropic lo describe como más "concienzudo": lee las fuentes en profundidad y verifica su propio trabajo antes de responder. Donde más se nota el salto es en visión y conciencia espacial: arma simulaciones y visualizaciones, ayuda en front-end, lee gráficos y documentos densos, produce modelos 3D y hasta genera sus propias imágenes y videos escribiendo software (no es un modelo de imagen/video como tal).

En benchmarks, Opus 5.6 se instala arriba de la tabla: 57,6% en FrontierCode 2.0 Main (vs 46,2% de Gemini 4 Neon), 73,0% en Terminal-Bench 4.1, y 2219 de Elo en Harvey LAB 2.0 para trabajo legal, muy por sobre GPT-6.3 Astra (1996) y Gemini 4 Neon (1719). También supera a su predecesor en RoboDojo Sim (82,2% vs 59,6%) y en BenchCAD 2.1 para razonamiento visual con herramientas (91,4% vs 82,0%).

## Sonnet 5.6: el nuevo default

Sonnet 5.6 llega como el nuevo modelo por defecto del plan Free en claude.ai, con la misma tarifa por token que Sonnet 5.5. Está pensado para trabajo de alto volumen: en una prueba auditó 540 páginas de documentos de empresa y encontró el 94% de los errores plantados, contra 65% de Sonnet 5.5. En otra, corrigió los 1.048 cambios marcados en un deck con correcciones a mano, mientras Sonnet 5.5 fallaba 44.

Ambos modelos ya están rodando en Claude Duet (el agente proactivo de Anthropic) y sus habilidades espaciales alimentan Claude 3D Builds, un nuevo tipo de artifact para crear y refinar modelos 3D desde instrucciones. De paso, por las fiestas subieron hasta 2x los límites de uso en planes pagos (del 21 de diciembre al 3 de enero).

## Salvaguardas y el umbral CB-2

Lo más llamativo no es el rendimiento sino el freno de mano. Anthropic implementó salvaguardas en biología, ciberseguridad, un tramo acotado de investigación en IA (pretraining de LLMs) y criptografía; en la mayoría de los casos, un clasificador redirige la consulta sensible a un modelo anterior. Opus 5.6 es el primer modelo que, sin estas protecciones, alcanzaría el umbral CB-2 de su Responsible Scaling Policy (expertise para construir armas biológicas o químicas), así que retrasaron su despliegue hasta cerrar esa brecha.

En criptografía, Anthropic y OpenAI encontraron debilidades en algunos algoritmos que protegen datos en internet, hallazgos ya reportados al gobierno de EE.UU. meses atrás, mientras la NSA recomienda migrar a criptografía post-cuántica lo antes posible.

**Fuentes:** [Anthropic — Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/news/claude-opus-5-6) · [System Card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)
