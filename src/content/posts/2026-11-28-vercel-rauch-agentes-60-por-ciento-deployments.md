---
title: "El CEO de Vercel: 'mi cliente principal ya es un agente, no un ser humano'"
author: "Nauta Lab"
pubDatetime: 2026-11-28T21:40:00Z
slug: vercel-rauch-agentes-60-por-ciento-deployments
featured: false
draft: false
tags:
  - DevOps
  - IA
  - Open Source
description: "Los agentes IA pasaron del 3% al 60% de los deployments en Vercel durante 2026 y entre el 50 y 60% del tráfico de internet ya es máquina a máquina, según Guillermo Rauch."
---

![Ilustración editorial de un datacenter abstracto donde robots y humanos comparten una línea de despliegue hacia la nube, con gráficos de tráfico de red de fondo](../../assets/images/placeholder.jpg)

Guillermo Rauch, CEO de Vercel, puso esta semana dos números que duelen si aún piensas que la IA es un accesorio del flujo de trabajo de tu equipo. A inicio de 2026, el 3% del código que se desplegaba en su plataforma lo hacía un agente IA. A fines de noviembre: **60%** y subiendo. Su frase, sin anestesia: "hoy mi cliente principal es un agente más que un ser humano". Y agrega el segundo dato, tomado de los datos de red de Vercel: entre el 50 y el 60% del tráfico de internet ya es **máquina a máquina**. Los robots usan más la web que las personas.

## El que despacha ya no es el que codeaba

Para Rauch, los desarrolladores fueron "el pajarito del minero" de esta transición: primeros en adoptar, cero tolerancia a la lentitud, y primera profesión en intentar automatizarse a sí misma. El argumento de fondo es arquitectural: el cerebro que escribe código en un agente de coding es el mismo que ordena un burrito en DoorDash vía un agente de consumo. Una vez que esa inteligencia es commodity, lo que compite es la infraestructura alrededor: concurrencia, preservación de estado, recuperación.

De ahí el otro foco de la conversación: el Workflow SDK 5.8 de Vercel, cuyo benchmark (vía The New Stack) muestra caídas fuertes en el overhead por paso y en workloads paralelos **sin cambiar ni el modelo ni los prompts**. La ganancia no vino de modelos más listos sino del harness: ejecución especulativa (que exige pasos idempotentes), reintentos controlables y la separación de orquestación vs cómputo. El propio harness de coding de Rauch, `fx`, soporta decenas de features y cabe en 6 MB. OpenAI y Render van por separaciones similares.

## eve: agentes open source estilo filesystem-first

El timing no es casual: Vercel también soltó **eve**, un framework open source para agentes durables con filosofía filesystem-first. En vez de esconderte la estructura detrás de abstracciones, eve pone todo en lugares convencionales: `agent/instructions.md` para el system prompt, `agent/tools/` para funciones tipadas, `agent/skills/` para procedimientos bajo demanda, `agent/channels/` para Slack, Discord o web chat, y `agent/schedules/` para crons recurrentes. Un `npx eve@latest init` te deja un agente corriendo en segundos y la documentación completa viaja dentro del paquete, pensada para que los propios coding agents la lean desde `node_modules`.

No todo es arcoíris: la misma entrevista recuerda que el sandbox escape challenge interno de Vercel terminó descubriendo una vulnerabilidad de Linux que afecta a casi todos los proveedores de infraestructura del planeta, y el resumen de Rauch sobre seguridad es tan breve como sombrío: "todo lo que se pueda hackear será hackeado". Para equipos DevOps, la lectura práctica es doble: tus pipelines ya despachan agentes (aunque no lo sepas) y tu infraestructura es consumida por máquinas. La boleta, el monitoreo y la gobernanza de acceso tienen que adaptarse a ese cliente que nunca duerme.

**Fuentes:** [The New Stack](https://thenewstack.io/vercel-workflow-sdk-harness/) · [BigGo Finance](https://finance.biggo.com/news/693c1d207431ea79) · [GitHub: vercel/eve](https://github.com/vercel/eve) · [DevOpsChat](https://www.devopschat.co/articles/vercels-ceo-thinks-the-next-big-ai-speedup-wont-come-from-smarter-models)
