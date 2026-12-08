---
title: "Breach en el datacenter nacional de IA de Corea del Sur: un driver NVIDIA sin parchear dejó a un atacante llegar al hypervisor"
author: "Nauta Lab"
pubDatetime: 2026-12-08T21:00:00Z
slug: nhn-cloud-breach-nvidia-gpu-driver
featured: false
draft: false
tags:
  - Seguridad
  - Infraestructura
  - IA
  - Kubernetes
description: "NHN Cloud confirmó que un atacante explotó una vulnerabilidad en drivers NVIDIA para entrar al hypervisor del datacenter nacional de IA en Gwangju, Corea del Sur, e instalar malware."
---

![Ilustración de un rack de GPU protegido por una barrera de seguridad agrietada y roja, con fragmentos de código filtrándose](../../assets/images/2026-12-08-nhn-cloud-breach-nvidia-gpu-driver.jpg)

Otro item para la lista de pendientes pre-fiestas: **actualizar los drivers de NVIDIA**. Un driver vulnerable de GPU fue justamente la puerta que un atacante usó para meterse al **datacenter nacional de IA de Corea del Sur**, operado por **NHN Cloud** en la región de Gwangju. La empresa confirmó el incidente este domingo: desconocidos accedieron a sus sistemas, **instalaron malware y comprometieron un hypervisor**, al punto de que las VMs de los clientes empezaron a mandar tráfico hacia internet abierto sin motivo aparente.

## Qué pasó exactamente

Según el reporte de NHN Cloud, el atacante explotó una vulnerabilidad en **"algunos drivers de GPU de Nvidia"** para entrar a un **contenedor** en la región de Gwangju y, desde ahí, escalar hasta el **hypervisor**. Lo delicado del salto: una vez en el hypervisor, tienes visibilidad y control sobre las máquinas virtuales de los clientes que corren encima.

El ataque habría comenzado **temprano el 29 de noviembre**, y la empresa todavía está reconstruyendo los detalles. Entre las medidas ya tomadas: **borrar credenciales filtradas** y **apagar/aislar nodos** que estaban siendo usados como "puntos de retransmisión" del ataque. La compañía advirtió a los clientes que si sus recursos cloud se comunican con las IPs **84.32.70.155** o **66.165.226.43**, están en problemas.

## Por qué importa

El datacenter de Gwangju no es un hosting cualquiera: es la **apuesta soberana de Corea del Sur** para entrenar modelos con contenido local y ofrecer una alternativa a los modelos extranjeros. Que un driver de GPU sin parchear haya abierto la puerta a su infraestructura es un golpe simbólico —y de confianza— para un país que se ha vuelto intolerante con los incidentes de seguridad.

Lo técnico, sin embargo, es lo más replicable: **drivers de GPU desactualizados son un vector cada vez más común en entornos cloud y Kubernetes**, donde las cargas de IA empujan GPUs a producción a un ritmo que el parcheo no siempre acompaña. NHN Cloud reconoció que **no había actualizado drivers que ya se sabían inseguros**.

La moraleja corta: si tu clúster corre con GPUs de NVIDIA, revisa hoy mismo las versiones de driver. Un CVE viejo en el driver equivocado puede ser el ticket de entrada a tu hypervisor.

**Fuentes:** [The Register](https://www.theregister.com/security/2026/12/08/koreas-national-ai-datacenter-cracked-through-an-insecure-nvidia-driver/5315179) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-nvidia-driver-flaws-in-nhn-cloud-hypervisor-breach/) · [TechRadar](https://www.techradar.com/pro/security/nhn-cloud-hit-with-malware-through-a-vulnerability-in-nvidia-gpu-software-but-korean-cloud-provider-says-no-data-stolen)
