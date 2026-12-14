---
title: "Kinference: Buoyant saca un plano de control para servir LLMs en Kubernetes"
author: "Nauta Lab"
pubDatetime: 2026-12-14T13:00:00Z
slug: buoyant-kinference-inferencia-kubernetes
featured: false
draft: false
tags:
  - Kubernetes
  - IA
  - Open Source
  - Inferencia
description: "Buoyant, la empresa detrás de Linkerd, lanzó Kinference: un plano de control open source sobre vLLM que enruta según el KV-cache y promete bajar 95% el tiempo al primer token."
---

![Plano de control enrutando peticiones de inferencia hacia réplicas con caché compartido de prefijos](../../assets/images/2026-12-14-buoyant-kinference-inferencia-kubernetes.jpg)

## Qué es Kinference

**Buoyant**, la empresa detrás del service mesh **Linkerd**, anunció la disponibilidad general de **Kinference** (se pronuncia "kay-inference"): un **plano de control de inferencia open source** para Kubernetes. Se monta sobre **vLLM** — que queda como data plane — y le agrega enrutamiento, balanceo de carga y control por políticas a la inferencia self-hosted.

El argumento es directo: cada vez más empresas están corriendo **modelos open weight** en sus propias GPUs para cortar gasto de tokens y lidiar con temas de soberanía y regulación. Buoyant cita una encuesta CNCF 2026 donde **66% de las organizaciones** que hostean modelos generativos usan Kubernetes para toda o parte de su inferencia. El problema, dice William Morgan (CEO de Buoyant), es que había herramientas para servir un modelo o exprimir un pool de GPUs, pero "nada enfocado en construir una **plataforma de inferencia**".

Los clientes apuntan a un único endpoint **compatible con OpenAI y Anthropic**, y Kinference mapea el tráfico a una flota de instancias vLLM, locales o en proveedores externos. Cuatro capacidades destacan: balanceo **consciente del KV-cache** de cada worker, un lenguaje declarativo de políticas (recursos **InferencePolicy** en YAML), clasificación semántica de prompts, y **burst a la nube** cuando el pool local se satura.

## Por qué importa el KV-cache

El balanceo de Kubernetes trata las réplicas de inferencia como intercambiables. No lo son: cada worker de vLLM guarda un **prefix cache distinto**, así que un request con un prefijo compartido largo es barato en la réplica que ya lo tiene y caro en las demás. El round-robin de kube-proxy bota esa ventaja. Kinference puntúa a cada worker por **profundidad de cola de GPU, rendimiento histórico y un modelo de lo que hay en su KV-cache**, y manda el request al que predice que hará menos trabajo.

Los benchmarks de Buoyant comparan contra el balanceo estándar de Kubernetes con el modelo **Qwen-3.8-27B-FP8 en GPUs L40S**: el **tiempo mediano al primer token cayó 95%** y la latencia end-to-end mediana 45% en cargas con prefijo compartido; en multiturno, 65% y 32%. Eso sí, son números auto-reportados sobre un setup elegido por el vendor, y el baseline es enrutamiento aleatorio (no otro router cache-aware como llm-d o NVIDIA Dynamo). La lectura justa: son **direccionales**, no una promesa para tu clúster.

**Fuentes:** [InfoQ — Kinference Adds Policy-Driven Inference Control](https://www.infoq.com/news/2026/12/kinference-kubernetes/) · [Buoyant — Introducing Kinference](https://buoyant.io/blog/introducing-kinference) · [Buoyant — Announcement](https://buoyant.io/newsroom/buoyant-announces-kinference-an-open-source-inference-serving-platform-for-kubernetes/)
