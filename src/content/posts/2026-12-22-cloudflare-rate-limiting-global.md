---
title: "Cloudflare lanza rate limiting global para sus más de 340 data centers"
author: "Nauta Lab"
pubDatetime: 2026-12-22T21:00:00Z
slug: cloudflare-rate-limiting-global
featured: false
draft: false
tags:
  - Seguridad
  - Cloud
  - Cloudflare
  - Edge
description: "Cloudflare presenta rate limiting global: los límites ya no se cuentan por data center, sino sobre el tráfico total de la red. Cómo sincroniza contadores sin sacrificar rendimiento."
---

![Red edge global con contadores de tráfico que se sincronizan entre cientos de nodos y un candado de protección sobre los orígenes](../../assets/images/2026-12-22-cloudflare-rate-limiting-global.jpg)

## El problema de siempre

El rate limiting es de esas piezas que parecen simples hasta que las miras a escala. Cloudflare lleva más de 16 años construyendo una de las redes anycast más grandes del mundo —más de 340 data centers y 500+ Tbps de capacidad— y hasta ahora sus reglas de rate limiting tenían una limitación incómoda: **se aplicaban por data center**.

Eso funciona bien cuando limitas por IP, porque una IP tiende a caer siempre en el mismo data center. Pero se rompe cuando limitas por otras características: una **API key** o un **session ID** se pueden usar desde cualquier parte del mundo, y el cliente quedaba adivinando qué tasa configurar en cada data center para proteger su origen. Ensayo y error, básicamente.

## Qué cambia con el rate limiting global

La novedad: el límite que configuras ahora se aplica sobre **el tráfico total de los más de 340 data centers**, no sobre cada uno por separado. Los contadores de cada ubicación se combinan en un conteo global único y cada data center lo hace cumplir.

Dos detalles técnicos que valen la pena:

- Se construye sobre la infraestructura y el algoritmo de **sliding window** del rate limiting existente, así que no parte de cero.
- Para sincronizar los contadores sin sacrificar rendimiento, Cloudflare armó un sistema de **replicación por capas basado en push** que propaga los conteos por toda la red edge.

El servicio está en **early access** dentro de Advanced Rate Limiting, la capa que permite limitar por atributos más allá de la IP. Las reglas basadas en IP, como suelen caer en el mismo data center, no usan contadores globales.

## Para qué te sirve

El caso de uso es directo: si expones una API y quieres proteger el origen contra abuso distribuido —un actor que reparte los requests entre varias ubicaciones para esquivar el límite local— el rate limiting global te da un número único y consistente. Menos adivinanza y límites más pegados a la capacidad real de tu backend.

Por ahora no está abierto para todos: para probarlo hay que hablar con el account team de Cloudflare.

**Fuentes:** [Cloudflare Blog](https://blog.cloudflare.com/global-rate-limiting/) · [Tech Bytes](https://techbytes.app/posts/introducing-global-rate-limiting/)
