---
title: "PayPal reconstruyó Chargehound en una semana con un flujo multi-agente"
author: "Nauta Lab"
pubDatetime: 2026-12-31T21:00:00Z
slug: paypal-multi-agente-chargehound-una-semana
featured: false
draft: false
tags:
  - DevOps
  - IA
  - Arquitectura
  - Agentes
description: "PayPal reconstruyó Chargehound en una semana con un flujo multi-agente: 26 planes de implementación, paridad de comportamiento y despliegue gradual a producción."
---

![Múltiples agentes de código trabajando en paralelo para reconstruir una aplicación web](../../assets/images/2026-12-31-paypal-multi-agente-chargehound-una-semana.jpg)

PayPal usó un flujo coordinado de agentes de IA para reconstruir el front-end de Chargehound, su producto de disputas de cobros, y redujo una reescritura estimada en 18 meses a una versión de staging funcionando en una sola semana, con salida a producción tres meses después. Es un caso de estudio concreto de qué funciona (y qué no) cuando pones a varios agentes de código a trabajar en paralelo sobre un sistema real.

## La jugada: dividir para paralelizar

Chargehound es la app web que usan los comercios para manejar disputas: juntar evidencia, administrar plantillas de respuesta y seguir fondos. Su front-end —en palabras del equipo, "algo anticuado"— venía de una base de código de 2016 que usaba tres frameworks de UI distintos. Antes de tirar agentes al código, PayPal subió React de la 16 a la 18, estableció un sistema de diseño compartido, extrajo el styling a un design lab aparte y armó un roadmap de 26 planes de implementación para repartir entre los agentes.

Cuatro agentes de investigación compilaron el entendimiento de todas las features de la app, su estructura de código y los posibles puntos ciegos. Ese material se consolidó en un roadmap de ocho fases con 26 planes chicos, tamaño spec. En dos días ya estaban listos el tema, las páginas demo de componentes y el tooling de validación. Cada agente de código trabajó en una carpeta de feature aislada, lo que permitió desarrollar en paralelo, siguiendo un flujo estructurado: investigar, planificar, revisar el plan, implementar y testear. Para asegurar corrección, el equipo adoptó TypeScript, forzó linting y corrió tests por cada archivo.

## Paridad de comportamiento y despliegue gradual

El punto crítico era asegurar paridad de comportamiento con la versión vieja. Lo resolvieron con dos agentes de navegador que ejecutaban los mismos flujos en ambas versiones en simultáneo y comparaban resultados. De hecho, se estima que entre el 60 y el 70% del tiempo de los agentes se fue en validación, no en implementación. Un tercer agente —el de datos— nunca tocó la UI: era dueño de la capa de datos y sembraba y actualizaba los registros contra los que ambas sesiones comparaban, incluyendo los edge cases.

Para migrar sin romper nada, mantuvieron ambas versiones en línea y usaron un ExperienceGate para decidir cuál mostrar en cada ruta, con rollback por ruta individual. El despliegue fue por etapas: primero un cohorte chico de comercios y después el rollout completo. La lección que el equipo se lleva: los tests automatizados debieron haberse integrado como checks bloqueantes de CI antes de empezar a desarrollar, no después.

**Fuentes:** [InfoQ — Rebuilding PayPal's Chargehound in One Week](https://www.infoq.com/news/2026/12/paypal-multi-agent-workflow/) · [PayPal Developer Blog](https://developer.paypal.com/community/blog/Rebuilding-your-entire-product-in-a-week/)
