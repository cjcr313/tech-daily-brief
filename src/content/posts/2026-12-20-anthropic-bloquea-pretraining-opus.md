---
title: "Anthropic bloqueará el preentrenamiento de LLMs en su próximo Opus"
author: "Nauta Lab"
pubDatetime: 2026-12-20T21:00:00Z
slug: anthropic-bloquea-pretraining-opus
featured: false
draft: false
tags:
  - IA
  - Anthropic
  - Seguridad
  - Modelos
description: "Anthropic anunció que su próximo Opus se negará a ayudar con investigación de preentrenamiento de LLMs —datos, arquitecturas, scaling— por defecto, para frenar la aceleración de la IA."
---

![Un candado sobre un modelo de lenguaje en construcción, con capas de red neuronal bloqueadas detrás de una barrera de seguridad](../../assets/images/anthropic-bloquea-pretraining-opus.jpg)

## La salvaguarda que divide aguas

Anthropic metió un cambio importante en su política de seguridad. Su Responsible Scaling Officer, **Sam McCandlish**, anunció que el **próximo modelo Opus se negará por defecto a ayudar con investigación de preentrenamiento de LLMs**: la primera etapa de construir un modelo de lenguaje grande, desde los datos y tokenizadores hasta arquitecturas, optimizadores y estrategias de scaling.

La lógica es directa: si tu modelo de frontera es lo suficientemente bueno para acelerar el desarrollo de *otros* modelos, lo estás convirtiendo en una herramienta de proliferación. Anthropic prefiere que ese conocimiento no salga por la puerta. Para quienes de verdad lo necesitan, habrá un **opt-in vía API para equipos de ML**, con un flujo de enrutamiento y una checklist de verificación.

## Qué se bloquea y qué no

El detalle fino importa. El bloqueo es **por defecto para todos los usuarios** y, cuando alguien pide ayuda con preentrenamiento, Claude **cae a un modelo anterior** en lugar de usar el nuevo. Según los reportes, Anthropic también **desaceleró las ganancias de I+D de IA en los modelos ya liberados** desde Fable 5.2.

Lo que **no** se bloquea es el uso interno: Anthropic sigue usando sus propios modelos para su investigación. Y es justo ese punto el que encendió la crítica.

## La crítica: ¿reglas para los de afuera?

La reacción no se hizo esperar. Varios observadores lo leen como un "haz lo que digo, no lo que hago": la empresa se reserva el derecho de usar la IA para avanzar en I+D de IA, pero le cierra la puerta al resto. Otros lo defienden como un paso lógico de seguridad: si crees que la aceleración incontrolada es el riesgo, empezar por tu propia frontera es coherente.

El punto de fondo es el mismo de toda esta semana: **cuánta autonomía y cuánta proliferación dejar correr**. Anthropic acaba de trazar una línea concreta y verificable. Veremos si el resto de los laboratorios la sigue o si queda como una excepción solitaria.

**Fuentes:** [Anthropic — Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) · [The Next Web](https://thenextweb.com/news/anthropic-claude-pretraining-research-block-next-opus)
