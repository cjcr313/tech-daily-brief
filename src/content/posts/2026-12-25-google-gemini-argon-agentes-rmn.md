---
title: "Agentes de Google descifran moléculas desde espectros NMR con 95% de acierto"
author: "Nauta Lab"
pubDatetime: 2026-12-25T21:00:00Z
slug: google-gemini-argon-agentes-rmn-moleculas
featured: false
draft: false
tags:
  - IA
  - Open Source
  - Google
description: "Google Research logra 95% de acierto top-1 descifrando estructuras moleculares desde espectros NMR con un sistema multiagente sobre Gemini 4 Argon y el harness /teamwork de Antigravity."
---

![Espectro NMR transformándose en estructura molecular con agentes de IA](../../assets/images/2026-12-25-google-gemini-argon-agentes-rmn.jpg)

## El experimento

Google Research armó un sistema multiagente sobre **Gemini 4 Argon** que resuelve **19 de 20 problemas** de un test de química: convertir espectros de resonancia magnética nuclear (NMR) crudos en la estructura molecular exacta. En top-1 alcanza **95%**, y si dejas que el correcto aparezca entre sus tres primeros candidatos, llega a **100%** (20 de 20).

La receta mezcla varias piezas: el modelo base Gemini 4 Argon, orquestación con el harness **/teamwork de Antigravity**, simulación 3D con **NMRNet** (construido sobre Uni-Mol) y reglas de química, herramientas de quimioinformática y principios físicos. Los autores son Hadi Tavassol y Eric First, del equipo de investigación de Google.

## Por qué importa

El dato que Google más destaca es que la orquestación **casi duplicó el rendimiento** del mismo modelo corriendo solo. O sea, la ganancia no viene de un modelo más grande, sino de coordinar varios agentes y acotarlos con reglas deterministas y modelos especializados.

Ese patrón es replicable para cualquiera que esté armando agentes en un dominio técnico: usar un modelo general fuerte como base, restringirlo con reglas del dominio y devolver candidatos rankeados en vez de una sola respuesta.

Con ojo, eso sí: el benchmark es chico (20 problemas) y los números son auto-reportados por Google, no validados de forma independiente. Se lee mejor como una señal prometedora que como una afirmación general. El equipo ya mira el siguiente paso: llevar estos flujos agenticos hacia "asociaciones biomoleculares", pensando en diseño de fármacos y materiales.

**Fuentes:** [Google Research (vía AI Weekly)](https://aiweekly.co/alerts/google-research-nmr-agents-solve-95-of-molecular-structures-nearly-double) · [Emergent](https://emergent.sh/news/google-gemini-4-argon-agents-solve-nmr-problems)
