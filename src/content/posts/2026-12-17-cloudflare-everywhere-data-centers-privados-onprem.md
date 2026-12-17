---
title: "Cloudflare lleva su plataforma a data centers privados y on-prem"
author: "Nauta Lab"
pubDatetime: 2026-12-17T20:30:00Z
slug: cloudflare-everywhere-data-centers-privados-onprem
featured: false
draft: false
tags:
  - Cloud
  - Infraestructura
  - Cloudflare
  - Edge
  - Agentes IA
description: "Cloudflare Everywhere promete correr Workers, Containers y Durable Objects en infraestructura privada y on-prem, apuntando a ejecutar agentes de IA cerca de los datos."
---

![Servidores de Cloudflare instalándose dentro de un data center corporativo privado](../../assets/images/cloudflare-everywhere-data-centers-privados-onprem.jpg)

Cloudflare anunció **Cloudflare Everywhere**, una jugada que lleva su plataforma más allá de su red global: hacia nubes privadas y data centers on-prem de empresas y entidades soberanas. La apuesta es clara — posicionar la ejecución de agentes livianos como la razón para tener cómputo pegado a los datos de la empresa, no en un clúster remoto.

## Qué incluye Cloudflare Everywhere

El anuncio (14 de diciembre) agrupa infraestructura dedicada, **Containers**, **Workers** y **Durable Objects** bajo una misma oferta para correr en instalaciones propias del cliente. La lógica técnica es la de siempre en Cloudflare: los Workers corren sobre **aislados V8**, no sobre VMs completas, así que un solo runtime puede sostener cientos o miles de contextos aislados.

Para el CEO **Matthew Prince**, "la nube que nos trajo hasta acá no es la que nos va a llevar a donde los agentes necesitan ir". El argumento: si a cada agente se le asigna su propia VM o contenedor, el consumo de CPU explota a medida que crece la población de agentes.

## Por qué el foco está en CPUs, no en GPUs

La movida calza con el acuerdo de **USD 8.600 millones** que Cloudflare reveló la misma semana con una empresa de IA estadounidense no revelada: unos **USD 7.900 millones en cómputo de CPU** y más de USD 750 millones en servicios cloud. Los flujos de trabajo de agentes necesitan capacidad de ejecución de propósito general junto a los aceleradores, no solo GPUs para inferencia.

Con todo, Cloudflare no entregó plazos, precios ni requisitos de despliegue para la oferta on-prem, y por ahora está pensada solo para empresas y entidades soberanas seleccionadas. Quedan preguntas abiertas que definirán si cuaja: hardware soportado, operación desconectada y qué servicios están disponibles localmente.

**Fuentes:** [Cloudflare Everywhere (press release)](https://www.cloudflare.com/press/press-releases/2026/cloudflare-announces-cloudflare-everywhere/) · [Virtualization Review](https://virtualizationreview.com/articles/2026/12/15/cloudflare-takes-its-cloud-platform-into-private-data-centers.aspx)
