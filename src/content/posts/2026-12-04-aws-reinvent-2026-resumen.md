---
title: "AWS re:Invent 2026: Amazon Ergo open-weights, Trainium3SR y la ofensiva para confiar en agentes"
author: "Nauta Lab"
pubDatetime: 2026-12-04T13:00:00Z
slug: aws-reinvent-2026-resumen
featured: false
draft: false
tags:
  - Cloud
  - IA
  - AWS
description: "AWS re:Invent 2026 cierra con Amazon Ergo, un modelo frontier open-weights, el chip Trainium3SR, Bedrock Gateway y Athena con DuckDB. Resumen de lo que importa."
---

![Ilustración de un escenario de keynote tecnológico con torres de servidores y redes neuronales brillantes](../../assets/images/aws-reinvent-2026-resumen.jpg)

re:Invent 2026 se despide esta semana en Las Vegas con más de 60.000 asistentes y un mensaje claro: la conversación ya no es cómo construir agentes de IA, sino cómo **correrlos y confiar en ellos a escala**. Y para eso AWS soltó una batería de anuncios que va desde un modelo frontier open-weights hasta un chip de inferencia más rápido. Vamos por partes.

## Amazon Ergo: la apuesta frontier open-weights

El anuncio que más ruido generó. **Amazon Ergo** es un modelo de razonamiento agéntico pensado para trabajo real: ingeniería de software y flujos agénticos empresariales. Lo interesante no es solo el rendimiento, sino la decisión de liberarlo como **open-weights completo**.

Los números que destaca Amazon son jugosos: Ergo ocupa el **primer lugar entre los modelos open-weights de EE.UU. en los siete benchmarks de coding que reporta**, y en tareas internas mantenidas fuera del entrenamiento (retail hasta diseño de chips) supera a todos los open-weights probados y a la generación anterior de modelos propietarios: **GPT-5.5 y Opus 4.8**.

En costo y velocidad también apuesta fuerte: en AI SWE promedia **14,3 minutos y 1,41 dólares por tarea**, un 50% más rápido que Kimi K3.1 Pro y con un 10% menos de costo. Si se sostiene, es un golpe directo a la mesa donde juegan DeepSeek y los open-weights chinos.

## Hardware: Trainium3SR y la carrera de la inferencia

AWS presentó **Trainium3SR**, un chip de inferencia más rápido, junto con avances en las líneas de Trainium, Graviton y Nitro. La lectura es simple: a medida que el costo por tarea se vuelve el métrico que importa, el silicio propio es la palanca. Amazon no quiere depender solo de NVIDIA para la economía de la inferencia, y cada release de re:Invent lo confirma.

## Confiar en los agentes: Greenlight, Bedrock Gateway y más

El bloque más "enterprise" del keynote ataca el problema de 2027: agentes que actúan, no solo responden.

- **AWS Greenlight** (preview): servicio de razonamiento automatizado que mantiene a los agentes "dentro de los límites y en tarea", para confiarles trabajo complejo.
- **Amazon Bedrock Gateway y smart routing** (gated preview): gestión fina de costos de IA entre modelos.
- **Kiro Crew**: agente compartido de equipo, donde el avance de un developer mueve al resto.
- **Project C2**: agentes + razonamiento automatizado para cazar bugs que los modelos no ven; ya encontró **más de 800 bugs en 22 proyectos open source populares**.
- **AWS Context**: grafo vivo de cómo se conecta los datos de la empresa.
- **AWS Continuum**: el servicio de seguridad autónoma suma tres capacidades nuevas.

Y para la gente de datos: **Amazon Athena ahora corre sobre DuckDB**, el primer servicio analítico de AWS construido sobre esa tecnología, y DuckDB SQL apunta a ser el lenguaje universal de analítica en AWS. Los fans del pato están de fiesta.

**Fuentes:** [AWS re:Invent 2026 News Briefing](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) · [Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) · [Trainium3SR](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) · [Forbes](https://www.forbes.com/sites/rscottraynovich/2026/12/03/amazon-positions-for-enterprise-ai-and-potential-ai-price-war/)
