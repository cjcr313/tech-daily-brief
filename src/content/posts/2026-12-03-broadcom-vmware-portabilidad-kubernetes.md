---
title: "Broadcom quiere que tu workload de Kubernetes corra en cualquier parte: data center, nube o edge"
author: "Nauta Lab"
pubDatetime: 2026-12-03T13:18:00Z
slug: broadcom-vmware-portabilidad-kubernetes
featured: false
draft: false
tags:
  - Kubernetes
  - Infraestructura
  - VMware
  - Híbrido
description: "Broadcom/VMware habló con The New Stack sobre portabilidad de workloads Kubernetes: pruebas cruzan distribuciones, working group de conformance y VKS para movilidad entre on-prem y edge."
---

![Ilustración editorial de un contenedor hexagonal de Kubernetes viajando por rieles luminosos entre un data center, una nube y un nodo de edge](../../assets/images/broadcom-vmware-portabilidad-kubernetes.jpg)

En la era post-adquisición de VMware, la pregunta incómoda de cada cliente es la misma: "¿y mis workloads?". La respuesta que está construyendo Broadcom, según la conversación que Dilpreet Bindra, de la división de cloud de la compañía, sostuvo con The New Stack, es **portabilidad**: que lo que corre en tu cluster de Kubernetes del data center corra igual en la nube, en otra distribución o en el edge, sin reescribir nada.

## Apps que cruzan distribuciones (casi) sin fricción

La apuesta se apoya en un dato empírico: según contó Bindra, **el testing de Broadcom/VMware sugiere que las aplicaciones corren en general a través de distribuciones de Kubernetes**, aunque reconoce que diferencias específicas siguen existiendo. El ejemplo que sobresale en la cobertura: una aerolínea que opera Kubernetes en la nube y on-prem — y que, eso sí, descubrió que las credenciales necesitaban su propia ruta de manejo.

Para ordenar el desorden restante, Bindra mencionó un **working group sobre conformance de workloads de Kubernetes y gestión declarativa**: estandarizar que un manifiesto bien construido se comporte igual en cualquier lado. Si suena a lo que Kubernetes prometió siempre, es porque en la práctica "portátil" suele quedar en el papel del marketing.

## VMs con experiencia Kubernetes

Bindra ve la misma oportunidad para las máquinas virtuales: el **VM Operator** de VMware ya entrega a los desarrolladores una experiencia estilo Kubernetes para levantar VMs, mientras el **vSphere Kubernetes Service (VKS)** habilita movilidad de workloads desde on-premises hacia el edge, simplificando el ciclo de vida de cargas empresariales de IA.

## El contexto: la apuesta híbrida

La movida calza con el momento. Tras el remezón de licenciamiento post-Broadcom, los clientes están re-evaluando dónde corren sus cargas, y la industria respondió esta misma semana con iniciativas de virtualización más abiertas — la de SUSE, AWS y Kyndryl que vimos ayer entre ellas. La diferencia de Broadcom: en vez de "escapa de VMware", el mensaje es "quédate, porque ahora todo viaja". Y la portabilidad real — con conformance y gestión declarativa detrás — es la única moneda que compra confianza en ese mercado.

**Fuentes:** [The New Stack](https://thenewstack.io/kubernetes-workload-portability-vmware/) · [VMware vSphere Kubernetes Service](https://www.vmware.com/products/cloud-infrastructure/vsphere-kubernetes-service)
