---
title: "Google y Harbor unifican ATIF v2.0, el formato para auditar lo que hacen los agentes de IA"
author: "Nauta Lab"
pubDatetime: 2026-12-31T20:00:00Z
slug: google-harbor-atif-v20-trayectorias-agentes
featured: false
draft: false
tags:
  - Observabilidad
  - IA
  - OpenTelemetry
  - Agentes
description: "Google y Harbor lanzan ATIF v2.0, un formato abierto para registrar trayectorias de agentes de IA con streaming de eventos y llamadas a herramientas normalizadas."
---

![Flujo de eventos de agentes de IA normalizados en un formato único de observabilidad](../../assets/images/2026-12-31-google-harbor-atif-v20-trayectorias-agentes.jpg)

Registrar qué hizo un agente de IA —qué le pediste, qué respondió, qué herramientas llamó y qué salió de cada una— sigue siendo un desorden: cada harness (Claude Code, Codex, Gemini CLI, el que sea) escribe ese historial a su manera, y los equipos que corren varios terminan manteniendo un parser por cada uno. Google y el proyecto Harbor decidieron atacar ese problema de frente y publicaron la versión 2.0 de ATIF, el *Agent Trajectory Interchange Format*, un formato abierto para grabar corridas de agentes.

## Qué cambia en la versión 2.0

La idea de fondo es simple: una trayectoria es el registro completo de una corrida de un agente. El anuncio cita una encuesta a 30 conversores existentes que encontró cinco nombres distintos para los tokens de escritura en caché y seis para los errores de herramientas. Eso es fragmentación pura.

ATIF v1 guardaba toda la corrida como un único documento JSON de turnos ya terminados. En v2.0, el harness va agregando una línea JSON por evento *mientras* el agente trabaja, así que lo ya escrito sobrevive a un crash. Después, una pasada determinista de consolidación pliega esos eventos en un segundo archivo de pasos ordenados, listo para evaluación, análisis o entrenamiento.

Cada llamada a herramienta pasa a vivir en un único registro `Action` con su salida, timing y estado de error. Se conserva la llamada original del harness, pero un overlay canónico opcional mapea herramientas equivalentes —Bash y `exec_command` se normalizan a un `shell_command` común. Subagentes, reintentos, rewinds y forks se convierten en trayectorias hermanas enlazadas por IDs de padre, lo que evita joins recursivos en SQL.

## Por qué importa para la observabilidad

Para los equipos de evaluación, el efecto práctico es grande: preguntas tipo "¿qué agente falla más con comandos de shell?" se responden con una sola consulta que cruza varios harnesses. Las salidas grandes se pueden reducir a una vista previa en línea, guardando el contenido completo aparte por hash.

Hay una salvedad honesta: la alineación con OpenTelemetry todavía está en progreso, y una trayectoria por sí sola no te dice si el resultado final fue correcto. Varios equipos de Google habían construido su propia implementación interna y concluyeron que ATIF —que nació en Harbor, el framework de evaluación de los creadores de Terminal-Bench— ya era lo más parecido a un formato compartido. Ambas cosas se fusionaron mediante un RFC público. Pereira Braga, arquitecto jefe de observabilidad en Google y coautor de la propuesta, apuntó justamente a esa fragmentación pasada como el problema a resolver.

**Fuentes:** [InfoQ — Google and Harbor Converge on ATIF v2.0](https://www.infoq.com/news/2026/12/google-harbor-atif-v20/) · [Google Open Source Blog](https://opensource.googleblog.com/2026/12/one-open-format-for-ai-agent-trajectories-why-were-building-atif-v2-0-with-harbor.html) · [Especificación ATIF v2.0](https://atif.harborframework.com/spec/v2.0)
