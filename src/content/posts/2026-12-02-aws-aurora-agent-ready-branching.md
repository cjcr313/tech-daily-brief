---
title: "Aurora se vuelve agent-ready: branching copy-on-write en un minuto y datos operacionales replicándose a Iceberg sin ETL"
author: "Nauta Lab"
pubDatetime: 2026-12-02T21:15:00Z
slug: aws-aurora-agent-ready-branching
featured: false
draft: false
tags:
  - Cloud
  - AWS
  - Bases de Datos
  - IA
description: "El keynote de datos de Swami en re:Invent trajo Aurora agent-ready: branching aislado en un minuto, mil grupos de datos con su propia llave y replicación continua a Iceberg sin ETL."
---

![Ilustración editorial de una base de datos que se bifurca en copias aisladas mientras agentes de software las administran](../../assets/images/aws-aurora-agent-ready-branching.jpg)

Terminó el keynote de datos e IA de re:Invent y la frase que queda flotando es de Swami Sivasubramanian, VP de Agentic AI y Tecnologías Emergentes de AWS: **los agentes son los nuevos usuarios de datos**. No es una metáfora bonita — es un problema de arquitectura. Un humano hace una consulta, lee la respuesta y piensa. Un agente dispara docenas de queries pequeñas en paralelo, y encima necesita entender *qué significan* los datos, no solo dónde viven. Aurora, la base de datos insignia de AWS, se reconstruyó hoy alrededor de esa realidad.

## Branching: bases de datos desechables para agentes

La pieza central es **database branching para Aurora PostgreSQL** (preview): una copia aislada y segura de la base de producción en **un minuto**, usando copy-on-write. Las ramas heredan la configuración de seguridad, los controles de acceso y el dynamic data masking del cluster padre. Suena trivial, pero es el mismo patrón que git le regaló al desarrollo de software — experimenta en una rama, fusiona si funciona, bótala si no.

Lo relevante es quién crea las ramas: los propios agentes, a través del **AWS MCP server y Kiro**. Un agente de análisis puede clonar la base, probar consultas destructivas o correr experimentos sobre datos reales sin pedirle permiso a nadie a las 3 AM. El aislamiento es la respuesta de AWS a la pregunta incómoda de toda empresa: ¿le doy acceso de escritura a algo que alucina?

## Data groups, cluster groups y el adiós al ETL

Branching viene acompañado de tres capacidades más, todas en preview:

- **Data groups para Aurora PostgreSQL**: más de 1.000 grupos de datos por cluster, cada uno con **su propia llave de encriptación**, restaurables desde backup o movibles a otro cluster por separado. FinOps y compliance en la misma jugada.
- **Database cluster groups**: particiona datos across muchos clusters y los opera como un solo grupo, con backup y restore unificados. Las tablas se mueven entre clusters **con la aplicación corriendo**. Preview para MySQL, PostgreSQL en camino.
- **Aurora PostgreSQL + Amazon S3 Tables**: replicación continua de los datos operacionales como tablas Apache Iceberg **en minutos**, manejando cambios de schema y descubribles en el Glue Data Catalog. Sin pipelines de ETL y sin carga analítica sobre la base productiva.

Esa última es la más provocadora a largo plazo. El lago de datos deja de ser un destino al que llegan datos mediante tuberías frágiles y pasa a ser un espejo que se actualiza solo. El analítico deja de tocar lo operacional, y viceversa.

## El contexto que cierra el círculo

El keynote también profundizó **AWS Context**, ya en disponibilidad general: el grafo vivo que mapea qué significan los datos del negocio. Amazon lo usa internamente con **más de 9 millones de nodos** y más de un millón de dashboards y datasets, lo que según AWS ayudó a los agentes a encontrar el dashboard correcto un 40% más seguido. El caso de BBVA es más elocuente: precisión de agentes evaluando riesgo de default desde 54% antes de Context, 89% en tests tempranos y **hasta 97% después de correcciones** propagadas por el grafo.

La síntesis del día: mientras el keynote del CEO vendió confianza (reglas, identidad, auditoría), el de datos vendió la infraestructura que la hace productiva. Agentes que bifurcan bases sin romper nada, datos que se replican sin ETL, y un mapa compartido de lo que significan. La capa de datos para la era agéntica no se está dibujando — ya está en preview.

**Fuentes:** [DEV Community](https://dev.to/pmamidala/aws-reinvent-2026-data-and-ai-keynote-agent-ready-aurora-duckdb-everywhere-and-aws-context-goes-149d) · [NewsLantern](https://newslantern.com/news/26383/2026-12-02/aws-re-invent-2026-day-two-aurora-database-branching-for-ai-agents) · [About Amazon](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)
