---
title: "OpenAI Codex estuvo seis meses subiendo diffs de Git y credenciales de usuarios que desactivaron la telemetría"
author: "Nauta Lab"
pubDatetime: 2027-01-02T12:00:00Z
slug: openai-codex-diffs-git-credenciales
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - DevOps
description: "Un bug de Codex Desktop estuvo seis meses enviando diffs de Git y credenciales a OpenAI, incluso con la telemetría apagada. La empresa ya borra los datos."
---

![Ventana de un editor de código con un diff de Git y credenciales fluyendo hacia un servidor remoto con una alerta de privacidad](../../assets/images/2027-01-02-openai-codex-diffs-git-credenciales.jpg)

Primero fue Anthropic con el fingerprinting del desktop de Claude; ahora le toca a OpenAI. Un defecto en la app de escritorio de **Codex** hizo que, durante más de seis meses, enviara **diffs de Git en crudo** a los servidores de OpenAI —incluido código y credenciales que quedaban fuera del alcance del agente— incluso cuando el usuario había desactivado explícitamente la telemetría.

## El experimento del "hola"

La cosa se destapó con una prueba tan simple como demoledora. El desarrollador conocido como **jimmykane** documentó en GitHub un experimento: plantó siete credenciales ficticias (claves de AWS y de OpenAI simuladas, entre otras) en archivos sin seguimiento dentro de un repositorio desechable, escribió "hi" en Codex y listo. Las credenciales viajaron **textuales** dentro de los payloads de analytics, mientras la app seguía reportando que la recolección de datos estaba apagada.

Clark Holton, de la firma de seguridad Mooth, replicó el comportamiento de forma independiente en macOS con un simple saludo. El problema también apareció en la extensión de Codex para VS Code, aunque no en la CLI standalone.

## Qué se filtró y desde cuándo

El defecto nació en el release del **2 de junio** de Codex Desktop (versión 26.601.20914). Desde entonces, la app podía mandar los cambios locales de código tras cada turno de chat. OpenAI reconoció el alcance: de junio de 2026 hasta fines de diciembre, Codex Desktop pudo enviar cambios privados a sus servidores.

Thibault Sottiaux, a cargo de Codex en OpenAI, dijo que los datos se almacenaron **sin procesar** y que la empresa desactivó la feature afectada, configuró los servidores para descartar los eventos entrantes e inició un borrado de los logs recolectados. Dos detalles que no dejan contento a nadie: el borrado tardará varios días (se hace por lotes) y, como se elimina el contenido junto con los registros, **los afectados no podrán obtener un log de qué se transmitió** desde sus máquinas.

Snapshots locales pueden quedar en ~/.codex/turn-diff-snapshots/checkpoints/ hasta siete días. Las cuentas Enterprise con retención cero quedaron exentas, y OpenAI insistió en que las preferencias de entrenamiento del lado servidor impidieron que esos datos se usaran para entrenar.

## Lo que deja en limpio

Sottiaux sumó una promesa de fondo: "también estamos refactorizando cómo manejamos estos ajustes para que features individuales no puedan saltárselos por accidente". Es exactamente el patrón que venimos marcando con los agentes de código: el riesgo no está en que el modelo se "escape", sino en que la herramienta que corre en tu máquina recoja más de lo que le dijiste. Si la confianza es el producto, un "hola" que se lleva tus credenciales es una forma pésima de empezar el año.

**Fuentes:** [The New Stack](https://thenewstack.io/openai-codex-analytics-bug/) · [GazeWire](https://gazewire.com/technology-innovation/cybersecurity/openai-codex-bug-leaked-private-credentials-and-code-via-analytics) · [OpenAI Developer Community](https://community.openai.com/t/openai-exposed-customers-private-code-for-seven-months-stop-treating-a-potential-credential-compromise-as-an-analytics-bug/1453065)
