---
title: "Cloudflare abre Infire, su motor de inferencia en Rust"
author: "Nauta Lab"
pubDatetime: 2026-12-26T12:40:00Z
slug: cloudflare-infire-rust-inferencia-open-source
featured: false
draft: false
tags:
  - IA
  - Open Source
  - Cloudflare
  - Rust
description: "Cloudflare libera Infire, motor de inferencia LLM escrito en Rust para Workers AI: hasta 44% más rápido en prefill que SGLang. Lo publica como referencia open source."
---

![Motor de inferencia en Rust procesando tokens sobre GPUs dentro de un data center](../../assets/images/2026-12-26-cloudflare-infire-rust-inferencia-open-source.jpg)

## Rust, GPUs y una lección de ingeniería honesta

Cloudflare publicó **Infire**, su motor de inferencia de LLMs escrito en **Rust**, pensado originalmente para **Workers AI** con un objetivo claro: aprovechar mejor las GPUs, bajar el costo de inferencia y subir el throughput sin sacrificar latencia.

El proyecto nació con soporte para Llama 3.1-8B y fue sumando Llama 4, Kimi K2.5 y Kimi K2.7 Code. En sus benchmarks internos, corriendo Kimi K2.7 Code sobre máquinas con **ocho NVIDIA H200**, Infire logró **hasta ~44% más rápido en prefill y ~14% más rápido en decode** frente a SGLang 0.5.18, además de reducir el tiempo hasta el primer token.

## Separar prefill y decode, la decisión que marcó el diseño

La arquitectura es la parte más interesante. Cloudflare descubrió que correr prefill y decode en la misma GPU genera contención de recursos, así que los separó en tres piezas: un **router** que recibe las peticiones, un **servidor de prefill** que procesa el prompt y genera el KV cache, y un **servidor de decode** que toma ese cache y produce los tokens.

Prefill y decode corren en máquinas dedicadas con hardware distinto, y el KV cache se transfiere **directamente entre memorias de GPU vía RDMA** usando el Transfer Engine de Mooncake, evitando pasar por la CPU.

## Open source como referencia, no como producto

El final de la historia es tan valioso como el código: Cloudflare **no planea usar Infire para nuevos despliegues de modelos** y lo libera como **implementación de referencia** (github.com/cloudflareresearch/infire), para quienes busquen "inferencia type-safe, memory-safe y de alto rendimiento".

Y dejan una lección sobre los agentes de IA como mano de obra de ingeniería: que los agentes puedan portar Kimi K3.1 Pro a Infire "de rutina" no cambia el hecho de que **un humano igual tiene que hacer prompt, revisar, testear, desplegar y monitorear** esos cambios. Ese trabajo humano se acumula, y deja menos tiempo para las preguntas grandes.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/cloudflare-infire-rust-inference/) · [Cloudflare Blog](https://blog.cloudflare.com/open-sourcing-infire/) · [GitHub: infire](https://github.com/cloudflareresearch/infire)
