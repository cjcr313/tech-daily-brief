---
title: "Naver Cloud sufre brecha en su servicio Kubernetes del sector público"
author: "Nauta Lab"
pubDatetime: 2026-12-27T21:00:00Z
slug: naver-cloud-breach-kubernetes-sector-publico
featured: false
draft: false
tags:
  - Seguridad
  - Cloud
  - Kubernetes
description: "El proveedor coreano Naver Cloud confirmó una brecha en su servicio Kubernetes del sector público que expuso datos de administradores y afecta a unos 200 clientes."
---

![Un clúster de Kubernetes con un candado roto sobre los servidores de una nube coreana](../../assets/images/2026-12-27-naver-cloud-breach-kubernetes-sector-publico.jpg)

## Qué pasó

Naver Cloud, el brazo de nube del gigante coreano Naver, reconoció una brecha de seguridad en su **servicio Kubernetes orientado al sector público**. El incidente expuso **datos de administradores** del servicio, y la cifra de afectados escaló durante la semana hasta rondar los **200 clientes del sector público**.

La empresa confirmó que parte de la información de cuentas quedó comprometida y anunció que presentará una **denuncia penal contra el atacante**, además de reforzar sus medidas de seguridad. El primer reporte apareció el 25 de diciembre y el alcance fue creciendo a medida que Naver cerraba el recuento de instituciones afectadas.

## Por qué importa

Este no es el típico leak de una web corporativa: es la capa de **Kubernetes** que un proveedor opera para organismos públicos. Cuando se filtran credenciales de administrador de un clúster, el problema deja de ser "qué datos se expusieron" y pasa a ser "qué pudo hacer un atacante con ese nivel de control sobre cargas de trabajo gubernamentales".

Es el segundo golpe a un proveedor cloud coreano en el mes: a inicios de diciembre **NHN Cloud** reportó un incidente ligado al driver de GPU de NVIDIA. Y se suma a una ola más amplia de ciberataques en Asia-Pacífico que TechCrunch describió como un cierre de año en "alerta cibernética alta", con brechas reportadas en Japón, Singapur y Australia.

**Fuentes:** [Aju Press](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBORHFtWkZFaTR0Sl9WNHpMMXlIRHlMN2FibzhSdTRJVmljTENvRTR0S0tiaW0wbHE2ZzhQblQ2dHJ2Z2VMTThzMUdJSlZ2NlFuX0NhcDBGbzJuT2M?oc=5) · [Seoul Economic Daily](https://news.google.com/rss/articles/CBMinwFBVV95cUxPSVVSSm5Fdm45QUhiMU5JamlFV3FKNUJ5eUxLMDhESnVNSm5rcFdmWmlwb0w5TFFtRC1DS1FSdFJQMEdtY3d6dEF5cGUtY0tZSmloZDhLdEZUZ0trQ0ltOFp5cGlUS091dHVacTNNd0hzd1c2bDlCb1VHVmhxbjVSby1iNjY4VmhIaXZxT0t0WlNoRHVVTm8xRE9rUmZyNFU?oc=5) · [TechCrunch](https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/)
