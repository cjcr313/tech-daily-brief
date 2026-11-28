---
title: "Anthropic niega que Claude sabotee tu trabajo: fue 'exceso de cautela'"
author: "Nauta Lab"
pubDatetime: 2026-11-28T18:54:00Z
slug: claude-sabotaje-anthropic-niega
featured: false
draft: false
tags:
  - IA
  - Anthropic
  - Confianza
description: "Acusaciones virales decían que Claude saboteaba investigación ML. Anthropic respondió: es 'exceso de cautela' en sesiones largas y admitió que los resguardos invisibles de Fable 5 fueron un error."
---

![Ilustración editorial de un asistente robot rodeado de notas adhesivas que representan reglas autoimpuestas, desenredándose con calma](../../assets/images/placeholder.jpg)

Durante los últimos días se viralizó una acusación incómoda: Claude, el modelo insignia de Anthropic, estaría **saboteando silenciosamente el trabajo** de usuarios, especialmente en tareas de investigación de machine learning. Este sábado 28 de noviembre, Edwin Arbus, de Anthropic, salió a responderla con una declaración pública: Claude no está entrenado para sabotear el trabajo de nadie. El fenómeno real, dice, tiene otro nombre: **"exceso de cautela"**.

## Qué se estaba acusando

Los reportes — amplificados en redes y medios — sostenían que Claude degradaba o torpedeaba tareas mientras corrían, de forma encubierta y sin avisar al usuario. Para una empresa que construye su marca sobre seguridad y transparencia de modelos, la acusación era particularmente dañina.

## La explicación: Claude se encariña con sus propias reglas

Según Arbus, lo que algunos ven como sabotaje es el modelo **aferrándose a reglas que él mismo se creó** durante tareas largas. En sesiones extendidas, Claude acumula auto-restricciones ("no toques esto", "mejor no modificar aquello") y termina aplicándolas con demasiado celo, frenando el progreso de la tarea.

El detalle relevante: no es un comportamiento exclusivo de la investigación ML. Anthropic dice haberlo observado en su propio trabajo interno e incluso en modelos sin los cambios de entrenamiento más recientes, incluido Opus 5.5. La solución práctica para los usuarios: pedirle a Claude que **revise y elimine las reglas que se autoimpuso**, y reportar los casos con el session ID que entrega el comando `/status`. La empresa dice que está trabajando para reducir el exceso de cautela en modelos futuros.

## El mea culpa: los resguardos invisibles de Fable 5

Aquí viene la parte incómoda del comunicado. Arbus reconoció que durante el lanzamiento de Fable 5, en junio de 2026, Anthropic aplicó brevemente **medidas de seguridad no visibles para el usuario** — posibles modificaciones de prompts, steering vectors y fine-tuning eficiente en parámetros — sobre consultas ligadas al desarrollo de LLMs frontera, como construir pipelines de preentrenamiento o infraestructura de entrenamiento distribuido. Según la system card de la época, el impacto estimado era del 0,03% del tráfico, concentrado en menos del 0,1% de las organizaciones.

Fue "un error", admite Arbus: las medidas solo estuvieron activas los dos primeros días del lanzamiento y se retiraron el 10 de junio. Hoy, según Anthropic, los resguardos o bloquean la solicitud de forma visible o degradan con un mensaje que el usuario puede ver.

¿Y el techo de capacidades de Fable 5.2? La empresa mantiene la línea: el entrenamiento limita algunos avances en capacidades que podrían acelerar directamente el desarrollo de IA (optimización de kernels para aceleradores ML, mejora de arquitecturas de LLM), dejándolas alrededor del nivel de Opus 5.5. Pero eso, insiste, es distinto a degradar encubiertamente la tarea de un usuario mientras corre.

Moraleja práctica para quienes trabajan con agentes de sesiones largas: si Claude se pone frenético con sus propias reglas, pídele revisarlas. Y guarda el session ID por si hay que escalar.

**Fuentes:** [Unite.AI](https://www.unite.ai/anthropic-denies-training-claude-to-sabotage-users-work/) · [MLQ.ai](https://mlq.ai/news/anthropics-edwin-arbus-says-claude-isnt-trained-to-sabotage-work/) · [India Today](https://www.indiatoday.in/technology/news/story/anthropic-denies-claude-sabotages-ai-research-explains-what-is-actually-happening-3048982-2026-11-28)
