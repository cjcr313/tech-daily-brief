---
title: "El silicio para la era agéntica: Trainium4 con 10x de cómputo, Graviton5 y Nitro v7 cerraron los keynotes de re:Invent"
author: "Nauta Lab"
pubDatetime: 2026-12-03T21:05:00Z
slug: aws-infraestructura-era-agentica
featured: false
draft: false
tags:
  - Infraestructura
  - Cloud
  - AWS
  - IA
description: "Matt Wood cerró re:Invent 2026 con el deep dive de silicio para la era agéntica: Trainium4 con 10x de cómputo, Nitro v7 cuadruplicando el ancho de banda y P7 Rubin ya disponible."
---

![Ilustración editorial de chips y servidores de un data center iluminándose en ráfagas para responder cargas de trabajo impredecibles](../../assets/images/aws-infraestructura-era-agentica.jpg)

El último keynote de re:Invent 2026 —el **Technical Innovations Keynote** de este jueves, cargado por Matt Wood, chief AI and technology officer de AWS— no trajo un producto estrella sino algo más interesante: el tour completo bajo el capó, **del silicio al storage, para soportar workloads agénticos**. La tesis de fondo: los agentes no hacen una consulta y esperan; disparan docenas de queries chicas, cambian de plan a mitad de tarea y exigen capacidad en milisegundos. La nube de abajo tiene que estar construida para tráfico **bursty e impredecible**, no para el ritmo tranquilo de un humano navegando.

## Trainium4 ya está superando sus propias metas

El dato que más circula del keynote: **Trainium4**, anunciado el año pasado, va camino a entregar **10x el cómputo FP4 de Trainium3** — arriba del objetivo original de 6x — más **5x el ancho de banda de memoria, 2x la capacidad de memoria y 2x la eficiencia energética**. Los UltraServers basados en Trainium4 se esperan en producción en el **segundo semestre de 2027**.

El contexto inmediato lo dio el propio AWS: **el 80% de los tokens de Amazon Bedrock ya corren sobre Trainium**, la compañía instala un chip de IA **cada 14 segundos** y más de 300.000 organizaciones hacen inferencia en Bedrock. El negocio de chips custom pasó los **US$25 mil millones de run rate anual** en el segundo trimestre de 2026. Con esa base, la apuesta por Trainium4 es menos "anuncio de producto" y más plan de expansión industrial.

## Graviton5 y Nitro v7: el silicio del workload diario

Para el cómputo que no sale en titulares pero paga las cuentas, AWS lanzó **seis instancias Graviton5 nuevas junto a Nitro v7**:

- **C9gn** (preview): optimizada para red, las primeras instancias con tarjetas Nitro v7, hasta **600 Gbps** de bandwidth, hasta 50% más de rendimiento por paquete y hasta 25% más de cómputo que C8gn. Disponible en US East (N. Virginia).
- **X9gdz** (preview): variante de alta frecuencia para EDA (diseño de chips), hasta 96 vCPUs, 1,5 TiB de memoria y 11,4 TB de NVMe local. En US West (Oregón).

**Nitro v7** sube a **1,6 Tbps** de ancho de banda — 4x lo de Nitro v6 — con 50% más de paquetes por segundo. La escala de adopción de Graviton es el telón de fondo: **más del 98% de los mil clientes más grandes de EC2 usan Graviton**, que ofrece entre 30 y 40% mejor precio-rendimiento y habría ahorrado a los clientes unos **US$11,8 mil millones desde 2018**.

## P7 VeraRubin disponibles y la promesa NVIDIA

En la capa NVIDIA, las instancias **EC2 P7-VeraRubin UltraServers y P7-Rubin ya están disponibles**, construidas sobre la arquitectura Vera Rubin, con hasta **2,5x mejor inferencia y casi 2x mejor training** frente a GB300 Ultra, según AWS. La compañía además se comprometió a desplegar **al menos 2 millones de GPUs NVIDIA adicionales en 2027 y 2028**.

## Por qué importa

Más allá de los números, el mensaje del keynote cierra la semana de re:Invent con una idea que los equipos de infra deberían llevarse anotada: si vas a correr agentes en producción, **tu factura de inferencia y tu latencia son hoy, sobre todo, una pregunta de silicio**. La ruta barata y rápida en AWS es Ergo sobre Trainium3 (con Ergo Turbo sobre Trainium3SR en preview limitada para lo que necesita más velocidad), mientras Graviton5 y Nitro v7 apuntan al workload cotidiano que los agentes martillan con consultas chicas y constantes. La infraestructura dejó de diseñarse para humanos con paciencia.

**Fuentes:** [DEV Community – Technical Innovations Keynote](https://dev.to/pmamidala/aws-reinvent-2026-technical-innovations-keynote-infrastructure-for-the-agentic-era-40nk) · [Investing.com](https://uk.investing.com/news/stock-market-news/aws-at-reinvent-2026-betting-on-faster-ai-infrastructure-93CH-5017105) · [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)
