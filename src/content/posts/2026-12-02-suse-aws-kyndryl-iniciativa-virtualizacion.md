---
title: "SUSE, AWS y Kyndryl se alían para darle salida de emergencia a los que huyen de VMware"
author: "Nauta Lab"
pubDatetime: 2026-12-02T13:25:00Z
slug: suse-aws-kyndryl-iniciativa-virtualizacion
featured: false
draft: false
tags:
  - Infraestructura
  - Cloud
  - Open Source
  - VMware
description: "SUSE validó su virtualización open source sobre EC2 bare metal y sumó a Kyndryl como integrador global: otra ruta cloud-native para bajar la factura post-Broadcom."
---

![Ilustración editorial de tres plataformas industriales conectadas por un puente hacia una nube con racks de servidores bare metal](../../assets/images/suse-aws-kyndryl-iniciativa-virtualizacion.jpg)

El éxodo de VMware necesita rutas concretas, no solo ganas de irse. SUSE anunció una iniciativa de modernización de virtualización empresarial junto a AWS y Kyndryl, y el combo es interesante menos por la tecnología —que ya existía— y más por quién firma cada parte: el vendor open source, el hyperscaler y el integrador más grande del planeta poniéndose de acuerdo en cómo mover VMs sin quedarse pegado en el camino.

## La jugada de tres

La parte técnica: **SUSE Virtualisation quedó validada sobre instancias EC2 bare metal de AWS**, es decir, con acceso directo al hardware subyacente para correr el propio stack de virtualización dentro de la nube de Amazon. La propuesta reúne **máquinas virtuales y contenedores sobre una base cloud-native común**, con Kyndryl actuando como integrador global de sistemas: evaluación de dependencias, plan de migración, arquitectura híbrida y operación después del traslado.

La cita oficial de Matt Hardie, de partnerships de SUSE, resume el pitch: los clientes quieren "modernizar en sus propios términos, con una economía que permita invertir en innovación y una arquitectura que mantenga las opciones abiertas". Traducido del idioma corporativo: **bajar la factura de virtualización sin cerrar puertas**.

No es menor el detalle de que SUSE se autodefine como "la compañía de infraestructura abierta soberana". Para empresas con requisitos de soberanía de datos, la combinación de stack abierto sobre bare metal —con la opción de moverse entre on-premise y nube— es un argumento que VMware bajo Broadcom tiene cada vez más difícil de igualar.

## La economía detrás del anuncio

La motivación explícita de la iniciativa es "repensar la economía de la virtualización". Después de años de aumentos post-adquisición de Broadcom, hay una franja enorme de empresas con workloads de VM que no quieren (o no pueden) reescribir todo a contenedores, pero tampoco quieren seguir pagando el precio del lock-in.

El modelo bare metal en AWS permite algo intermedio: corres tu virtualización open source en infraestructura elástica, con licenciamiento distinto y control del stack completo. Y como SUSE Virtualisation habla el idioma cloud-native (Kubernetes debajo), las empresas pueden evolucionar workloads existentes mientras desarrollan los nuevos, sin un big bang migratorio de esos que se cuentan en post-mortems.

## Contexto: el tren ya venía corriendo

Este anuncio no cae en vacío. KubeVirt graduó en el CNCF hace poco, las migraciones masivas de vSphere a plataformas open source ya son historias de caso y no promesas, y Broadcom sigue apretando la tuerca comercial. Lo nuevo acá es el ensamblaje: **un vendor con producto validado, un hyperscaler dispuesto a ceder bare metal y un GSI con la capacidad de ejecutar la migración a escala global**. Kyndryl, como el mayor proveedor de servicios de infraestructura IT del mundo, es justamente el actor que las empresas conservadoras necesitan para atreverse.

Para los equipos de infraestructura evaluando rutas de salida, la matriz de decisión recién se hizo un poco más interesante: ahora existe una vía open source sobre AWS con soporte de migración incluido, y eso presiona a todo el mercado de alternativas a VMware hacia arriba en credibilidad.

**Fuentes:** [SUSE (GlobeNewswire)](https://www.globenewswire.com/news-release/2026/12/01/3412930/0/en/suse-announces-enterprise-virtualization-modernization-initiative-in-collaboration-with-aws-and-kyndryl.html) · [iTWire](https://itwire.com/guest-articles/company-news/suse-announces-enterprise-virtualisation-modernisation-initiative-in-collaboration-with-aws-and-kyndryl) · [CIOL](https://www.ciol.com/news/suse-aws-kyndryl-enterprise-virtualization-modernization-12858164)
