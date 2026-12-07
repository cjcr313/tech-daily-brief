---
title: "OpenAI y Anthropic confirman que su IA halló debilidades en la criptografía actual"
author: "Nauta Lab"
pubDatetime: 2026-12-07T20:00:00Z
slug: openai-anthropic-confirman-fallas-criptografia-p256
featured: false
draft: false
tags:
  - Seguridad
  - Criptografía
  - IA
description: "OpenAI y Anthropic revelan que sus modelos no públicos encontraron fallas matemáticas en la criptografía actual. Chrome, Edge y Firefox ya planean abandonar la curva P-256."
---

![Curva elíptica P-256 con una grieta iluminada, rodeada de candados digitales en tensión](../../assets/images/openai-anthropic-confirman-fallas-criptografia-p256.jpg)

La saga que partió como un rumor de pasillo —"¿la IA rompió RSA?"— acaba de dar su giro más concreto. Este sábado, **OpenAI y Anthropic publicaron una declaración conjunta** confirmando que sus modelos de IA, versiones que nunca salieron al público, **encontraron de forma independiente debilidades matemáticas en la criptografía que se usa hoy**. No son bugs de implementación: son fallas en la base matemática de los criptosistemas. Y aunque ninguna de las dos dice qué algoritmo es, el dedo apunta fuerte a **P-256**, la curva elíptica que protege buena parte del HTTPS del mundo.

## Qué se confirmó exactamente

El comunicado tiene tres puntos que importan. Primero, los hallazgos fueron **comunicados en privado al gobierno de EE. UU.** y son los que gatillaron el alerta de la NSA de la semana pasada, esa que pedía acelerar la migración a criptografía post-cuántica (PQC). Segundo, las debilidades **no afectan los estándares post-cuánticos de NIST** ni son lo mismo que el ataque a criptografía de retículas (*lattices*) que Anthropic publicó a inicios de mes. Y tercero, "no representan una amenaza inmediata para el público".

Traducción: la IA encontró una puerta teórica, no una llave para abrir tu banco mañana. Pero es suficiente para que la industria se haya puesto las pilas en serio.

## Los navegadores mueven ficha (y rápido)

La parte más accionable no la dijeron las labs, la hicieron los navegadores. **Google (Chrome) y Microsoft (Edge) cambiarán sus políticas de confianza por defecto en marzo de 2027**: los sitios cuyo certificado dependa de una CA con clave ECDSA P-256 empezarán a mostrar advertencias. Microsoft, además, planea **retirar la confianza en los certificados raíz P-256 de Windows en febrero de 2027**.

**Mozilla** fue incluso más explícito: su equipo de criptografía asume que "al menos un criptosistema asimétrico ampliamente desplegado podría estar al alcance de actores estatales bien financiados", y evalúa migrar a curvas más fuertes como P-384 o RSA-4096, o saltar directo a PQC.

Bruce Schneier, referencia obligada en el tema, soltó que una fuente confiable le dijo que **P-256 había sido "rota"**, aunque sin detalles. Y el dato que dimensiona el problema: según Bitsight, **el 43% de los certificados** emitidos entre abril y mayo usaban claves de suscriptor P-256. Por eso Let's Encrypt ya está empujando claves más grandes.

## El fondo de la historia

Lo que cambia de verdad es la narrativa. Hace una semana era "rumor". Hoy son **dos de las labs más grandes del planeta confirmando, con un comunicado coordinado**, que la IA encontró grietas en los cimientos de la criptografía clásica. Ambas adelantaron sus propios plazos de migración a PQC a la **primera mitad de 2027**, con los sistemas críticos incluso antes.

Para equipos de infraestructura y seguridad el mensaje es simple: la migración a criptografía post-cuántica dejó de ser un tema de roadmap 2029. Es un proyecto de 2027.

**Fuentes:** [OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography/) · [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) · [SecurityWeek](https://www.securityweek.com/openai-anthropic-confirm-cryptographic-flaws-as-browsers-move-away-from-p-256/) · [Schneier](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
