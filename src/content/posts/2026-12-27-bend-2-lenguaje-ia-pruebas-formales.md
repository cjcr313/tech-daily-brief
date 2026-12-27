---
title: "Bend 2: el lenguaje que compila a CPU y GPU y le exige pruebas formales a la IA"
author: "Nauta Lab"
pubDatetime: 2026-12-27T13:00:00Z
slug: bend-2-lenguaje-ia-pruebas-formales
featured: false
draft: false
tags:
  - IA
  - Arquitectura
  - Open Source
description: "Victor Taelin presentó Bend 2, un lenguaje tipo Python con paralelismo automático que compila directo a CPU y GPU y obliga a los agentes de IA a demostrar invariantes con pruebas formales."
---

![Lenguaje Bend 2 con paralelismo automático y verificación formal para código generado por agentes de IA](../../assets/images/2026-12-27-bend-2-lenguaje-ia-pruebas-formales.jpg)

Victor Taelin, investigador de programación funcional, presentó **Bend 2** en el SF Lean Meetup. La promesa es ambiciosa: un lenguaje con sintaxis tipo Python, paralelismo automático y verificación formal pensada para la era de los agentes de IA.

## Un solo código, CPU y GPU

Bend 2 compila directo a código máquina nativo o a kernels de GPU (CUDA/Metal) sin que tengas que lidiar con threads, locks, mutexes ni abstracciones de hardware. El runtime BendRT se encarga de la concurrencia y el resultado corre a velocidad de C, sin pausas de garbage collector.

En el benchmark de 16 programas que mostró Taelin, Bend promedió 3,62 segundos, cerca de C (2,78 s) y muy por delante de Lean (6,54 s) y TypeScript (7,33 s). El mismo código del Juego de la Vida pasó de 7,80 s en un núcleo a 0,65 s en 16 núcleos en un M4 Max, y a 0,063 s en GPU. También mostró un ray tracer y un render 3D a 120 FPS escritos íntegramente en Bend, sin motor de juego ni shaders.

El paralelismo no pide nada raro: solo una marca de sintaxis ligera que declara dos llamadas como seguras para ejecutarse en concurrente.

## Pruebas formales para código escrito por IA

El segundo gran argumento de Bend 2 apunta directo a los agentes de código. En lugar de tests unitarios, defines **leyes** (invariantes) en un archivo `LAWS.bend`, y un agente (o un humano) escribe las pruebas formales correspondientes en `PROOF.bend`.

Taelin lo resume así: una prueba formal es "un test que cubre una cantidad infinita de entradas". En su demo, un juego de tablero tenía una ley que prohibía llegar a una bandera; cuando un agente modificó el código para agregar movimiento con wrap-around, el compilador rechazó el cambio hasta que el código volvió a cumplir el invariante.

La gracia está en el flujo de trabajo: mantienes `LAWS.bend` de solo lectura para la IA y dejas que el agente escriba el código y las pruebas. Si el agente se salta una regla o toma un atajo, la compilación falla con un error de tipo o de igualdad.

## Las letras chicas

Bend casi no hace inferencia de tipos (pide más anotaciones), y su compilador y type-checker de uso diario están escritos en TypeScript por IA en un 99%, por lo que **no están verificados**. Solo el kernel de pruebas (BendTT) está implementado y verificado en Lean 4.

Taelin admite el trade-off: apuesta a que, si las pruebas las escribe una máquina, nadie va a leerlas — "una capa que nadie mira, como el ensamblador generado". El roadmap incluye que agentes porten el compilador a Bend y usen sus propias leyes para verificarlo.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/) · [Bend (HigherOrderCO)](https://github.com/HigherOrderCO/Bend)
