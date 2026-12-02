---
title: "Anthropic confirma que su IA encontró una debilidad teórica en el cifrado post-cuántico (pero no es el apocalipsis)"
author: "Nauta Lab"
pubDatetime: 2026-12-02T21:30:00Z
slug: anthropic-claude-debilidad-post-cuantico
featured: false
draft: false
tags:
  - Seguridad
  - Criptografía
  - IA
description: "Cuatro papers de Anthropic muestran que versiones no liberadas de Claude hallaron un ataque teórico a ML-KEM y ML-DSA, los estándares que debían resistir a los computadores cuánticos. Impracticable hoy."
---

![Ilustración editorial de una estructura de rejilla cristalina que sostiene un candado, con una grieta fina iluminada recorriendo uno de sus patrones repetidos](../../assets/images/anthropic-claude-debilidad-post-cuantico.jpg)

Después de días de rumores que llegaron hasta Westminster y el Banco de Inglaterra, llegó la respuesta formal de Anthropic — y es más matizada que el titular. La compañía publicó **cuatro papers** en los que versiones no liberadas de sus modelos Claude encontraron un método por el cual un computador cuántico podría, **en teoría**, atacar dos de los estándares de cifrado post-cuántico elegidos por NIST en 2024: **ML-KEM**, que establece conexiones seguras, y **ML-DSA**, que verifica autenticidad de mensajes y software. La noticia fea primero: RSA, el cifrado que sostiene internet hoy y del que se rumoreaba que había sido roto, **no está involucrado**.

## Qué encontraron exactamente

Los estándares post-cuánticos encierran los datos en una estructura matemática de retículas (*lattices*) increíblemente compleja, construida con **un diseño repetido para mantenerla rápida y eficiente**. Ese patrón repetido resultó ser el punto débil: los modelos de Claude descubrieron cómo aprovechar la estructura para rodear la protección, según describen los investigadores en los papers.

Anthropic fue enfática en calibrar el alcance: *"Los resultados no tienen consecuencias prácticas para los sistemas de seguridad actuales"*, escribió en X, agregando que **testearon si el método podía extenderse a una amenaza práctica contra esquemas desplegados — y no pudo**. La empresa aclaró además que los hallazgos no tocan RSA-2048, protagonista de los rumores del fin de semana que incluso Elon Musk amplificó y que ya revisamos por acá.

## Un ataque que necesita más qubits que átomos

La barrera entre teoría y pánico se llama escala. Los investigadores estiman que el ataque requeriría un computador cuántico **tan masivo que podría no existir jamás** — más qubits que átomos hay en el universo observable, según los cálculos citados. Para contexto: las máquinas cuánticas actuales operan con cientos o miles de qubits ruidosos, no trillones de trillones.

Pero el hallazgo no es irrelevante. Anthropic admite que los resultados **bajaron su confianza de largo plazo** en el tipo de matemática detrás de ambos estándares, ya desplegados a escala por Signal y Amazon, entre otros. La implicancia estratégica: si la estructura repetida es explorable, el camino correcto podría ser **diversificar los estándares** en lugar de apostar todo a una familia criptográfica.

## ¿Señal temprana o circo de prensa?

La reacción de la comunidad está dividida. Unos celebran que la IA esté encontrando debilidades *antes* de que los computadores cuánticos lleguen — mejor que un adversario lo descubra después. Otros cuestionaron el manejo: la criptógrafa de Google **Sophie Schmieg** fue directa — *"el paper no debió pasar por el ciclo de prensa"* — criticando el hype previo a la publicación.

El timing tampoco ayuda a despejar dudas: el anuncio llega junto a la decisión de Dario Amodei de **retrasar el pretraining del próximo modelo** por estándares más altos de seguridad, un paquete que mezcla prudencia con marketing en proporciones debatibles. Para los equipos de infraestructura, la lectura práctica es menos dramática pero real: la migración a PQC sigue siendo urgente, y hoy existe un motivo adicional para no casarse con una sola implementación.

**Fuentes:** [TechXplore](https://techxplore.com/news/2026-12-anthropic-ai-holes-global-cybersecurity.html) · [Real News No BS](https://www.realnewsnotbs.com/2026/12/02/anthropic-says-its-ai-found-a-theoretical-weakness-in-post-quantum-encryption-not-a-real-world-threat/) · [Sky News](https://news.sky.com/story/anthropic-has-worked-out-how-to-kill-the-internet-in-theory-13618827) · [AP](https://apnews.com/article/anthropic-encryption-cryptography-lattice-88c9148acb3)
