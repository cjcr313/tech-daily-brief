---
title: "Revolut mete un neocloud a su IA en producción: 200 GPUs H100 en Nebius"
author: "Nauta Lab"
pubDatetime: 2026-12-30T12:45:00Z
slug: revolut-neocloud-nebius-ia-produccion
featured: false
draft: false
tags:
  - Infraestructura
  - IA
  - Cloud
  - FinOps
description: "Revolut corre más de 200 GPUs NVIDIA H100 en Nebius, un neocloud, para fraude y soporte. Cómo un banco regulado mete IA en infraestructura nueva sin romper el stack."
---

![Ilustración editorial de un rack de GPUs en la nube integrándose al stack tecnológico de un banco digital](../../assets/images/2026-12-30-revolut-neocloud-nebius-ia-produccion.jpg)

La IA generativa creó una camada nueva de proveedores de nube: los **neoclouds**, especialistas en cómputo intensivo de GPUs que ya firmaron contratos de miles de millones con Anthropic, Meta y OpenAI. Pero la historia que importa ahora es otra: están empezando a entrar al **stack de producción** de empresas fuera del mundillo de la IA pura.

## El caso Revolut: más de 200 H100 en Nebius

**Revolut**, el neobanco británico, es el ejemplo del momento. Según [Nebius](https://nebius.com/customer-stories/revolut), la fintech corre cargas de IA sobre **más de 200 GPUs NVIDIA H100** en su nube, para todo tipo de casos: desde investigación de delitos financieros hasta atención al cliente.

La gracia es que Revolut es una **entidad financiera regulada**, con requisitos duros de seguridad y resiliencia operacional. Meterse en un neocloud no es un capricho: es una decisión de arquitectura con consecuencias reales.

## El costo escondido: otra nube, otra capa de complejidad

*The Stack* habló con **Pavel Nesterov**, Head of AI de Revolut, y con analistas de Gartner y Omdia. La conclusión de fondo: sumar un neocloud para cargas de IA agrega una **capa de complejidad** a un stack de producción que ya es maduro.

Los neoclouds resuelven un problema concreto —acceso a GPUs que en los hyperscalers escasean—, pero traen lo suyo: integración con las herramientas existentes, gobernanza, monitoreo y una línea de responsabilidad adicional cuando algo falla. Para una empresa regulada, "arrendar GPUs baratos" nunca es solo eso.

El patrón que se perfila es claro: los neoclouds dejan de ser la anécdota de los labs de IA y empiezan a ser pieza legítima de la infraestructura empresarial. La pregunta ya no es *si* entran, sino *cómo* se integran sin romper lo que ya funciona.

**Fuentes:** [The Stack](https://www.thestack.technology/how-revolut-brought-a-neocloud-into-its-production-ai-infrastructure-strategy/) · [Nebius](https://nebius.com/customer-stories/revolut)
