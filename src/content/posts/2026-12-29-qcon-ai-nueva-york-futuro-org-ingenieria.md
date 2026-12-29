---
title: "QCon AI New York: la fábrica de software y el futuro del equipo de ingeniería"
author: "Nauta Lab"
pubDatetime: 2026-12-29T21:00:00Z
slug: qcon-ai-nueva-york-futuro-org-ingenieria
featured: false
draft: false
tags:
  - IA
  - DevOps
  - Agentes IA
  - Arquitectura
description: "Peter Bell (Gather.dev) explica en QCon AI New York cómo los agentes de código obligan a rediseñar procesos, memoria y equipos: de herramientas individuales a fábricas de software."
---

![Ilustración editorial de una fábrica de software con agentes de código, pipelines y orquestación sobre una línea de ensamblaje digital](../../assets/images/2026-12-29-qcon-ai-nueva-york-futuro-org-ingenieria.jpg)

En **QCon AI New York 2026**, Peter Bell —fundador y CTO de **Gather.dev**— tiró una tesis incómoda: el futuro del desarrollo ya está acá, solo que repartido de forma dispareja. No habló de un framework nuevo ni de un modelo más grande, sino de algo más profundo: cómo los agentes de código están cambiando el ciclo de vida del software, la memoria organizacional y hasta las carreras de los ingenieros.

## De herramientas individuales a fábricas de software

El argumento de Bell parte de una idea simple: darle a cada ingeniero una herramienta de coding más rápida, sin tocar el proceso de alrededor, entrega mejoras marginales. El cuello de botella real está en las colas de **review y deployment**. La salida, según él, es dejar de pensar en "power tools" individuales y pasar a **software factories** que comprimen la entrega de punta a punta.

¿Qué compone esa fábrica? Bell listó cinco piezas: infraestructura agéntica compartida, sandboxes aislados, controles de seguridad y gobernanza, un router de modelos, evaluaciones y una librería de skills gobernada. Sobre eso, el núcleo es un **pipeline definition language** tipado y verificable que mezcla pasos de modelo, código y humanos; un orquestador determinista respaldado por una base relacional para reprogramar y reproducir corridas; workers instrumentados con permisos acotados a la tarea; y una UI centrada en tres preguntas: dónde está el trabajo, qué está hecho y qué necesita acción humana.

También marcó dos problemas de ingeniería que siguen siendo difíciles de verdad: garantizar semántica **exactly-once** para efectos externos (mails, actualizaciones de sistemas) y detectar la *liveness* de un agente que se ve sano por fuera pero se quedó pegado por dentro.

## El problema de la memoria (y cómo no degradarla)

Bell dedicó buena parte a cómo los equipos persisten el contexto agéntico. La trayectoria típica: un Markdown único → archivos separados por tema → links y schemas JSON tipados → y al final una mezcla de bases relacionales (sistema de registro), embeddings vectoriales (matching semántico) y grafos (relaciones multi-hop).

El riesgo que advirtió es el **aprendizaje ingenuo**: que los agentes extraigan claims directo desde las transcripciones de sesión. Eso degrada el contexto porque omite alcance y temporalidad —no distingue si una regla aplica a un feature, a un repo o a toda la empresa, ni si vale una tarde o para siempre. Su receta: un pipeline estructurado que extrae claims, los clasifica por impacto, los mapea a una ontología, expone conflictos para revisión humana, actualiza reglas y cierra con un loop secundario que refina el propio pipeline.

## Qué pasa con los equipos y las carreras

En lo organizacional, Bell sostiene que los tamaños de los equipos core van a quedar parecidos (para cuidar conexión humana, cobertura de vacaciones y guardias), aunque las misiones se achiquen a uno o dos devs. En vez de renombrar cargos, propone aclarar tres roles emergentes: **builders** alineados a stream (especifican y verifican, los agentes generan código), **platform/harness engineers** (sandboxes, skills, observabilidad, gobernanza) y **domain specialists** (codifican estándares en skills reutilizables).

El corolario es contundente: cada ingeniero opera cada vez más como un manager coordinando workstreams en paralelo. Y en contratación, los tests de código clásicos se vuelven anacrónicos: Bell prioriza curiosidad, agencia, metacognición y prueba de trabajo real, con una salvedad —los juniors pueden ser los hires más "agent-native" si los acompañas con buenos programas de herramientas.

El cierre fue un empujón a no quedarse atrás: experimentar con las manos, seguir técnicamente profundo y aceptar que el ritmo exige correr solo para mantenerse quieto. La artesanía del código a mano se apaga, sí, pero Bell lo enmarca como una oportunidad inédita para repensar cómo se construye, verifica y gobierna el software.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/future-engineering-org/) · [QCon AI New York](https://newyork.qcon.ai/presentation/newyork2026/future-engineering-org)
