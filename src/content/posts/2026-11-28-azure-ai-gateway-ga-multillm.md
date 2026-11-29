---
title: "Azure AI Gateway llega a GA: un controlador de tráfico para todos tus LLMs (con precios)"
author: "Nauta Lab"
pubDatetime: 2026-11-28T21:04:00Z
slug: azure-ai-gateway-ga-multillm
featured: false
draft: false
tags:
  - Cloud
  - Azure
  - IA
description: "Azure AI Gateway ya es GA: gobernanza central para Foundry, OpenAI, Anthropic y Bedrock, federación MCP y precios claros que parten en enero de 2027. El detalle acá."
---

![Ilustración editorial de un gateway central que enruta tráfico entre distintos proveedores de modelos de IA](../../assets/images/2026-11-28-azure-ai-gateway-ga-multillm.jpg)

Microsoft pasó Azure AI Gateway a disponibilidad general, y no como un feature más de API Management: ahora es un servicio standalone con su propio roadmap enfocado solo en IA. La jugada responde a un problema que ya tiene toda empresa con más de un proveedor de modelos: cero visibilidad central de qué entra, qué sale y cuánto cuesta.

## Qué hace (y qué frenta)

La idea es ser el punto de entrada único para todo el tráfico de modelos. El gateway puede frontear Microsoft Foundry, Azure OpenAI, OpenAI, Anthropic, Amazon Bedrock, Google Vertex AI y cualquier endpoint compatible con OpenAI. O sea, prácticamente el mercado completo desde un solo lugar, con políticas, control de tráfico y observabilidad centralizados.

El detalle más picante para el mundo agéntico: federación de servidores MCP. El gateway convierte especificaciones OpenAPI, conectores y APIs de API Management en herramientas MCP, y Microsoft Agent 365 puede descubrir esos servidores y aplicar políticas de herramientas que el propio gateway hace cumplir. El router de modelos basado en costo y calidad (Model Router) sigue en preview, pero el marco ya está armado.

## Los números, porque alguien tiene que pagar esto

Con la GA el pricing dejó de ser misterio: cada gateway incluye 10.000 requests gratis al mes, y el cobro arranca el 1 de enero de 2027 con US$500 por gateway al mes hasta 10 millones de requests, más US$20 por cada millón adicional. El servicio corre hoy en 17 regiones, con precios regionales por publicar cuando se encienda la facturación.

Traducido: para una empresa que enruta millones de requests, el gateway es casi margen; para la que recién está armando su estrategia multi-modelo, el free tier permite experimentar gratis hasta fin de año.

## Por qué importa

La etapa "un proveedor de modelos" ya pasó. Las arquitecturas reales mezclan Foundry para lo sensible, modelos externos para lo barato y un agente por ahí usando tools MCP sin que nadie audite nada. Un gateway centralizado convierte ese zoológico en algo gobernable: una sola puerta con telemetría, límites, presupuesto y control de proveedores.

No es un concepto nuevo (los gateways de IA ya eran categoría), pero que Microsoft lo meta en el núcleo de Azure con SLA, precios y integración con Agent 365 cambia el estándar para el enterprise. Si tu arquitectura multi-LLM hoy es un script de ruteo casero, esto te avisa que ya existe la versión con soporte.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/11/azure-ai-gateway-ga/) · [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/integrationsonazureblog/azure-ai-gateway-is-now-generally-available-ship-faster-stay-in-control/4572644)
