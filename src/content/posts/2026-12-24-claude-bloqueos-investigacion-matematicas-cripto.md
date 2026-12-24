---
title: "Claude se niega a hacer matemáticas: los bloqueos de investigación de Anthropic"
author: "Nauta Lab"
pubDatetime: 2026-12-24T21:00:00Z
slug: claude-bloqueos-investigacion-matematicas-cripto
featured: false
draft: false
tags:
  - IA
  - Anthropic
  - Seguridad
description: "Claude Opus 5.6 bloquea consultas de criptografía y teoría de números, mientras Anthropic publica 222 notas de investigación escritas por su propio modelo."
---

![Un modelo de IA con candados sobre fórmulas matemáticas, y una pila de notas de investigación a medio revisar](../../assets/images/2026-12-24-claude-bloqueos-investigacion-matematicas-cripto.jpg)

## Los clasificadores que se pasaron de conservadores

Lo que Anthropic llamó "salvaguardas conservadoras" en el lanzamiento de **Claude Opus 5.6 y Sonnet 5.6** resultó ser bastante más invasivo de lo anunciado. The Verge lo resumió en el titular: **"Claude ahora se niega a hacer un montón de matemáticas"**. Los clasificadores de seguridad del modelo se disparan con **la mayoría de la investigación en criptografía, teoría de números, teoría de la complejidad y algoritmos cuánticos**, redirigiendo las consultas a un modelo anterior.

El problema es que el filtro no distingue entre criptoanálisis de alto riesgo y **matemática pura**. Un investigador citado por The Verge mostró cómo Claude rechazó un problema de teoría de números que "no tiene aplicaciones criptográficas conocidas". La crítica de fondo: bloquear a lo bruto castiga investigación legítima y manda a los usuarios a modelos sin esas restricciones.

## La ironía: Claude escribió 222 notas que ahora no puede revisar

El detalle que cierra el círculo es casi de comedia. Anthropic publicó el 22 de diciembre un repositorio en GitHub, `anthropics/crypto-notes`, con **222 notas de investigación de criptografía firmadas "By Claude"** —unos 2,7 GB—, incluyendo supuestas demostraciones de problemas abiertos de décadas y una revisión de 17 capítulos sobre la actualización post-cuántica de Bitcoin, más notas sobre Zcash.

La secuencia es absurda: Claude **escribe** un montón de investigación criptográfica y Anthropic la publica como muestra de capacidad, pero el mismo modelo **se niega a revisar o comentar** esas notas cuando los científicos se las devuelven. Varios investigadores reportan que no pueden hacer que Claude valide su propio trabajo.

El episodio deja dos lecciones para la industria: las salvaguardas mal calibradas erosionan confianza tan rápido como la erosionan los modelos sin límites, y "abrir" la investigación generada por IA sin poder auditarla es publicar un PDF gigante que nadie puede contrastar.

**Fuentes:** [The Verge](https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now) · [Quartz](https://qz.com/things-to-know-about-what-claude-opus-5-6-and-sonnet-5-6-limit) · [AI Weekly](https://aiweekly.co/alerts/anthropic-posts-222-claude-authored-crypto-notes-to-github) · [Bitcoin Magazine](https://bitcoinmagazine.com/news/anthropics-claude-publishes-notes)
