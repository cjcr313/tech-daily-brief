---
title: "Uber automatiza las pruebas de failover en producción con Muttloader"
author: "Nauta Lab"
pubDatetime: 2026-12-28T13:00:00Z
slug: uber-muttloader-failover-produccion
featured: false
draft: false
tags:
  - DevOps
  - Observabilidad
  - Resiliencia
description: "Uber automatiza el failover testing en producción con Muttloader, su plataforma que concentra tráfico real para validar resiliencia y ya le ahorra millones en cómputo."
---

![Un balanceador de carga redirigiendo tráfico brillante entre regiones de un sistema distribuido](../../assets/images/2026-12-28-uber-muttloader-failover-produccion.jpg)

## El problema de fondo

Un servicio puede verse sano en condiciones normales y reventar apenas el tráfico se concentra sobre la infraestructura que queda de pie. Uber lo aprendió a la mala en octubre de 2020, cuando un clúster de base de datos que rastreaba los pedidos de Uber Eats falló en una región: al redirigir el tráfico a otra, la infraestructura restante no aguantó la demanda extra y la propia mitigación provocó una segunda caída, dejando cerca de la mitad de los pedidos sin asignar por horas.

El incidente dejó en evidencia lo frágil que era su failover testing tradicional. Los drills de producción a nivel empresa eran caros de coordinar, riesgosos y no siempre se podían correr en horario punta. Y un solo servicio subdimensionado bastaba para echar abajo el ejercicio completo. Los ambientes de staging, por su parte, no lograban reproducir los patrones de tráfico, dependencias y cachés reales de miles de servicios en evolución constante.

## Cómo funciona Muttloader

La respuesta fue **Muttloader**, una plataforma interna que automatiza un proceso que antes hacían ingenieros a mano. Usa **Muttley**, el service mesh de Uber, para redirigir peticiones reales lejos de un grupo de instancias y concentrar el tráfico sobre las que quedan, recreando las condiciones de un failover real.

Tiene dos piezas principales: un *traffic shifter* y un *health monitor*. Un controlador **PID** (proporcional-integral-derivativo) ajusta progresivamente la distribución del tráfico hasta alcanzar un objetivo de carga definido —típicamente por uso de CPU— y lo sostiene un tiempo para exponer problemas que solo aparecen bajo presión sostenida.

La seguridad está en el centro del diseño. Antes de cada prueba, un validador de elegibilidad revisa que el servicio tenga capacidad suficiente, tráfico estable, topología adecuada y escalado predecible. Durante la ejecución, el monitor de salud vigila cientos de señales: CPU, memoria, latencia de colas, tiempos de respuesta y alertas específicas. Si aparece degradación inesperada, la prueba se corta sola.

## Resultados y aprendizajes

Los números hablan por sí solos: Muttloader ha ejecutado **decenas de miles de pruebas de carga en producción en cinco años**, hoy corre unas **2.000 pruebas mensuales sobre casi 500 servicios** y no requiere supervisión humana continua.

El valor no es solo preventivo. A fines de 2025 detectó **39 servicios críticos** que no habrían soportado la demanda de failover prevista para las fiestas, y los servicios cubiertos por Muttloader no sufrieron problemas de sobrecarga durante una caída mayor en 2026. Además, los resultados alimentan su sistema de autoscaling centralizado: Uber atribuye **decenas de millones de dólares en ahorro de cómputo** a estas iniciativas, que devolvieron más de **125.000 núcleos de CPU** desde 2025.

Es la misma lógica que impulsa la ingeniería del caos de Netflix o el fault injection de AWS, pero con un enfoque más dirigido: en vez de romper cosas al azar, se concentra el tráfico de forma controlada y con frenos automáticos.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/uber-failover-testing/) · [Uber Engineering](https://www.uber.com/us/en/blog/validating-production-failovers/)
