---
title: "Netflix: una sola infraestructura para todos sus modelos de ML"
author: "Nauta Lab"
pubDatetime: 2026-12-26T21:10:00Z
slug: netflix-una-infraestructura-cada-modelo-ml
featured: false
draft: false
tags:
  - Arquitectura
  - IA
  - Kubernetes
description: "Netflix consolida la inferencia de ML en una plataforma única: un millón de peticiones por segundo y 300+ modelos, con Kubernetes como backend multi-GPU."
---

![Plataforma unificada de inferencia ML sirviendo múltiples modelos desde un mismo clúster, con routing enrutado por Envoy](../../assets/images/2026-12-26-netflix-una-infraestructura-cada-modelo-ml.jpg)

En la QCon AI de Nueva York 2026, Rajat Shah y Fan Yang, staff engineers del equipo de AI Platform de Netflix, contaron cinco años de consolidación de la inferencia de ML en una sola plataforma. Hoy sirve cerca de un millón de peticiones por segundo a través de más de 300 modelos.

## "Consolida o sufre"

La primera lección de la charla fue literal: "consolidate or suffer". Netflix trata un modelo como un **workflow**, no como un set de pesos: busca hechos, computa features, corre inferencia y post-procesa el resultado, con código de usuario incluido. Esa definición permite que casos tan distintos como el ranking del homepage y la detección de fraude compartan la misma plataforma, con latencias p95 desde ~10 ms hasta 1.5 segundos.

El diseño anterior era un desastre de piezas: servicios Java llamaban a un clúster de serving JVM por gRPC, un Model Scoring Service aparte manejaba GPU con Triton y vLLM, y un servicio de routing llamado Switchboard daba el punto de entrada único. En un ejemplo de las slides, una espera de cinco segundos en un nodo de serving agotaba los threads del executor gRPC de Switchboard, y los llamadores veían `UNAVAILABLE`, `DEADLINE_EXCEEDED` y `CANCELLED`.

Lo reemplazaron con **Lightbulb**, que entrega metadata de routing fuera del camino de la petición, mientras un proxy Envoy en cada servicio de dominio enruta directo a los clústers de serving. La lección: "mantén el camino caliente delgado".

## De días a autoservicio

El segundo problema era operacional. Cada caso de uso exigía código e infraestructura manuales del equipo de plataforma, y un cambio de modelo podía tomar hasta tres días. Un mal modelo en un clúster CPU compartido podía tumbar a todo el dominio. Hoy un control plane autoservicio deja que los practitioners configuren contenedores, modelos, experimentos y nivel de aislamiento, mientras la plataforma corre clústers, alertas, autoscaling y rollback.

Un benchmark de un workload de recomendación en CPU (16 MB y 55.000 candidatos por petición) mostró por qué sacar la inferencia del proceso importaba: a 120 req/s ofrecidas, la inferencia JNI in-process sostenía 89 req/s con un p99 de 7.850 ms y 1,7% de errores; un contenedor co-locado manejaba 119 req/s con p99 de 1.130 ms y cero errores. El salto de red en la configuración remota sumaba solo ~2 ms a una mediana de 681 ms.

## Kubernetes como backend multi-GPU

El gap que queda son los modelos grandes. El self-hosting se detiene en un nodo de ocho GPUs (unos 300B de parámetros), así que los modelos de billones van a hosts de terceros. Los stacks open source de serving están pensados para Kubernetes y es difícil meterlos en la plataforma in-house de Netflix; además, cada optimización de LLM (prefill/decode desagregado, routing KV-cache-aware) ha significado código custom.

Netflix está agregando un backend Kubernetes self-hosted para serving multi-GPU y multi-nodo con motores y operadores open source: vLLM, NVIDIA Dynamo, llm-d y SGLang, con esas optimizaciones activadas por configuración. La idea es construir solo la capa de customización, y que motores propios (como el beam search de Semantic ID para recomendación generativa) corran como cualquier modelo vLLM.

Una capa de routing manda cada modelo al backend Triton/vLLM existente, al backend Kubernetes o a una API hosteada externa, y los llamadores mantienen la misma API y routing. La cuarta lección: "agrega backends, no plataformas".

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/netflix-ml-inference-platform/) · [QCon AI New York 2026](https://newyork.qcon.ai/presentation/newyork2026/one-infrastructure-every-model-how-netflix-scales-ml-genai)
