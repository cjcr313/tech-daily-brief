---
title: "El failover que nunca ejercitas va a fallar justo cuando lo necesites"
author: "Nauta Lab"
pubDatetime: 2026-11-29T21:45:00Z
slug: failover-ejecutalo-seguido-sre
featured: false
draft: false
tags:
  - Infraestructura
  - DevOps
  - SRE
description: "Ben Cane revive la vieja lección SRE: un failover que no se ejercita seguido es una ilusión — conexiones muertas, capacidad insuficiente y health checks que no prueban nada real."
---

![Ilustración editorial de dos rutas paralelas de red en un datacenter, con un conmutador de tráfico enviando el flujo por la ruta activa mientras la ruta de respaldo permanece apagada y cubierta de polvo](../../assets/images/failover-ejecutalo-seguido-sre.jpg)

Hay un viejo dicho de backups que aplica perfecto: *"tus backups son tan buenos como la última vez que los restauraste"*. Este fin de semana, un artículo de **Ben Cane** (ex-Datadog, voz clásica del mundo SRE) lo trasladó al failover y se llenó de discusión en Hacker News: **si no usas tu failover con frecuencia, no sabes si funciona**. Spoiler: probablemente no funciona.

## Warm standby: verde en el dashboard, podrido por dentro

El escenario trampa: tienes un ambiente de respaldo corriendo, health checks en verde, todo "listo para tráfico". Cane desarma la ilusión pieza por pieza:

- **Conexiones persistentes que envejecen mal**: si la app levanta conexiones a bases de datos y cachés sin timeouts de inactividad o lifetime máximo, esas conexiones se pudren en silencio durante meses. El día del failover, el primer error real aparece frente al incidente.
- **Dependencias que cambian sin avisarte**: reglas de firewall modificadas, credenciales vencidas, certificados rotados. El ambiente standby no participa del tráfico, así que nadie nota hasta que toca trabajar.
- **Health checks que no prueban nada**: si el check no ejercita las mismas dependencias, rutas de red y credenciales que el tráfico real, está midiendo que el proceso está vivo — no que el sistema sirve.

## Active-active tampoco es vacuna

La respuesta fácil es "entonces corro active-active y listo". Cane le baja el pulgar con un matiz que muchos descubren en plena caída: cuando distribuyes tráfico entre dos o más ambientes, cada uno maneja su parte sin problema. Pero **en un failover, el ambiente sobreviviente debe tragarse el volumen completo** — y eso nadie lo validó. Equipos con tres ambientes que caen a dos suelen pasar de pánico a pánico total cuando toca correr en uno solo.

## El remedio: failover como parte de las operaciones

La propuesta concreta del artículo es usar los **deploys como excusa para ejercitar el failover**: mueve el tráfico fuera de un ambiente, despliega y valida ahí, y devuélvelo. Acabas de hacer un failover planeado, gratis, con cada release. El resto es disciplina conocida: game days, inyección de fallas a escala humana, y métricas que midan el failover real (tiempo de conmutación, errores durante el switch) y no solo el uptime de cada pieza.

La conclusión operativa es incómoda pero simple: la resiliencia no se compra con arquitectura, se mantiene con uso. Un plan de failover documentado que nunca se ejecutó es ficción bien diagramada — y las cañas siempre llegan para corroborarlo.

**Fuentes:** [Ben Cane](https://bencane.com/posts/2026-11-25-failover-often/) · [Discusión en Hacker News](https://news.ycombinator.com/item?id=50689816)
