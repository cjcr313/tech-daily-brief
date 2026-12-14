---
title: "Azure se cayó en 58 de 64 regiones: un crash del agente de storage tumbó la nube"
author: "Nauta Lab"
pubDatetime: 2026-12-14T13:00:00Z
slug: azure-storage-outage-global
featured: false
draft: false
tags:
  - Cloud
  - Microsoft
  - Azure
  - Outage
description: "Un fallo del Host Agent (RDAgent) derribó Azure Storage el 13 de diciembre: 58 de 64 regiones (90%) con VMs, SQL, Cosmos DB y Key Vault caídos por más de 9 horas."
---

![Mapa de regiones de nube con nodos cayendo en cadena durante una caída global de almacenamiento](../../assets/images/2026-12-14-azure-storage-outage-global.jpg)

## Qué pasó

El domingo **13 de diciembre a las 17:30 UTC**, Azure Storage se cayó a nivel global (incidente **YG6T-SK8**). En cuestión de minutos, **58 de las 64 regiones públicas de Microsoft** (90,6%) encendieron alarmas a la vez, desde las Américas hasta Asia-Pacífico. Azure Government y Azure China (21Vianet) quedaron al margen.

El golpe fue directo al **data plane del almacenamiento** y se esparció por al menos 11 servicios núcleo: **Virtual Machines, Azure SQL Database, Cosmos DB, Key Vault, Container Registry y Service Bus**, entre otros. A las 9 horas del incidente, Microsoft seguía en plena recuperación: para las 00:50 UTC ya había levantado cerca del 50% de las VMs, pero varios stamps de storage todavía necesitaban recuperación manual.

## La causa y el efecto en cadena

El sospechoso es el **Host Agent (RDAgent)**, el agente que administra los servidores que sostienen Azure Storage: **terminó o no logró arrancar**, y empujó a los hosts afectados a un estado inconsistente. Nada de falla de hardware ni ataque externo, por ahora es una falla de software en un componente crítico.

El efecto dominó fue brutal y se vio en los status pages de medio ecosistema:

- **Azure DevOps** degradó Artifacts en sus 8 geografías, con un log que no se anduvo con rodeos: "hay una caída global de Storage afectando a muchos servicios de Azure".
- **Snowflake** abrió incidente por degradación en 18 regiones de Azure; **MongoDB Atlas** reportó clusters inalcanzables y loops de reinicio.
- **JFrog** cayó en US East; **Blackbaud, ServiceTitan y otros** avisaron impacto.
- La advisory M365 **MO1590653** mostró que el golpe alcanzó a **Fabric/Power BI, Intune, Viva Engage y parte de SharePoint y OneDrive**.

La aerolínea india **IndiGo** confirmó fallas intermitentes en sus sistemas. Y el timing fue pésimo: la caída arrancó a las 12:30 PM hora de la costa este de EE.UU. y se comió el arranque del lunes en Asia-Pacífico. Otro recordatorio de que la concentración en un solo proveedor de storage es un punto único de falla gigante.

### Update: 2026-12-14

Ya entrado el lunes 14, el saldo siguió escalando en cifras: medios como Digital Trends reportan que la caída alcanzó **seis continentes** y provocó la **cancelación o reprogramación de más de 250 vuelos** por las disrupciones en sistemas de aerolíneas y reservas. Microsoft reiteró que **no fue un ciberataque** —consistente con la causa de software en el agente de storage ya reportada—, pero el dato de vuelos deja en claro cuánto de la operación real (no solo la nube) dependía de Azure Storage.

**Fuentes:** [Vonng — Microsoft Azure Global Outage](https://blog.vonng.com/en/cloud/azure-failure/) · [FourWeekMBA — Azure outage passes 9 hours](https://fourweekmba.com/ai-azure-outage-passes-9-hours-longer-than-googles-2025-crash/) · [Azure Status](https://azure.status.microsoft/en-us/status)
