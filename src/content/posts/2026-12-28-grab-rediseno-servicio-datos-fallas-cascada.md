---
title: "Grab rediseña su servicio de datos de comercios para frenar fallas en cascada"
author: "Nauta Lab"
pubDatetime: 2026-12-28T21:00:00Z
slug: grab-rediseno-servicio-datos-fallas-cascada
featured: false
draft: false
tags:
  - Arquitectura
  - DevOps
  - Resiliencia
description: "Grab rediseñó su Merchant Data Service con control de admisión, circuit breakers y bulkheads para evitar que una falla de caché tumbe la base de datos y a las apps dependientes."
---

![Ilustración editorial de un servicio compartido con arquitectura bulkhead que contiene fallas en cascada](../../assets/images/2026-12-28-grab-rediseno-servicio-datos-fallas-cascada.jpg)

En un monorepo gigante como el de Grab, los servicios compartidos son un arma de doble filo: concentran lógica útil, pero cuando se caen, se llevan puestos a todos los que dependen de ellos. Eso fue exactamente lo que le pasó a su **Merchant Data Service (MDS)**, el servicio que entrega la información de los comercios (estado de operación, configuración de aceptar pedidos, etc.) a un montón de aplicaciones. Grab lo rediseñó de punta a punta y la lección que dejó es simple y brutal: *un fallback no es una red de seguridad si su trabajo no está acotado*.

## El problema: cuando el fallback amplifica la falla

MDS usa una arquitectura cache-aside clásica: la base de datos es la fuente de verdad y **Redis** responde la mayoría de las lecturas. El drama empezó cuando Redis se puso inestable: las lecturas de caché empezaron a dar timeout y a caerse al fallback de la base de datos. Ese tráfico extra aumentó la presión de conexiones y los errores, mientras los reintentos sumaban todavía más carga sobre un sistema ya degradado.

Ese loop —timeout de caché → fallback a BD → más presión → más errores → más reintentos— es el clásico **fallo en cascada**. Grab identificó tres debilidades de raíz:

- Los errores de caché seguían el mismo camino que los cache misses, sin distinción.
- El tráfico de fallback a la base de datos no tenía límites de admisión.
- Las cargas de trabajo competían por recursos compartidos sin importar su prioridad.

## La solución: aislamiento por impacto, no por topología

El rediseño de Grab parte de una idea central que sus ingenieros (Kang Huang y Zhuochun Wang) resumen en una frase: **"el aislamiento debe seguir al impacto, no a la topología"**. En concreto:

- **Tres clases de request**: P0 para lecturas interactivas, P1 para lecturas de producción de rutina y P2 para trabajos en segundo plano aplazables. Los clientes sin clasificar caen por defecto a P2.
- **Control de admisión con presupuesto de tokens compartido** que regula las peticiones de fallback a la BD, asignando un costo según tipo de consulta y prioridad. Durante una falla de la caché, las P2 se rechazan directamente.
- **Pools de conexión de Redis y circuit breakers aislados por clase**: así los trabajos lentos de fondo no agotan las conexiones ni contagian sus fallas al tráfico interactivo.
- **Controles de tráfico en runtime** gestionados de forma central: permiten throttlear clientes, endpoints o clases enteras sin desplegar código nuevo.
- **Caché opt-in en el SDK del cliente** para rutas de lectura aprobadas, que sirve valores ya vistos dentro de ventanas de frescura configuradas cuando el dato fresco no está disponible.

En pruebas de carga controladas, el control de admisión rechazó las peticiones de fallback excedentes antes de que llegaran a la base de datos, manteniendo el trabajo de la BD dentro de su presupuesto incluso cuando el tráfico ofrecido subía. Con el limiter activo, Grab reportó menor uso promedio de CPU de la base de datos bajo carga pesada.

## Qué nos deja

Detrás del tecnicismo hay una máxima de confiabilidad que aplica a cualquier arquitectura compartida: **un sistema resiliente controla cómo falla**, no si falla. El plan a futuro de Grab va en esa línea: coordinar las decisiones de admisión entre capas de servicio, introducir presupuestos de reintentos end-to-end y propagar las prioridades validadas en el servidor a las dependencias aguas abajo. Para equipos que corren servicios internos compartidos sobre una caché + base de datos, este post es lectura obligatoria antes del próximo incidente.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/) · [Grab Engineering Blog](https://engineering.grab.com/shared-merchant-data-service)
