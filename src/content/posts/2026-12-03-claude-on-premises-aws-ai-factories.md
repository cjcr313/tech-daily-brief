---
title: "Claude se muda a tu data center: AWS llevará los modelos de Anthropic on-premises vía AI Factories"
author: "Nauta Lab"
pubDatetime: 2026-12-03T13:10:00Z
slug: claude-on-premises-aws-ai-factories
featured: false
draft: false
tags:
  - IA
  - Cloud
  - Anthropic
  - AWS
description: "AWS y Anthropic ampliaron su alianza en re:Invent: Claude ya puede correr dentro de los data centers propios del cliente vía AWS AI Factories, y estrena Managed Agents para Bedrock."
---

![Ilustración editorial de un data center con racks iluminados donde un núcleo de IA se integra a uno de los servidores](../../assets/images/claude-on-premises-aws-ai-factories.jpg)

El día 3 de re:Invent trajo una de esas noticias que cambian la conversación de adopción enterprise: **Claude, por primera vez, va a poder correr dentro del data center del cliente**. AWS y Anthropic ampliaron su colaboración para entregar los modelos de Claude on-premises a través de **AWS AI Factories**, con la inferencia ejecutándose en la infraestructura propia de cada organización, y de paso anunciaron **Claude Managed Agents para Amazon Bedrock**, disponible en preview.

Si tu industria te tiene atado a la soberanía de datos — banca, sector público, petroleras, esa fauna — esta es la pieza que faltaba.

## Qué se anunció exactamente

AWS AI Factories entrega infraestructura dedicada y completamente gestionada — aceleradores Trainium y GPUs de NVIDIA, networking de baja latencia, storage y bases de datos de alto rendimiento — sobre la cual Claude ahora es accesible **a través de las mismas APIs de Amazon Bedrock**. O sea: el código que ya escribiste contra Bedrock funciona igual; la diferencia es dónde corre la inferencia.

AWS además se hizo cargo de los requisitos de seguridad que impone Anthropic para correr sus modelos de frontera, algo clave para que esto no fuera un simple "instala el modelo y reza". Entre las primeras organizaciones evaluando llevar Claude on-prem con AI Factories están **Akbank, Forlex y Petrobras**.

El caso de uso es claro: empresas con espacio y energía ya invertidos en sus propios data centers, o con regulaciones que exigen que ciertos datos jamás salgan del edificio, pero sin el equipo ni el capital para montar infraestructura de IA de frontera por su cuenta.

## Claude Managed Agents para Bedrock

La segunda parte del anuncio: **Claude Managed Agents para Amazon Bedrock** (en preview) toma el agent harness de Anthropic y lo opera AWS como servicio gestionado, con los controles de seguridad de AWS incluidos. Si ya seguimos la trayectoria de los agentes gestionados de Claude — primero en su propia plataforma, después en Google Cloud — ahora le toca el turno al ecosistema AWS, que es donde vive la mayoría de la carga enterprise.

## Por qué importa

re:Invent 2026 está girando en torno a una tesis: la próxima etapa de la IA se gana en los **datos**, no solo en los modelos. Llevar inferencia de frontera a donde ya viven los datos — aunque eso sea un data center propio — es la continuación lógica. Y para los equipos de infraestructura el mensaje es nuevo: preparar rack, energía y red para "modelos de frontera como servicio" dentro de casa dejó de ser ciencia ficción.

**Fuentes:** [AWS / About Amazon](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents) · [TechCrunch](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/) · [ppc.land](https://ppc.land/aws-puts-claude-inside-customers-own-data-centres/)
