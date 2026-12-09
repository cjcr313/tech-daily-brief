---
title: "Microsoft cierra 2026 con un Patch Tuesday récord: más de 1.500 CVEs y cuatro zero-days"
author: "Nauta Lab"
pubDatetime: 2026-12-09T18:00:00Z
slug: microsoft-patch-tuesday-diciembre-2026-record-cves
featured: false
draft: false
tags:
  - Seguridad
  - Microsoft
  - Windows
  - Azure
description: "Microsoft cerró 2026 con un Patch Tuesday histórico: más de 1.500 fallas corregidas y cuatro zero-days, dos explotadas activamente. Esto es lo que debes priorizar."
---

![Ilustración editorial de un calendario de diciembre con un parche gigante sellando un sistema Windows agrietado](../../assets/images/2026-12-09-microsoft-patch-tuesday-diciembre-2026-record-cves.jpg)

## Qué pasó

El último Patch Tuesday del año llegó con cifras de otro planeta. Este **9 de diciembre de 2026** Microsoft publicó su paquete mensual de actualizaciones corrigiendo **más de 1.500 vulnerabilidades** (BleepingComputer e Infosecurity hablan de 1.541, otros conteos se quedan en ~1.326 por diferencias de qué componentes incluyen). El número da igual: es **récord absoluto** para un mes de parches.

Lo que sí importa es el detalle fino: el paquete incluye **cuatro zero-days**, de los cuales **dos ya estaban siendo explotados activamente** en ataques antes del parche.

## Los zero-days a priorizar

- **Un zero-day de Exchange** que sigue **sin parche permanente**. Es el más incómodo: Microsoft entregó mitigaciones, pero el fix definitivo no está en este paquete.
- Zero-days de componentes de **Windows y Azure DevOps Server**, con elevación de privilegios entre las categorías marcadas como explotadas o divulgadas públicamente.

La recomendación de siempre, pero ahora con más urgencia: **parchea ya los servidores expuestos a internet** (Exchange, especialmente) y no dejes los equipos de escritorio para "la próxima semana".

## Qué significa para los equipos de infra y seguridad

Un Patch Tuesday de fin de año con este volumen obliga a dos cosas:

- **Planificar una ventana de mantenimiento extendida**, porque el reinicio y la validación post-parche toman más tiempo con tantos cambios.
- **Revisar la telemetría de EDR/SIEM** buscando actividad asociada a los zero-days explotados, sobre todo si tienes Exchange o Azure DevOps Server con exposición pública.

La pausa de fin de año es justo la ventana que los atacantes aprovechan. No la regales.

**Fuentes:** [BleepingComputer](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/) · [Infosecurity Magazine](https://www.infosecurity-magazine.com/news/microsoft-ends-year-patches-1541/) · [The Register](https://www.theregister.com/patches/2026/12/08/final-patch-tuesday-of-2026-puts-microsoft-on-the-naughty-list-with-1329-cves-2-zero-days/5315419/) · [SecurityWeek](https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/)