---
title: "El bug de Google Antigravity que se estaba comiendo la vida útil de tu SSD"
author: "Nauta Lab"
pubDatetime: 2026-12-16T13:00:00Z
slug: google-antigravity-bug-ssd-desgaste
featured: false
draft: false
tags:
  - IA
  - DevOps
  - Google
  - Almacenamiento
description: "El agente de código de Google reescribía logs enteros en vez de agregar líneas, generando cientos de GB de escritura y hasta 20% de desgaste del SSD en pocos días. Ya está parcheado."
---

![Un disco SSD con indicador de desgaste acelerado por un agente de IA](../../assets/images/google-antigravity-bug-ssd-desgaste.jpg)

A los agentes de código ya les pedimos que programen, que revisen PRs y que refactoricen. Lo que no esperábamos es que **se comieran el SSD**. Eso es exactamente lo que reportaron varios desarrolladores con **Antigravity**, el agente de coding de Google: la herramienta estaba generando una cantidad absurda de escrituras al disco, al punto de **quemar un quinto de la vida útil de un SSD nuevo en cuestión de días**.

## El bug: reescribir en vez de agregar

El diagnóstico apunta a un error de *logging*. Según los reportes que recopiló Tom's Hardware, un usuario registró **287 GB de escritura en apenas 3,5 horas**; otro habló de **210 TB de escrituras** acumuladas y un **20% de la endurance** del disco consumida. La causa raíz, según TechPowerUp: cada vez que un comando en segundo plano imprimía una línea nueva, Antigravity **reescribía el archivo de log completo en vez de solo agregar la línea**, multiplicando las escrituras de forma brutal.

DevOps.com lo sitúa en torno a **30 GB diarios** de peticiones de escritura dirigidas a las bases de datos de conversación que Antigravity mantiene en disco mientras corre en segundo plano.

## El contexto: Antigravity no para de crecer

Antigravity es la apuesta de Google por un agente de desarrollo que vive en tu IDE y gestiona tareas en segundo plano. Justo el mes pasado Google le sumó **Antigravity ACP**, su protocolo para conectar agentes personalizados, y hoy la herramienta corre tareas largas de forma autónoma. Ese modo "siempre encendido" es justamente el que expone el bug: mientras más tiempo dejas al agente trabajando solo, más escrituras acumula en disco.

## Qué hacer

Google ya **parcheó el bug** en una actualización reciente, así que lo primero es actualizar Antigravity a la última versión. Si lo usaste intensamente estos días, vale la pena revisar el estado de tu SSD con una herramienta como smartctl o el monitor de tu sistema: en Mac, la app "Información del sistema" muestra el estado SMART y las escrituras acumuladas.

Es un recordatorio incómodo pero útil: en la era de los agentes autónomos, **el desgaste de hardware vuelve a ser una variable de costo real**. Un agente que corre 24/7 ya no solo gasta tokens; también gasta ciclos de escritura.

**Fuentes:** [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-antigravity-ai-tool-patched-after-it-was-caught-writing-287gb-to-an-ssd-in-3-5-hours-ate-20-percent-of-a-drives-lifespan-excessive-writes-and-rewrites-attributed-to-background-task-tracking) · [TechPowerUp](https://www.techpowerup.com/355859/google-fixes-antigravity-bug-that-hammered-ssds-with-unnecessary-writes) · [DevOps.com](https://devops.com/google-antigravity-bug-reportedly-burns-through-ssd-endurance)
