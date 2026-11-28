---
title: "Cloudflare sufrió su propio Black Friday: dashboard y API caídos por más de dos horas"
author: "Nauta Lab"
pubDatetime: 2026-11-28T21:00:00Z
slug: cloudflare-control-plane-caida-black-friday
featured: false
draft: false
tags:
  - Cloud
  - Cloudflare
  - Outage
description: "Cloudflare sufrió su propia caída de Black Friday: su dashboard y API estuvieron más de dos horas en problemas mientras el CDN siguió sirviendo tráfico. La lección del control plane."
---

![Ilustración editorial de un panel de control de red caído en plena semana de compras, con centros de datos activos al fondo](../../assets/images/placeholder.jpg)

La semana más sensible del año para el e-commerce y justo ahí le pasó lo que nadie quiere: el jueves de Acción de Gracias, mientras medio mundo preparaba su estrategia de Cyber Monday, el dashboard y la API de Cloudflare se fueron del aire por más de dos horas. Los sitios siguieron arriba, sí. Pero las herramientas para operarlos, no.

## Qué pasó exactamente

Según el registro de estado de la compañía, el incidente abrió a las 16:03 hora del Reino Unido y cerró a las 18:17, o sea 2 horas y 14 minutos. La mitigación llegó relativamente rápido (16:39), pero el incidente quedó abierto casi dos horas más mientras monitoreaban. Durante la ventana, los usuarios reportaron mensajes tipo "Unable to authenticate request" y "Page not found" al intentar entrar al panel, y las llamadas a la API devolvían el error 10001 con 503 y 504. Los despliegues a Workers, Pages y D1 quedaron interrumpidos.

Lo importante para no caer en el titular catastrofista: el CDN y las funciones de seguridad del edge **no se vieron afectados**. El contenido cacheado se siguió sirviendo y las reglas de firewall siguieron corriendo. Lo que falló fue el control plane, la capa con la que administras todo eso.

## No es la primera vez

Este patrón ya se había visto. El 12 de septiembre de 2025 el dashboard y sus APIs relacionadas estuvieron total o parcialmente indisponibles por problemas que afectaban justamente el manejo de solicitudes a la API. Y en noviembre de 2023, un corte de energía en un datacenter de Hillsboro, Oregon, dejó el control plane y la analítica coja durante días. A la fecha del viernes, Cloudflare no había publicado causa raíz en su página de estado ni post-mortem en el blog, así que la causa de esta versión sigue siendo un misterio.

## La lección para Cyber Monday

Un control plane caído en peak week significa algo muy concreto: no puedes editar registros DNS, no puedes activar el modo Under Attack, no puedes hacer rollback de un Worker mal desplegado. O sea, justo las cosas que necesitas cuando algo se quema.

Un par de cosas que conviene tener claras antes del lunes:

- **Wrangler no es un plan B**: si el dashboard falla por la misma causa subyacente, el CLI probablemente también lo haga. No asumas que la segunda vía funciona cuando la primera no.
- **No cambies credenciales en pánico**: el error "Unable to authenticate request" también aparece con API keys vencidas o tokens mal configurados. Rotar llaves en plena incidencia puede dejarte con dos problemas en vez de uno.
- **El DNS es tu punto más duro de mover**: mover zonas a otro registrador puede tomar hasta 24 horas, y el setup parcial (CNAME) que permite mantener el DNS principal afuera está reservado a planes Business y Enterprise.

La moraleja no es "Cloudflare malo". Es que el panel de administración de tu proveedor crítico también es infraestructura, y en la semana más importante del año conviene haber pensado qué harías si ese panel deja de responder. Antes del lunes todavía estás a tiempo.

**Fuentes:** [Startup Fortune](https://startupfortune.com/cloudflares-thanksgiving-incident-hit-its-dashboard-and-api-not-its-cdn/) · [Cloudflare Status](https://www.cloudflarestatus.com/)
