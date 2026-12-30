---
title: "Kubernetes v1.38 acelera el kube-apiserver: 2.7× más escrituras recortando asignaciones"
author: "Nauta Lab"
pubDatetime: 2026-12-30T12:30:00Z
slug: kubernetes-v1-38-api-server-write-throughput
featured: false
draft: false
tags:
  - Kubernetes
  - Cloud
  - Escalabilidad
description: "Kubernetes v1.38 recorta hasta 73% las asignaciones de memoria del kube-apiserver y sube el techo de escritura de Pods 2.7×, de 1.800 a 4.800 QPS, sin tocar etcd."
---

![Ilustración editorial del kube-apiserver de Kubernetes procesando una ráfaga de escrituras hacia etcd en un clúster a gran escala](../../assets/images/2026-12-30-kubernetes-v1-38-api-server-write-throughput.jpg)

Durante años, cuando un clúster grande de Kubernetes se ponía lento, el culpable de siempre era **etcd**. Pero ese chivo expiatorio ya no corre: desde que el proyecto dejó de pedir lecturas masivas sin paginar a etcd, el cuello de botella real quedó a la vista y es otro. Es el propio **kube-apiserver**, que se topa con un muro duro del garbage collector de Go.

## El problema: cada parche chico cuesta megabytes

Actualizar un objeto en Kubernetes obliga a decodificar, convertir, fusionar, validar y re-codificar el objeto completo. El resultado: una actualización puede asignar hasta **150× más bytes** que el tamaño original del objeto. Un simple cambio en el estado de un Pod puede empujar al kube-apiserver a mover megabytes de memoria.

El runtime de Go tiene un techo duro de asignaciones sostenidas, entre 6 y 8 GB/s. Al llegar ahí, la contención del sweep del garbage collector se come la CPU. Subir `GOGC` solo compra algo de margen a costa de heaps gigantes, y sumar réplicas del apiserver solo posterga el límite, porque cada réplica igual debe mirar etcd, decodificar cada escritura y duplicar el caché en memoria.

Peor aún: al pegarse al techo, el apiserver cae en rutas de recuperación que asignan *todavía más* memoria, cortando el throughput a la mitad justo en el peor momento. Una degradación "pegajosa" de la que solo se sale bajando el tráfico 2× o 3×.

## La apuesta de v1.38: recortar asignaciones, no sumar hierro

Kubernetes v1.38 arranca un empujón comunitario (SIG API Machinery + SIG Scalability, bajo [KEP-6404](https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/6404-apiserver-write-throughput)) para medir y recortar asignaciones en cada ruta de request. Los números:

- **−30%** de bytes asignados por request en general.
- **−40%** en `update` y `patch`.
- **−73%** en `watch`.
- Techo de escritura de Pods **2.7×**: de 1.800 a **4.800 QPS**, sin tocar etcd.
- **−54%** de CPU del apiserver a 1.000 QPS.

Eso destrabó además los próximos hitos de escala: los tests de 5.000 nodos ahora empujan **4,5 GB** de recursos de Pods en v1.38, el triple del 1,5 GB de v1.37.

Entre las mejoras concretas destacan la reducción de asignaciones en `watch` (que deja a **KEP-3157** graduarse a GA), el **interning de strings** para `managedFields` (ahorra hasta 30% en watches por Protobuf) y una optimización de **Server-Side Apply** que evita conversiones innecesarias.

La moraleja es de manual para quien opera clústeres grandes: en la escala real, el QPS pico importa menos que el comportamiento predecible. Y a veces la respuesta no es más metal, sino menos basura para el GC.

**Fuentes:** [Kubernetes Blog](https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/) · [KEP-6404](https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/6404-apiserver-write-throughput)
