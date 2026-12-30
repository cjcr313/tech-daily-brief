---
title: "Uber movió su data lake de 750 PB a Google Cloud sin detener la producción"
author: "Nauta Lab"
pubDatetime: 2026-12-30T21:00:00Z
slug: uber-data-lake-750-pb-gcp-migracion
featured: false
draft: false
tags:
  - Cloud
  - DevOps
  - Datos
  - Google Cloud
description: "Uber terminó una migración de 3 años llevando 750 petabytes desde Hadoop on-prem a Google Cloud, con 1,5 millones de núcleos y el 99% de pipelines sin tocar."
---

![Ilustración editorial de una migración masiva de datos entre un data center on-premise y la nube, con tuberías de datos conectadas](../../assets/images/2026-12-30-uber-data-lake-750-pb-gcp-migracion.jpg)

Migrar un data lake es de las tareas más ingratas de la ingeniería de datos: años de supuestos, paths hardcodeados y pipelines que nadie recuerda quién creó. Uber acaba de contar cómo lo hizo, y la cifra asusta: **750 petabytes** de datos y **1,5 millones de núcleos de CPU** movidos a Google Cloud, en un proceso de tres años y sin detener la producción.

## Cloudlake: un solo lago lógico en dos mundos

La pieza clave fue **Cloudlake**, una arquitectura híbrida que hizo funcionar el data lake on-premises y el de la nube como **un solo lago lógico**. La gracia: los datasets en la nube no eran simples réplicas, sino destinos donde las cargas producían datos nuevos de forma nativa.

Cuatro pilares sostuvieron el diseño:

- **Namespace unificado**: las aplicaciones acceden a datasets sin saber dónde viven físicamente.
- **Metadatos federados**: dos Apache Hive Metastores coordinados entre ambos entornos.
- **Replicación selectiva**: según patrones de acceso, ancho de banda, costo y requisitos de consistencia.
- **Autoría única de escritura**: solo un entorno puede escribir un dataset, evitando conflictos.

## El diablo está en los detalles (HDFS vs GCS)

El problema no era mover bytes, sino que **HDFS y GCS tienen modelos de objetos, semántica de escritura y convenciones de rutas distintos**. Miles de pipelines estaban construidos sobre supuestos de HDFS; apuntarlos directo a GCS los habría roto de formas sutiles.

La solución combinó **committers de Spark optimizados** para preservar la semántica de commit, **Private Service Connect** para mejorar la red, y un **servicio de traducción de rutas** que convierte paths HDFS en ubicaciones GCS de forma automática. Resultado: cerca del **99% de los pipelines** migraron sin requerir cambios en su ownership.

El detalle que más resonó en redes: ese 99% es el titular real. Las migraciones se atascan en el 1% restante —jobs sin dueño de los que algo downstream depende en silencio—, no en la tecnología.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/uber-data-lake-migration/) · [Uber Engineering](https://www.uber.com/us/en/blog/uber-data-lake/)
