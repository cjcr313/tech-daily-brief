---
title: "Google publica los tres patrones para correr agentes de IA en Kubernetes"
author: "Nauta Lab"
pubDatetime: 2026-12-23T21:00:00Z
slug: google-tres-patrones-kubernetes-agentes-ia
featured: false
draft: false
tags:
  - Kubernetes
  - IA
  - Agentes
  - Google Cloud
  - GKE
description: "Google detalló tres topologías para desplegar agentes de IA en GKE —co-ubicado, desacoplado y multi-agente— separando el cerebro (razonamiento) de las manos (ejecución aislada)."
---

![Ilustración editorial de un agente de IA dividido entre un cerebro de razonamiento y manos de ejecución sobre nodos de Kubernetes](../../assets/images/2026-12-23-google-tres-patrones-kubernetes-agentes-ia.jpg)

Google acaba de ponerle estructura a una pregunta que media industria se hace: ¿cómo se corre un agente de IA en producción sin que se te escape la plata o las llaves? La respuesta, publicada en su guía de infraestructura de IA, son tres patrones de despliegue para Google Kubernetes Engine (GKE).

## El cerebro y las manos

El marco parte de una idea simple: todo agente de IA se puede dividir en dos partes. El **cerebro**, que es el loop de razonamiento, y las **manos**, que son los entornos de ejecución aislados donde el agente hace el trabajo real. La decisión arquitectónica central es si esos dos elementos corren juntos, separados o repartidos entre varias fronteras de confianza.

## Los tres patrones

**Co-ubicado (co-located).** El razonamiento y las herramientas viven en un solo sandbox. Sirve para cargas intensivas en herramientas, porque el agente accede a archivos locales sin round-trips por red, y simplifica el deploy con software de agentes CLI empaquetado en una sola imagen. Las credenciales no se guardan dentro del sandbox: las API keys se inyectan en el egress gateway y la identidad de workload se verifica fuera del contenedor.

**Desacoplado (decoupled).** El planificador corre en un entorno de confianza distinto y controla uno o más sandboxes aislados desde el mismo snapshot de workspace. Es el patrón para ejecutar código no confiable sin exponer las llaves del modelo ni los controles de runtime. La conexión entre planificador y sandbox puede ir en dos direcciones: el planificador inicia la conexión hacia el sandbox (bloqueando su salida a internet) o el sandbox abre una conexión saliente al planificador.

**Multi-agente.** Varios cerebros operan a través de fronteras de confianza, cada uno con su propia identidad, permisos, presupuesto y pista de auditoría. El ejemplo clásico: un agente de coding le pasa el trabajo a un verificador independiente para que nadie apruebe su propio pull request.

## El runtime que lo sostiene

Los hand-offs entre agentes no comparten sockets ni memoria en vivo: en el patrón co-ubicado se pasan por el disco, y en el desacoplado por un protocolo de control plane con snapshots inmutables del workspace.

Debajo de todo está **Agent Substrate** como runtime y **AX (Agent eXecutor)** como la capa que define tarea y workspace en un entorno declarativo. La gracia es que el mismo manifiesto se mueve de tu máquina a GKE sin reescribir la especificación.

**Fuentes:** [Google Cloud Blog](https://cloud.google.com/blog/topics/ai-infrastructure/whats-new-in-ai-infrastructure-this-month) · [SecurityBrief](https://securitybrief.co.nz/story/google-outlines-three-kubernetes-patterns-for-ai-agents)
