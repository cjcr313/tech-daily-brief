---
title: "Google extiende la gobernanza de agentes de IA a GKE: identidad, registro y gateway por nombre"
author: "Nauta Lab"
pubDatetime: 2026-12-07T20:30:00Z
slug: google-gobernanza-agentes-ia-gke
featured: false
draft: false
tags:
  - Kubernetes
  - Seguridad
  - GKE
  - IA
description: "Google lleva la gobernanza de agentes de IA a GKE: identidad por agente, registro automático y gateways que aplican políticas por nombre en vez de por IP, con Model Armour de filtro."
---

![Agentes de IA como fichas brillantes pasando por un gateway de seguridad dentro de un clúster de Kubernetes](../../assets/images/google-gobernanza-agentes-ia-gke.jpg)

Cuando un agente de IA pasa de demo a producción, deja de ser un microservicio predecible: en tiempo de ejecución decide a qué herramientas, modelos y otros agentes llamar. Eso rompe los controles clásicos de red L3/L4, pensados para tráfico con patrones conocidos. Google acaba de responder con **gobernanza de agentes para GKE**, extendiendo los controles que ya existían para Cloud Run y entornos multicloud/on-premises.

## Identidad y registro: el agente deja de ser una IP

La idea central es que cada agente etiquetado recibe una **identidad propia a través de Agent Identity** y se registra automáticamente en **Agent Registry**. Con eso, los equipos de plataforma y seguridad pueden escribir políticas que referencian a los agentes, servidores MCP y herramientas **por nombre, no por dirección IP**.

Sobre esa base corren tres tipos de acceso: *ingress* (acceso de clientes gobernado, en preview), *egress* hacia destinos fuera del clúster (en preview) y el tráfico este-oeste dentro del clúster (en gated preview).

## Gateways y filtro de contenido

La arquitectura combina identidad, registro, control de acceso, filtrado de contenido, gateways y observabilidad. El **Agent Gateway** aplica políticas para el acceso de clientes y el de salida, tanto dentro como fuera del clúster, mientras que **Model Armour** revisa prompts, respuestas y payloads de herramientas en busca de amenazas como *prompt injection* o exfiltración de datos.

Un punto técnico interesante: todo se apoya en el **networking ambient de GKE**, el modo sin sidecar que captura el tráfico fuera de los pods en vez de meter un proxy en cada workload. Eso mueve la aplicación de políticas fuera del pod y reduce la chance de que un agente **se salte los controles cambiando su propia configuración**.

## El ejemplo del retail

Google ilustra el sistema con un retailer que corre un agente de soporte y un servidor MCP de pedidos en un clúster GKE. El servidor tiene dos herramientas: consultar estado de pedido y cancelar pedido. La política permite las consultas pero **bloquea las cancelaciones**. Con un gateway GKE *MCP-aware* (vía `GCPAgentGateway`) y una `GCPAuthzPolicy`, un intento de invocar la herramienta de cancelación se corta **antes de que la request llegue al servidor MCP**.

Y si un servicio externo devuelve instrucciones ocultas para manipular al agente, Model Armour lo detecta y bloquea la respuesta antes de que el agente la reciba. El mensaje de fondo es el mismo que vienen repitiendo todos los grandes: la gobernanza de agentes ya no es opcional, es la condición para pasar a producción.

**Fuentes:** [IT Brief Asia](https://itbrief.asia/story/google-extends-ai-agent-governance-to-gke-clusters) · [Google Cloud](https://cloud.google.com/)
