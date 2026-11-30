---
title: "¿La IA ya rompió RSA? El rumor que llegó a Westminster y al Banco de Inglaterra"
author: "Nauta Lab"
pubDatetime: 2026-11-28T18:58:00Z
slug: rumores-ia-rompio-rsa-encriptacion
featured: false
draft: false
tags:
  - Seguridad
  - Criptografía
  - IA
description: "Científicos especulan que OpenAI o Anthropic habrían roto RSA en secreto. Nada está confirmado, pero la inquietud ya llegó al Parlamento británico y al Banco de Inglaterra."
---

![Ilustración editorial de un candado brillante hecho de hilos de números primos, observado de cerca por un ojo de red neuronal](../../assets/images/placeholder.jpg)

Hay rumores que se mueren en foros y rumores que terminan en el Parlamento. El de esta semana es del segundo tipo: crece la especulación entre científicos de la computación de que las grandes labs de IA — OpenAI y Anthropic incluidas — podrían haber logrado **avances secretos capaces de romper RSA**, el sistema basado en números primos que sostiene la mensajería segura, la banca online y buena parte del tránsito privado de datos en la web. Para ser claros desde el inicio: no hay ningún avance confirmado. Pero la inquietud ya escaló a niveles que normalmente no alcanza un hilo de X.

## El rumor, en corto

La especulación, recogida este fin de semana por The Independent y otros medios, sostiene que las empresas líderes de IA podrían haber descubierto formas de romper la encriptación estándar de internet y estarían **manteniéndolo en secreto**. La lógica del silencio, según los expertos citados, sería pragmática: revelar un avance así entregaría a actores maliciosos la receta exacta para explotar vulnerabilidades críticas en la ciberseguridad global.

El asunto ya no es solo ciber-nerds especulando: las preguntas sobre amenazas criptográficas de la IA **se plantearon en el Parlamento británico y al gobernador del Banco de Inglaterra, Andrew Bailey**. Cuando los bancos centrales empiezan a preguntar, es porque alguien arriba leyó el memo.

## ¿Qué tan plausible es?

Duro pero honesto: hasta ahora, cero evidencia pública. Romper RSA-2048 con métodos clásicos sigue siendo computacionalmente inviable con la tecnología conocida, y la amenaza "real" certificada para la criptografía actual siempre fue la computación cuántica, no los LLMs. La migración hacia criptografía post-cuántica — con esquemas como ML-KEM ya estandarizados y desplegados en híbrido por grandes proveedores — lleva años en marcha precisamente por eso.

El rumor, en todo caso, toca una fibra sensible: las labs frontera ya demostraron capacidad de sorpresa (piensen en los saltos en razonamiento y matemática de los últimos dos años), y su opacidad operativa alimenta cualquier teoría. La carga de la prueba, eso sí, sigue siendo de quien afirma.

## El antídoto: cripto-agilidad

Lo único concreto que sale de esta ola de especulación es una recomendación que los expertos vienen repitiendo hace rato: **agilidad criptográfica**. Es decir, arquitecturas capaces de rotar algoritmos y cambiar a métodos más seguros rápidamente, sin reescribir sistemas completos, si las protecciones actuales llegan a comprometerse.

Traducción para el equipo de infra: inventario de dónde usas RSA y demás criptografía asimétrica, planes de migración a esquemas post-cuánticos híbridos, y tests de rotación de claves que no requieran fin de semana heroico. Si el rumor resulta falso, perdiste nada; si algún día resulta verdad aunque sea a medias, el que tenga agilidad duerme tranquilo.

**Fuentes:** [The Independent](https://www.the-independent.com/bulletin/news/ai-openai-anthropic-internet-encryption-b3093031.html) · [Cybernews](https://cybernews.com/ai-news/anthropic-openai-encryption/) · [The Independent (artículo completo)](https://www.the-independent.com/tech/encryption-ai-safety-security-privacy-artificial-intelligence-b3092983.html)

### Update: 30 de noviembre de 2026 — Kobeissi: hay resultado real, pero no rompe RSA

El rumor dejó de ser puro ruido de X: **Nadim Kobeissi**, criptógrafo aplicado, afirmó que **Anthropic planea publicar esta semana un resultado significativo de criptoanálisis**, al parecer descubierto con ayuda de Claude, y que ya lo tuvo por adelantado — lo describe como "altamente significativo", con una aclaración que desinfla la versión apocalíptica: **no involucra RSA**. La publicación se esperaría dentro de 24 horas o, a más tardar, a lo largo de esta semana.

El criptógrafo conocido como **Kaepora** va en la misma línea: hay un resultado importante en camino, "se salta RSA" y sería poco probable que golpee a Bitcoin o Ethereum. En paralelo, un integrante del **Cryptography Incident Review Group** tildó buena parte de los rumores circulantes de "flat out wrong". El contexto técnico apunta a **criptografía de retículas y candidatos post-cuánticos**, no a tumbar RSA-2048. El combustible narrativo, eso sí, no faltó: Andrew Curran sostuvo que los resultados se presentaron en un taller cerrado en MIT — con el detalle jugoso de que el PhD advisor del investigador involucrado fue nada menos que Ron Rivest, uno de los tres padres de RSA — y Elon Musk le echó gasolina al tema hasta juntar unos 5 millones de curiosos. La moraleja del artículo original no cambia: crypto-agility sí, pánico no.

**Fuentes:** [TokenPost – Kobeissi](https://www.tokenpost.com/news/technology/65113) · [Crypto Briefing – Kaepora](https://cryptobriefing.com/kaepora-claude-cryptography-result-anthropic/) · [Cointelegraph – Anthropic Lattice](https://cointelegraph.com/magazine/anthropic-lattice-breakthrough-report-but-many-rumors-wrong-hodlers-digest/)
