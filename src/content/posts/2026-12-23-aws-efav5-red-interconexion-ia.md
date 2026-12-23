---
title: "AWS estrena EFAv5: su red de interconexión para clústers de IA da un salto"
author: "Nauta Lab"
pubDatetime: 2026-12-23T13:00:00Z
slug: aws-efav5-red-interconexion-ia
featured: false
draft: false
tags:
  - Infraestructura
  - AWS
  - Cloud
  - IA
description: "AWS presentó EFAv5, la quinta generación de su Elastic Fabric Adapter: 10x más mensajes, 4x más throughput y hasta 115,2 Tbps por UltraServer para clústers de IA."
---

![Enlaces de red de alta velocidad interconectando nodos de un clúster de IA en la nube](../../assets/images/2026-12-23-aws-efav5-red-interconexion-ia.jpg)

## Casi una década de Nitro, ahora en quinta generación

AWS presentó **EFAv5**, la quinta generación de su **Elastic Fabric Adapter** (EFA), la red de baja latencia que conecta los nodos de los clústers de entrenamiento e inferencia de IA. Según AWS, concentra casi una década de ingeniería sobre el sistema **Nitro**.

Los números frente a EFAv4:

- **10x más tasa de mensajes** por segundo.
- **4x más throughput**.
- Un salto notable en **latencia**.

La nueva generación corre sobre **NitroV7** y entrega hasta **115,2 Tbps por UltraServer**, pensada para el volumen de tráfico que exigen los modelos grandes.

## Dónde está disponible

EFAv5 debutó el 21 de diciembre y llega en las instancias **Amazon EC2 P7n UltraServers**, junto con las familias **Trn3SR, Trn4 y C9gn**. Apunta directo a las plataformas de modelos a gran escala: los UltraServers basados en NVIDIA Vera Rubin y las instancias con chips propios de AWS (Trainium/Inferentia).

La lógica es clara: mientras más grande es el clúster, más importa la red. Si el ancho de banda entre nodos se vuelve cuello de botella, da lo mismo cuántas GPUs sumes. EFAv5 busca que la interconexión deje de ser el límite.

## Por qué importa para equipos de infra

Para quien opera entrenamiento distribuido, la red de interconexión es el presupuesto que nadie ve hasta que estrangula el job. Un salto de 10x en mensajes y 4x en throughput significa escalar el training a más nodos sin que la sincronización (all-reduce y compañía) se coma la ganancia.

Eso sí, como todo lanzamiento de hardware de red: la mejora solo aplica si tus instancias y tu stack soportan la nueva generación. Vale la pena revisar si tus workloads justifican migrar a las familias compatibles antes de asumir que "se arregla solo".

**Fuentes:** [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/introducing-efav5-nearly-a-decade-of-engineering-in-the-making/) · [MLQ.ai](https://mlq.ai/news/aws-introduces-efav5-on-nitrov7-delivering-1152-tbps-per-vera-rubin-ultraserver/)
