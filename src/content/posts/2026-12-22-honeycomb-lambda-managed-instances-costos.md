---
title: "Honeycomb deja las Lambda Functions y ahorra 56% moviéndose a Managed Instances"
author: "Nauta Lab"
pubDatetime: 2026-12-22T13:00:00Z
slug: honeycomb-lambda-managed-instances-costos
featured: false
draft: false
tags:
  - Observabilidad
  - AWS
  - Infraestructura
  - FinOps
  - Serverless
description: "Honeycomb migró el grueso de su cómputo de consultas de Lambda Functions a Lambda Managed Instances y recortó hasta 56% el costo por hora de datos consultados."
---

![Gráficos de observabilidad con contenedores serverless migrando desde funciones efímeras hacia instancias administradas más densas](../../assets/images/honeycomb-lambda-managed-instances-costos.jpg)

## El problema: serverless que se quedó chico

Honeycomb publicó un post firmado por **Liz Fong-Jones** (Technical Fellow) donde cuenta cómo movió el grueso de su cómputo de consultas de **AWS Lambda Functions a AWS Lambda Managed Instances** (LMI), recortando el costo **hasta 56%**.

El `retriever` de Honeycomb es un motor de almacenamiento columnar sobre NVMe con datos viejos en S3 desde 2017. En 2019 empezaron a usar Lambda Functions como workers "mapper" que leen datos comprimidos desde S3. El problema es que la escala los pasó por encima: el peak de ingesta llegó a **6,7 millones de eventos por segundo** (unas 15 veces el nivel de 2019) y las consultas semanales crecieron ~50 veces.

Ahí aparecieron los dolores: cada función suma ~1.000 ejecuciones concurrentes cada 10 segundos, así que una consulta que pide 10.000 invocaciones de golpe se topa con **HTTP 429**. La mezcla de CPU quedó en Graviton2/3/4 (mientras Graviton5 ya existía en EC2) y la penalización por core-milisegundo contra EC2 creció de 3-4x a **5-8x**.

## El nudo: pagar por esperar

El detalle fino que Fong-Jones subraya es de billing: Lambda Functions cobra por **GB-segundo**, que incluye el tiempo de espera leyendo de S3. En Europa la CPU solo estaba ~40% ocupada, así que "hacíamos nuestro trabajo de CPU dramáticamente más barato y la cuenta no se movía, porque no pagábamos por CPU: pagábamos por esperar".

La carga también cambió de forma: las llamadas a herramientas MCP pasaron de decenas de miles (febrero) a **más de un millón por semana** (octubre), la mayoría consultas de agentes investigando incidentes. Eso se volvió una línea base constante.

## La salida: Managed Instances y más densidad

LMI (lanzado en re:Invent 2025) deja correr Lambda en instancias EC2 elegidas por el cliente, con **Compute Savings Plans** y un fee de gestión de 15% sobre el precio on-demand. El cambio arquitectónico clave fue la **multi-concurrencia**: pasar de una consulta por proceso a **hasta 16 invocaciones simultáneas por entorno**, cada una con 4,9 vCPU. Ahí está la gracia: una invocación usa CPU mientras otra espera S3.

El número a retener es el **break-even de 7,5x**: por CPU-segundo, LMI en Graviton5 con Savings Plan es ~7,5 veces más barato que Lambda Functions, pero LMI factura toda la flota esté ocupada o no. Al principio andaban con 10-16% de utilización (ahorro casi nulo); recién al subir por sobre 20% de utilización el ahorro se hizo real. La lección para cualquier equipo: serverless no es gratis a escala, y cuando la carga se vuelve estable, empaquetar más trabajo por máquina suele ganar.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/honeycomb-lambda-functions/) · [Honeycomb](https://www.honeycomb.io/blog/outgrowing-lambda-functions-not-lambda)
