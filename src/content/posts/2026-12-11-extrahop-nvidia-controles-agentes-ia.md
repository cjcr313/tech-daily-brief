---
title: "ExtraHop y NVIDIA vigilan agentes de IA en Kubernetes con un modelo de cero confianza"
author: "Nauta Lab"
pubDatetime: 2026-12-11T21:00:00Z
slug: extrahop-nvidia-controles-agentes-ia
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - Kubernetes
  - Agentes
description: "ExtraHop une RevealX con OpenShell y Sentry de NVIDIA para vigilar agentes de IA en Kubernetes: identidad, menor privilegio y monitoreo que puede suspenderlos."
---

![Ilustración editorial de agentes de IA dentro de contenedores Kubernetes supervisados por una red de seguridad con escudos y flujos de datos](../../assets/images/2026-12-11-extrahop-nvidia-controles-agentes-ia.jpg)

## La colaboración

ExtraHop anunció una colaboración de ingeniería con NVIDIA para controles de seguridad sobre **agentes de IA empresariales**. NVIDIA, además, se sumó a la **Agentic SOC Alliance**, la alianza respaldada por ExtraHop, CrowdStrike y LangChain.

En concreto, la integración conecta **ExtraHop RevealX** (su plataforma de detección y respuesta de red) con la **OpenShell Reference Architecture** de NVIDIA y **NVIDIA Sentry**, para supervisar agentes de IA corriendo en entornos **Kubernetes**. El objetivo declarado: dar a cada agente un dueño definido, reglas de menor privilegio y un monitoreo separado capaz de **suspender un agente para investigarlo** si se comporta de forma insegura.

## El problema que ataca

El argumento es directo: las empresas están pasando de pilotos de IA a sistemas en producción que actúan sobre aplicaciones, datos y flujos de trabajo. Y un agente puede tener **acceso legítimo** a un sistema y, aun así, actuar fuera de los procesos aprobados o comportarse distinto en vivo que en testing.

Frente a eso, la propuesta no es un único botón de apagado, sino **política + supervisión independiente**: cada servicio agéntico queda amarrado a un dueño responsable que define su propósito, permisos y autoridad de respuesta, mientras los sistemas de monitoreo chequean el comportamiento contra esas reglas.

## Cómo funciona en la práctica

ExtraHop mapea la actividad de agente, modelo, herramienta y **Model Context Protocol (MCP)** a identidades de Kubernetes —namespaces, pods y servicios—. Así, la política y el ownership quedan pegados al servicio de negocio incluso cuando las apps escalan, se reinician o se mueven entre contenedores efímeros.

Del lado de NVIDIA: **OpenShell** gobierna cómo ejecuta el agente y qué acceso tiene a modelos, herramientas y datos, mientras **NVIDIA Sentry** extiende el monitoreo a un dominio de seguridad aislado por hardware sobre infraestructura **BlueField**. ExtraHop aporta la evidencia de red y el contexto de Kubernetes para detectar comportamiento inseguro y medir efectos colaterales sobre servicios dependientes.

## Cero confianza para IA

El framework aplica principios de *zero trust* a los sistemas de IA: identidad explícita, autorización de menor privilegio, observación continua y respuesta gobernada. El foco no es solo el acceso claramente no autorizado, sino también el **comportamiento dañino dentro de permisos ya existentes** —como extracción excesiva de datos, uso anómalo de herramientas o actividad de IA fuera de los flujos aprobados.

Cuando un agente se considera inseguro, playbooks aprobados por su dueño pueden **suspenderlo, restringir acceso y preservar evidencia**, para luego remediar la app, la política o las credenciales antes de autorizar la recuperación con verificación independiente.

**Fuentes:** [IT Brief UK](https://itbrief.co.uk/story/extrahop-nvidia-team-up-on-ai-agent-controls) · [Cyber Magazine](https://cybermagazine.com/news/nvidia-extrahop-agentic-soc-alliance-boost-ai-security) · [International Security Journal](https://internationalsecurityjournal.com/extrahop-ai-safety-nvidia/)
