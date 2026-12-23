---
title: "Fairwinds remedia 21 CVEs en su flota Kubernetes: 13 de un solo release de Envoy"
author: "Nauta Lab"
pubDatetime: 2026-12-23T13:00:00Z
slug: fairwinds-21-cves-kubernetes-envoy
featured: false
draft: false
tags:
  - Kubernetes
  - Seguridad
  - DevOps
description: "Fairwinds remedia 21 CVEs en su flota Kubernetes gestionada: 13 de un solo release de Envoy, más parches de http2shell y del CA eMudhra."
---

![Escudo de seguridad sobre engranajes y contenedores de Kubernetes, parcheando vulnerabilidades en capas](../../assets/images/2026-12-23-fairwinds-21-cves-kubernetes-envoy.jpg)

## Un octubre cargado de parches

Munib Ali, director de ingeniería SRE de **Fairwinds**, publicó en el blog de la **CNCF** un relato detallado de cómo su equipo gestionó una seguidilla de vulnerabilidades en la flota Kubernetes que administra para sus clientes. El saldo: **21 CVEs remediados**, y **17 de esos fixes alcanzaron más del 80% de los clústers**.

El trabajo no fue un solo componente: tocó capas distintas del stack —gateway, gestor de certificados, métricas y hasta los sistemas operativos de los nodos— y cada una con sus propias dependencias y ventanas de rollout.

## Un release de Envoy, 13 CVEs

El evento más grande fue un **release de seguridad de Envoy con 13 CVEs**, que cubrió más de la mitad de los fixes del período y se desplegó en **92% de la flota gestionada**. Entre los bugs corregidos:

- Un **use-after-free en HTTP/3**.
- **Request smuggling** a través de una conexión upstream compartida.
- Un **bypass de autorización RBAC** por parámetros de ruta añadidos.
- Crashes en HTTP/2 y HTTP/3, y manejo de direcciones IPv6 con scope.

A eso se sumó, por separado, el parche de **http2shell** (**CVE-2026-111497**), un out-of-bounds write en el decompresor **Brotli** que afecta a Envoy y otros paquetes HTTP, lo que obligó a actualizar **kgateway**.

## Confianza en certificados y lecciones

En paralelo coordinaron la actualización de confianza por el problema del **CA intermedio eMudhra**, que tocó desde imágenes de **Container-Optimized OS en GKE** hasta `cert-manager`, `metrics-server`, nodos **Bottlerocket** y **Ubuntu**.

La lección que deja el post es operativa más que técnica: las CVEs que cruzan varias capas no se parchan con un `helm upgrade`. Requieren mapear componentes afectados, probar fixes, seguir releases upstream y coordinar rollouts con ventanas distintas por entorno. Es el costo real de mantener una flota Kubernetes gestionada sana.

**Fuentes:** [CNCF Blog](https://www.cncf.io/blog/2026/12/23/remediating-cves-across-the-stack/)
