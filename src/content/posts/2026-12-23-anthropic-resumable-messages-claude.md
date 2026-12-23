---
title: "Claude ya retoma respuestas largas: Anthropic lanza Resumable Messages en beta"
author: "Nauta Lab"
pubDatetime: 2026-12-23T13:00:00Z
slug: anthropic-resumable-messages-claude
featured: false
draft: false
tags:
  - IA
  - DevOps
  - Anthropic
description: "Claude suma Resumable Messages en beta: una respuesta larga cortada por límite de tokens o timeout se retoma sin empezar el turno de nuevo."
---

![Un hilo de texto interrumpido que se reconecta y continúa, simbolizando una respuesta de IA que se reanuda](../../assets/images/2026-12-23-anthropic-resumable-messages-claude.jpg)

## Retomar en vez de repetir

Anthropic lanzó el 22 de diciembre **Resumable Messages** en beta para la **Messages API**. La idea es simple y era un dolor conocido: cuando una respuesta de Claude se corta por el **límite de `max_tokens`**, por un **timeout del servidor** o por una **pausa durante una tool call**, hoy toca volver a arrancar el turno del asistente desde cero. Con esta función, la app guarda un **token de reanudación** y, en la siguiente request, Claude **continúa el mismo turno** en lugar de generar un reemplazo.

Las interrupciones que generan token son tres: el tope de `max_tokens`, el `server_timeout` y `pause_turn` durante la ejecución de herramientas del lado del servidor. Si la respuesta es corta, probablemente no recibas token: está pensada para salidas largas y cortes dentro de texto o de una tool call.

## Cómo funciona y cuánto cuesta

El flujo separa el contenido **terminado** del **incompleto** (el bloque que quedó a medias). Los bloques listos van a un mensaje de asistente, y el material pendiente se reenvía en la reanudación. Cuando el bloque por fin termina, llega **completo**, así que la app no tiene que pegar fragmentos a mano. Un turno puede pausarse varias veces.

Puntos operativos que hay que tener claros:

- El token estándar **expira a las 24 horas**.
- El timeout por defecto es **60 minutos**, ajustable entre 15 y 60 con `server_timeout_minutes`.
- **Cada request de un turno reanudado se factura.** El output previo que el modelo vuelve a ver se cobra como **input**, incluido el bloque incompleto reenviado.
- `max_tokens`, el timeout y el `max_uses` de una herramienta limitan **solo una request**, no el turno completo. Toca acumular uso por tu cuenta y poner tu propio límite a nivel de turno.

## Disponibilidad y letra chica

Resumable Messages funciona con **Claude Opus 4.8 y los modelos Claude 5 en adelante**; los modelos anteriores aceptan la request pero solo pueden pausar justo después de una tool call. Está disponible también vía **AWS, Google Cloud y Microsoft Foundry**, con modelos y reglas distintas según plataforma.

La letra chica para desarrolladores: los **SDK oficiales todavía no exponen** la reanudación ni `server_timeout_minutes` como campos tipados. Hay que pasar parámetros sin documentar, leer tokens y bloques desde el JSON crudo y armar la respuesta de streaming a mano. Es beta, y se nota.

**Fuentes:** [Unite.AI](https://www.unite.ai/anthropic-launches-resumable-messages-beta-for-long-api-responses/) · [The Next Web](https://thenextweb.com/news/anthropic-resumable-messages-beta-claude-api-long-responses) · [Anthropic release notes](https://platform.claude.com/docs/en/release-notes/overview#december-22-2026)
