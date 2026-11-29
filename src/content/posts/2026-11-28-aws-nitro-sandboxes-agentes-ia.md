---
title: "AWS Nitro Sandboxes: dónde corre el código que escribe tu agente IA"
author: "Nauta Lab"
pubDatetime: 2026-11-28T21:08:00Z
slug: aws-nitro-sandboxes-agentes-ia
featured: false
draft: false
tags:
  - Cloud
  - AWS
  - IA
description: "AWS Nitro Sandboxes aísla el código que generan los agentes IA en contenedores sellados dentro de una misma instancia EC2, con modo confidencial para assets encriptados."
---

![Ilustración editorial de contenedores aislados dentro de una instancia que ejecuta código de agentes IA](../../assets/images/2026-11-28-aws-nitro-sandboxes-agentes-ia.jpg)

La pregunta que nadie quería hacer en voz alta ya era inevitable: si mi agente IA escribe código y lo ejecuta, ¿exactamente dónde corre eso y a qué puede acceder? AWS le puso nombre y apellido a su respuesta con Nitro Sandboxes, que extiende el aislamiento de hardware del hipervisor Nitro a workloads contenedorizados dentro de una misma instancia EC2.

## Cómo funciona

La arquitectura es la elegante: en vez de mandar cada ejecución a una VM distinta, los sandboxes corren como múltiples workloads contenedorizados aislados dentro de una sola instancia, tomando CPU y memoria directamente de la instancia padre. Y el punto que va a agradecer cualquier equipo de plataforma: los pipelines de desarrollo no se tocan. En EKS Auto Mode o ECS Managed Instances puedes meter workloads en sandboxes solo cambiando la configuración de runtime, sin modificar la imagen del contenedor ni cargar con el overhead de mantenimiento del clúster y upgrades de software.

En la práctica, el aislamiento de hardware deja de ser un proyecto de infraestructura y pasa a ser un toggle de deploy. Para equipos que corren código generado por agentes en producción, eso es la diferencia entre "lo vamos a evaluar el próximo trimestre" y "lo activamos este sprint".

## Standard vs. confidential

Acá viene lo interesante para los vendors. El sandbox opera en dos modos: standard y confidential. En modo confidencial, la propia instancia padre queda bloqueada de inspeccionar el contenido del sandbox, lo que permite a proveedores de software y de modelos enviar assets encriptados a clientes y forzar parámetros de ejecución mediante controles de política.

La granularidad de red también es fina: workloads que no necesitan red corren en sandboxes literalmente sin interfaces de red, y los agentes que sí requieren acceso externo operan con conectividad restringida y regulada. "Confiar pero aislar" dejó de ser un slogan de slide.

## El contexto: aislar lo que la IA despliega

Esto no ocurre en el vacío. A medida que las organizaciones pasan del experimento a la operación autónoma, el radio de impacto del código que nadie escribió a mano se volvió el problema de arquitectura del año, y AWS no es el único en la pista: Azure ya había mostrado su propio sandbox para agentes en AKS. La apuesta de AWS es que el hipervisor, la capa más dura de romper, es el lugar correcto para encerrar a los agentes.

La pregunta abierta sigue siendo de gobernanza más que de tecnología: cuando el agente hace algo mal dentro de su sandbox, ¿quién lo detecta, con qué failsafe y con qué rollback? La infraestructura pone la jaula; el resto del trabajo sigue siendo tuyo.

**Fuentes:** [Gazewire](https://gazewire.com/technology-innovation/ai-and-automation/aws-introduces-nitro-sandboxes-for-agentic-ai-workloads) · [The New Stack](https://thenewstack.io/aws-nitro-sandboxes-agents/)
