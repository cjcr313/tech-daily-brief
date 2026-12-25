---
title: "Grafana corrige RCE crítica en SQL Expressions (CVE-2026-142621)"
author: "Nauta Lab"
pubDatetime: 2026-12-25T21:00:00Z
slug: grafana-rce-sql-expressions-cve-2026-142621
featured: false
draft: false
tags:
  - Seguridad
  - Observabilidad
  - Open Source
description: "Grafana corrige CVE-2026-142621, RCE crítica (CVSS 9.2) en SQL Expressions que un usuario Viewer o un visitante anónimo puede gatillar. Actualiza ya a las versiones parcheadas del 22 de diciembre."
---

![Panel de Grafana con alerta de seguridad crítica y consulta SQL](../../assets/images/2026-12-25-grafana-rce-sql-expressions.jpg)

## Qué pasó

Grafana Labs publicó el 22 de diciembre un release de seguridad que corrige una vulnerabilidad crítica en su feature de **SQL Expressions**, catalogada como **CVE-2026-142621** con CVSS 9.2. Se trata de una condición de carrera que corrompe la memoria del servidor y puede terminar en **ejecución remota de código (RCE)**.

Lo feo es quién puede gatillarla: basta un usuario con rol **Viewer** —o un visitante anónimo, si la instancia tiene activado el acceso anónimo con rol Viewer— para mandar una expresión SQL con un CTE recursivo en una query agrupada y tumbar el servidor, o correr código como el proceso de Grafana.

## Por qué importa

Desde la versión **13.1.0**, SQL Expressions viene **habilitado por defecto**, así que la mayoría de las instancias recientes quedan expuestas tal como se instalaron. Las versiones anteriores solo son vulnerables si alguien activó el feature toggle `sqlExpressions`.

El detalle no menor: la reportó **OpenAI** a Grafana, y el release del 22 de diciembre trae en total **nueve CVEs** (el resto de severidad media y alta, incluyendo un XSS en Explore y un bypass de rutas de provisioning).

## Cómo parchar

Actualiza a la versión corregida de tu rama:

- **13.4.x → 13.4.1**
- **13.3.x → 13.3.4**
- **13.2.x → 13.2.9**
- **13.1.x → 13.1.13**
- **13.0.x → 13.0.16**
- **12.4.x → 12.4.18**

Si no puedes actualizar ya, la mitigación es desactivar el feature toggle `sqlExpressions`. Al cierre de esta nota no hay explotación reportada ni PoC público, y ninguna de estas CVEs está en el catálogo KEV de CISA, pero con CVSS 9.2 no vale la pena jugar a la ruleta.

**Fuentes:** [Grafana Labs Advisory](https://grafana.com/security/security-advisories/cve-2026-142621/) · [The Hacker News](https://thehackernews.com/2026/12/grafana-patches-critical-sql.html) · [ComputingForGeeks](https://computingforgeeks.com/grafana-cve-2026-142621/)
