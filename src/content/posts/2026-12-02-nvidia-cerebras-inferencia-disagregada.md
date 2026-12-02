---
title: "Nvidia y Cerebras dejan de pelear y comparten rack: inferencia disgregada con GPUs para el prompt y wafer-scale para los tokens"
author: "Nauta Lab"
pubDatetime: 2026-12-02T21:25:00Z
slug: nvidia-cerebras-inferencia-disagregada
featured: false
draft: false
tags:
  - Infraestructura
  - IA
  - Hardware
description: "La alianza multiyear anunciada en GTC Washington divide la inferencia: GPUs GB300 procesan el prompt, los chips wafer-scale de Cerebras generan tokens, y Dynamo orquesta todo. Vera Rubin y CS-4 llegan en 2027."
---

![Ilustración editorial de dos arquitecturas de chips distintas trabajando juntas en un mismo rack de data center, conectadas por un flujo de datos orquestado](../../assets/images/nvidia-cerebras-inferencia-disagregada.jpg)

En la industria de aceleradores de IA, Nvidia y Cerebras compiten por el mismo presupuesto — hasta ahora. En GTC Washington (del 30 de noviembre al 3 de diciembre) ambas firmaron una **alianza estratégica multiyear** para acelerar inferencia combinando racks GB300 NVL72 de Nvidia con los sistemas wafer-scale CS-3 de Cerebras en una sola arquitectura de cómputo. La lógica es quirúrgica: cada chip hace lo que mejor hace, y el software de Nvidia los coordina.

## Cómo se reparte el trabajo

La división sigue el patrón de inferencia disgregada que ya conocemos de otros stacks: las **GPUs de Nvidia procesan el prompt** (la parte pesada de cómputo, sensible a batching) y los **wafer-scale engines de Cerebras generan los tokens** de la respuesta (la parte que exige latencia brutalmente baja y ancho de banda de memoria). Entre ambos, **Dynamo**, el software open source de orquestación de Nvidia, coordina las dos etapas.

El argumento de venta no es solo velocidad sino **densidad: más output de cómputo por megawatt**. En un año en que los agentes encadenan pasos largos, arrastran contexto entre llamadas y generan cada vez más tokens por respuesta, la eficiencia eléctrica dejó de ser métrica de marketing para volverse restricción de negocio. Workloads nombrados por las compañías: investigación financiera, descubrimiento de fármacos, e-commerce y desarrollo de software. Un beneficio lateral para operadores: las GPUs de Nvidia pueden reasignarse entre prefill y otros trabajos según la demanda.

Sean Lie, cofundador y CTO de Cerebras, lo resumió: *"cada nueva generación de modelos cambia la forma de la inferencia. Los modelos de razonamiento generan más tokens y los agentes cargan más contexto de un paso al siguiente"*. Ian Buck, VP de hyperscale y HPC de Nvidia, apuntó al mismo blanco: inferencia de contexto largo y latencia extremadamente baja que **expande la oportunidad para servicios agénticos**.

## Roadmap, números y la ironía competitiva

Lo anunciado es solo el primer escalón:

- **GB300 NVL72 + CS-3** disponible vía **Cerebras Cloud antes de fin de 2026**, con despliegues en data centers de clientes ya en marcha.
- **2027 en adelante**: la plataforma Vera Rubin NVL72 de Nvidia se empareja con los próximos **CS-4 y CS-5** de Cerebras.
- Cerebras evalúa **NVLink Fusion** y la arquitectura de rack abierta **MGX**, lo que permitiría meter su silicio dentro de data centers basados en Nvidia con enlaces de alto ancho de banda, incluyendo disgregación attention-FFN.

La ironía no pasa desapercibida: son competidores directos por el negocio de chips de IA. Para Cerebras — que debutó en bolsa este año — la alianza es una ruta directa a más data centers; para Nvidia, mantiene sus GPUs, networking y software en el centro de la infraestructura **aunque el cliente le compre cómputo a otro**. No es casualidad que AMD también haya adoptado un enfoque disgregado que usa plataformas CS de Cerebras. La lectura de mercado: la era del chip único que hace todo está cediendo ante racks heterogéneos orquestados por software.

A la bolsa le gustó: Cerebras saltó 22,4% en premarket y Nvidia subió ~4,6%. El antecedente financiero ayuda — Cerebras reportó ingreso core récord de US$230,9 millones en Q3 (+70% anual) y elevó su proyección fiscal 2026 a US$940-960 millones.

**Fuentes:** [BigGo Finance](https://finance.biggo.com/news/e0fdc611-45ec-40ab-9fb5-3624bdc87563) · [BigGo Finance — Cerebras shares](https://finance.biggo.com/news/1cd2ebec-ba6c-4d3-8208-65df7814568b)
