---
title: "AWS reconstruye su analítica para agentes: Athena ya corre DuckDB y Redshift y EMR vienen detrás"
author: "Nauta Lab"
pubDatetime: 2026-12-01T21:11:00Z
slug: aws-athena-duckdb-analitica-agentes
featured: false
draft: false
tags:
  - Arquitectura
  - Cloud
  - AWS
  - Bases de Datos
description: "La promesa de noviembre se cumplió: Athena ya corre DuckDB en preview, hasta 2x más rápido y 50% más barato, con DuckDB Scales para terabytes y un solo dialecto SQL para todo el stack de AWS."
---

![Ilustración editorial de un motor analítico compacto consultando un lago de datos con un mismo dialecto hacia warehouses y lagos conectados](../../assets/images/aws-athena-duckdb-analitica-agentes.jpg)

A fines de octubre, [Jassy lo adelantó en la llamada de resultados](/posts/aws-q3-duckdb-dialecto-sql-universal/): DuckDB sería el dialecto SQL universal del stack de storage y analytics de AWS. Hoy la promesa empezó a materializarse donde más duele — en la boleta: **Amazon Athena ya corre DuckDB en preview**, como primer servicio analítico de AWS construido sobre el motor, con Redshift y EMR en la cola. The New Stack lo bautizó como el sleeper del keynote, y con razón.

## Los números de Athena sobre DuckDB

- **Hasta 2x más rápido** que Athena engine v3, según AWS.
- **Hasta 50% más barato** en consultas de 100 GB o más.
- Los datos siguen donde están (S3), sin base de datos ni infraestructura que mantener: una query escrita para DuckDB corre igual en Athena.

La ganancia importa más de lo que parece, porque el usuario nuevo de la analítica no es humano. Una persona pregunta, mira la respuesta y decide el siguiente paso; **un agente dispara docenas de queries en paralelo y necesita respuestas en milisegundos**. Cada respuesta que llega más rápida y más barata permite al agente explorar más datos, pescar sus propios errores y llegar antes a la respuesta correcta.

## DuckDB Scales: del nodo único a decenas de terabytes

La objeción obvia al adoptar un motor diseñado para un solo servidor: ¿qué pasa con los jobs que no caben? La respuesta se llama **DuckDB Scales**, un plugin que esparce una misma query a través de múltiples servidores y combina los resultados — decenas de terabytes procesados en segundos. Las consultas cotidianas siguen corriendo en un solo nodo (rápidas y baratas), y cuando el trabajo crece **no hay que reescribir nada**: la misma query sirve para el análisis diario y para años de historia transaccional. Se abrirá como open source junto con la disponibilidad general de Athena, prevista para 2027.

## El fin del zoológico de dialectos

El movimiento de fondo es arquitectural: **DuckDB SQL como lenguaje común de la analítica de AWS**. Un agente que consulta datos puede usar el mismo dialecto en Athena, Redshift y EMR, en vez de cambiar sintaxis entre engines — menos errores, menos glue code, menos "funciona en dev, explota en prod". Detrás está DuckLabs, el equipo que creó DuckDB y que hoy es parte de AWS manteniendo el proyecto open source (más de 100 millones de descargas al mes). Y el dato revelador de la keynote: cuando los agentes eligen sus propias herramientas, **eligen DuckDB**.

El matiz escéptico sigue en pie: el "dialecto universal" lo define el proveedor que además es dueño del motor. El amortiguador es que DuckDB sigue siendo open source y la implementación de referencia no es propiedad de nadie. Pero la dirección es clara: la analítica de AWS se está rediseñando para su usuario más exigente — un agente con presupuesto por consulta.

**Fuentes:** [About Amazon — Athena con DuckDB](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries) · [The New Stack](https://thenewstack.io/aws-duckdb-athena-redshift-emr/) · [eWeek](https://www.eweek.com/news/aws-reinvent-2026-keynote-ai/)
