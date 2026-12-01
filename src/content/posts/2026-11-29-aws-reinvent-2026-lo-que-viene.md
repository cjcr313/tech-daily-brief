---
title: "re:Invent 2026 arranca mañana: cinco keynotes, 2.200 sesiones y Sam Altman en el escenario"
author: "Nauta Lab"
pubDatetime: 2026-11-29T13:25:00Z
slug: aws-reinvent-2026-lo-que-viene
featured: false
draft: false
tags:
  - Cloud
  - AWS
  - IA
  - Eventos
description: "re:Invent 2026 parte el lunes 30 en Las Vegas: Matt Garman abre con Sam Altman y Peter DeSantis, Swami promete un bloque nuevo llamado context y todo gira en torno a la era agéntica."
---

![Ilustración editorial de un gran escenario de conferencia tecnológica en Las Vegas con reflectores y motivos de nube y agentes de IA](../../assets/images/placeholder.jpg)

Mañana lunes 30 arranca **re:Invent 2026** en Las Vegas, y la cita anual de AWS viene cargada: cinco keynotes entre lunes y jueves, más de **2.200 sesiones** y un invitado que levanta cejas: **Sam Altman, CEO de OpenAI**, compartirá escenario con Matt Garman en el keynote inaugural. El hilo que atraviesa todo el programa, sin sorpresa para nadie, es la era agéntica.

## El menú de keynotes

- **Lunes 30, 19:30 (hora de Las Vegas)**: Matt Garman (CEO de AWS) presenta los lanzamientos y las innovaciones que impulsan "la era agéntica, desde infraestructura de IA hasta agentes". Lo acompañan Peter DeSantis (cuyo título ya lo dice todo: SVP de Foundational AI, Custom Silicon *y* Quantum Computing), la COO de Allianz Barbara Karuth-Zelle, Tony Xu de DoorDash y Sam Altman.
- **Martes 1, 08:30**: el Dr. Swami Sivasubramanian (VP de Agentic AI y Emerging Technologies) promete meter los agentes en producción con "bases de datos y analítica repensadas" y un bloque de construcción nuevo al que AWS llama **context**. Invitados: Delta Air Lines y Cox Automotive.
- **Miércoles 2, 08:30**: Ruba Borno, Matt Garman y Matt Yanchyshyn para el track de partners: dónde invertir y cómo co-vender en la era agéntica.
- El quinto plato fuerte es el **developer keynote**, con Eric Johnson, Marc Brooker, Martin Beeby y Neha Rungta: "de la idea a la app en vivo en minutos, agentes que funcionan y confiar en el código que escribe la IA".

## Lo que conviene vigilar desde casa

- **Servicios nuevos en vivo**: AWS lanza productos durante los keynotes a lo largo de la semana. Los anuncios del lunes suelen definir el tono — este año, todo apunta a infraestructura de IA y silicio propio.
- **La primitiva "context"**: si AWS está estandarizando un bloque de contexto para agentes — memoria, permisos, datos — eso toca directamente a cualquiera construyendo sobre Bedrock, MCP o glue code propio. El martes es el día para aclarar.
- **Bases de datos para agentes**: el elenco del martes (Swami, Andy Warfield y Hannes Mühleisen, sí, el de DuckDB) huele a cambios serios en la capa de datos para cargas agénticas.
- **Separar el trigo**: el marketing va a decir "agentic" en cada slide. La tarea práctica es distinguir lo que ya se puede usar en producción de lo que es demo con luces.

Si no estás en Vegas, los keynotes se transmiten gratis desde el sitio del evento, con replay. Acá vamos a seguir los anuncios que importan para quien opera infraestructura de verdad.

**Fuentes:** [AWS re:Invent 2026](https://aws.amazon.com/events/reinvent/) · [AWS Keynotes](https://aws.amazon.com/events/reinvent/sessions/keynotes/) · [COINOTAG](https://en.coinotag.com/amazon-aws-reinvent-las-vegas-sam-altman-keynote)

### Update: 30 de noviembre de 2026 — abrió la fiesta, y el primer plato fue ofimática

Confirmado: **re:Invent 2026 arrancó hoy** en Las Vegas — edición número 15, más de 60.000 asistentes y 2.200+ sesiones — y AWS no esperó al primer keynote para soltar noticias: estrenó **Quick Docs, Quick Sheets y Quick Slides**, una suite ofimática donde agentes de IA autónomos trabajan *dentro* de los archivos junto a las personas, apuntándole directo al territorio de Microsoft Office y Google Workspace (lo cubrimos en un artículo aparte). Sam Altman sigue confirmado en el keynote de Matt Garman — con OpenAI sosteniendo además un acuerdo de chips con AWS por cerca de 2 GW — y el resto de la semana promete: bases de datos agénticas, el bloque "context" de Swami y la habitual lluvia de GA's. Seguimos reportando desde acá.

**Fuentes:** [The News (AFP)](https://www.thenews.com.pk/latest/1425786-amazons-aws-launches-ai-docs-sheets-and-slides-in-quick-to-rival-microsoft-google) · [TechTimes](https://www.techtimes.com/articles/331811/20261130/aws-reinvent-2026-starts-monday-sam-altman-joins-ceo-keynote-openai-holds-2-gw-aws-chip-deal.htm) · [AWS re:Invent 2026](https://aws.amazon.com/events/reinvent/)

### Update: 1 de diciembre de 2026 — El keynote central aterrizó y la primitiva "context" ya tiene nombre

El pronóstico se cumplió: la capa de datos para agentes llegó con **AWS Context en GA** (grafos de contexto que mapean el negocio, gratis para Aurora, DynamoDB, Athena y Redshift), **Athena corriendo DuckDB en preview** (hasta 2x más rápido), el modelo open-weight **Amazon Ergo** (1,1 billones de parámetros, hasta 2.200 tokens/seg con Trainium3SR) y **Greenlight**, el servicio de automated reasoning que convierte reglas en inglés en barreras verificables fuera del modelo. Los detalles, desarrollados en los posts de hoy.

**Fuentes:** [About Amazon — News Briefing día 2](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) · [eWeek](https://www.eweek.com/news/aws-reinvent-2026-keynote-ai/)
