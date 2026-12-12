---
title: "NemesIIS: el RCE crítico en IIS y ASP.NET que ya se explota de forma masiva"
author: "Nauta Lab"
pubDatetime: 2026-12-12T13:00:00Z
slug: nemesiis-iis-aspnet-rce-explotado
featured: false
draft: false
tags:
  - Seguridad
  - Microsoft
  - CVE
  - Windows
description: "Microsoft confirma explotación activa de NemesIIS (CVE-2026-142748), RCE sin autenticación en IIS y ASP.NET. Parche out-of-band y más de un millón de instancias expuestas."
---

![Servidor Windows con una fisura en el escudo de IIS y una ráfaga de solicitudes HTTP maliciosas rompiendo la defensa](../../assets/images/2026-12-12-nemesiis-iis-aspnet-rce-explotado.jpg)

## Qué pasó

Microsoft está lidiando con un combo de vulnerabilidades críticas en su stack web de Windows, encabezado por **NemesIIS** (CVE-2026-142748), una falla de **ejecución remota de código sin autenticación** en ASP.NET sobre .NET Framework alojado en IIS. Lo grave no es solo la severidad: es que **ya se está explotando de forma activa**, con proofs-of-concept públicos horas después de la divulgación.

Según Unit 42 (Palo Alto Networks), la explotación se detectó **dentro de las primeras horas** tras la publicación del parche, el 8 de diciembre. El ataque es brutalmente simple: un **GET HTTP manipulado** es suficiente para ejecutar código arbitrario en el servidor vulnerable.

## El alcance da para preocuparse

La superficie de exposición es enorme. En la semana previa al parche, Cortex Xpanse observó **más de 1,2 millones de instancias ASP.NET expuestas a internet**, distribuidas en unas 869.000 direcciones IP, corriendo versiones de .NET Framework afectadas. De esas, cerca de **1,1 millones (más del 90%) también eran Microsoft IIS**.

Las versiones afectadas por NemesIIS cubren .NET Framework 3.5, 4.6.2–4.7.2, 4.8 y 4.8.1, en Windows 10, Windows 11 y Windows Server 2016–2025.

## No es una sola falla: es un trío

Microsoft reveló tres vulnerabilidades relacionadas en el mismo ecosistema IIS/ASP.NET:

- **CVE-2026-142748 (NemesIIS):** RCE sin autenticación en ASP.NET/.NET Framework. Descubierta por Adam Kues, de Searchlight Cyber.
- **CVE-2026-145705 (IIS2Bleed):** lectura fuera de límites en el driver `http.sys`, que pega en workloads IIS/ASP.NET que usan HTTP/2 o HTTP/3.
- **CVE-2026-105519:** otra RCE sin autenticación en aplicaciones IIS con autenticación por Forms; fue la que motivó el **parche out-of-band del 10 de diciembre**.

Microsoft confirmó la explotación activa de CVE-2026-142748 y CVE-2026-105519.

## Qué hacer ahora

La recomendación no admite matices: **parchear de inmediato** las tres CVEs y, además, **rotar los `machineKey` de ASP.NET**. La rotación importa porque, si un atacante ya robó una machineKey, un parche solo no revierte el acceso: la clave sigue sirviendo para forjar tokens y ViewState.

Palo Alto Networks y Qualys coinciden en el trío de acciones: **parchear, reiniciar y cazar** indicadores de compromiso en los servidores expuestos.

**Fuentes:** [Unit 42 (Palo Alto Networks)](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/) · [Tenable](https://www.tenable.com/blog/cve-2026-142748-nemesiis-faq-remote-code-execution-in-microsoft-iis-asp-net-framework) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks/)
