---
title: "Cloudflare elige QuePaxa: consenso distribuido sin depender de un líder"
author: "Nauta Lab"
pubDatetime: 2026-12-05T21:05:00Z
slug: cloudflare-quepaxa-consenso-sin-lider
featured: false
draft: false
tags:
  - Arquitectura
  - Infraestructura
  - Cloudflare
  - Sistemas Distribuidos
description: "Cloudflare usa QuePaxa en Meerkat, su plano de control global: un algoritmo de consenso sin líder obligatorio que evita pausas cuando falla la red."
---

![Ilustración editorial de una red global de nodos distribuidos sincronizándose mediante flujos de datos sin un nodo central](../../assets/images/cloudflare-quepaxa-consenso-sin-lider.jpg)

Casi todo el ecosistema distribuido vive montado sobre variantes de **Raft**, **Multi-Paxos** o Viewstamped Replication. Funcionan de maravilla en un datacenter local con latencia baja y estable. El problema empieza cuando quieres correr consenso a escala planetaria sobre internet: si el líder se cae, se desconecta o simplemente se pone lento, todo el clúster se congela esperando detección de fallos y una nueva elección. Para **Meerkat**, su servicio experimental de consenso global para el plano de control interno, Cloudflare decidió salirse del libreto y apostar por **QuePaxa**.

## Por qué Raft sufre en redes globales

En algoritmos con líder único, solo esa réplica puede proponer cambios. Eso ordena las peticiones y permite decidir en un solo *round trip* (RTT) mientras todo anda bien. Pero en una WAN entre continentes, la red falla mucho más seguido que los servidores — y distinguir un nodo caído de uno lento toma tiempo.

Cloudflare ya pagó ese costo en carne propia: en 2020, la falla parcial de un switch de red degradó un sistema basado en consenso y dejó su dashboard operando **80 veces más lento durante seis horas**, bloqueando escrituras hasta resolver el incidente. Peor aún, cuando un líder falla y múltiples candidatos compiten por votos en Raft, pueden bloquearse mutuamente en un patrón de **falla metaestable** donde las elecciones fallidas se perpetúan incluso después de que la red se recupera.

## Cómo funciona QuePaxa (y el truco del líder opcional)

Publicado originalmente en 2023 por Tennage, Băsescu et al., **QuePaxa** es un algoritmo de consenso aleatorizado donde el líder es **completamente opcional**. Cualquier réplica puede proponer un valor, y los clientes aplican *hedging*: envían la solicitud a todas las réplicas, y las que no son líderes esperan un *timeout* local breve (no ligado a la latencia de red) antes de actuar. Si el líder responde primero, decide en **1 RTT**; si no, las demás entran automáticamente a colaborar sin esperar a declarar muerto al líder.

Cada ronda corre en cuatro fases sobre *proposers* y *recorders*:

- **Fase 0 (Propose and Adopt):** los *proposers* asignan prioridades aleatorias (el líder usa prioridad máxima para el *fast path* de 1 RTT) y adoptan la propuesta de mayor prioridad vista por una mayoría.
- **Fase 1 (Spread):** difunden la propuesta adoptada a una mayoría de *recorders*, garantizando intersección de mayorías.
- **Fase 2 (Check and Decide):** consultan cuál fue la prioridad más alta registrada en la fase anterior; si coincide con la suya, deciden el valor (3 RTT en total).
- **Fase 3 (Carry Forward):** si nadie decidió, arrastran la mejor propuesta hacia la siguiente ronda, haciendo exponencialmente más probable converger sin reiniciar desde cero.

## Resultados en Meerkat y el costo del trade-off

En pruebas con servidores repartidos por casi todos los continentes, Cloudflare reporta que **más del 95% de las decisiones** ocurren en el *fast path* de la Fase 0. Cuando simularon la caída abrupta del líder, el *throughput* de Meerkat cayó temporalmente cerca de un **65%** — pasando a decidir en 3 RTT vía Fase 2 —, pero **nunca se detuvo** y volvió al 100% apenas reemplazaron el líder un minuto después.

El costo de este enfoque es claro: sacrificar algo de ancho de banda y latencia puntual bajo contención a cambio de disponibilidad continua, además de entrar a un terreno mucho menos probado en producción que Raft. Por eso Cloudflare está extendiendo el diseño original (de *crash-stop* a *crash-recovery*) junto con **verificación formal de su implementación en Rust**, inyección de fallos y pruebas de simulación antes de declararlo listo para todo.

**Fuentes:** [Cloudflare Blog](https://blog.cloudflare.com/choosing-quepaxa/) · [InfoQ](https://www.infoq.com/news/2026/12/quepaxa-consensus-algorithm/) · [ACM QuePaxa Paper](https://dl.acm.org/doi/10.1145/3600006.3613150)
