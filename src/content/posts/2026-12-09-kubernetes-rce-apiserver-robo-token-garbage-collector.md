---
title: "Kubernetes parchea dos fallas de severidad alta: RCE en kube-apiserver y robo del token del garbage collector"
author: "Nauta Lab"
pubDatetime: 2026-12-09T13:00:00Z
slug: kubernetes-rce-apiserver-robo-token-garbage-collector
featured: false
draft: false
tags:
  - Seguridad
  - Kubernetes
  - DevOps
description: "Kubernetes parchea dos fallas de severidad alta: RCE en kube-apiserver (CVE-2026-124275) y robo del token del garbage collector (CVE-2026-126533). Actualiza ya."
---

![Ilustración editorial de un panel de control de Kubernetes con una grieta en el núcleo y un candado abierto, señalando dos vulnerabilidades de alta severidad](../../assets/images/2026-12-09-kubernetes-rce-apiserver-robo-token-garbage-collector.jpg)

## Qué pasó

El 8 de diciembre Kubernetes publicó dos vulnerabilidades de severidad alta que tocan el corazón del clúster: el **kube-apiserver** y el **kube-controller-manager**. Son dos fallas distintas, pero las dos terminan en el mismo lugar incómodo: un atacante con credenciales dentro del clúster puede escalar hasta tener control total.

La buena noticia es que los parches ya están listos y, al cierre de esta nota, **no hay explotación en la naturaleza ni exploit público**. La mala: los rangos afectados son amplios, porque el código vulnerable lleva años ahí.

## CVE-2026-126533: el token del garbage collector en bandeja

Esta es la más seria (CVSS **8.8**) y pega en el **kube-controller-manager** y en el cliente de metadata de `k8s.io/client-go`. El truco es elegante: un usuario que pueda crear objetos y manejar Pods, Services o Nodes arma un `ownerReferences` con un nombre **malicioso**.

Como el garbage collector resuelve ese nombre sin validar los segmentos del path, la búsqueda se redirige a un **subrecurso proxy**. Resultado: el controlador manda su propio service account token a un destino controlado por el atacante. Y con ese token se puede leer, editar y borrar cualquier recurso del clúster, incluidos los **Secrets de todos los namespaces**.

El detalle que asusta: los clústeres por defecto de kubeadm quedan expuestos cuando corre `--use-service-account-credentials=true`.

## CVE-2026-124275: RCE por una data race en el apiserver

La segunda (CVSS **8.0**) es una condición de carrera en `client-go/util/jsonpath`. El disparador es un CRD cuya columna de impresión usa la keyword **`range`** en `additionalPrinterColumns[].jsonPath`.

Cuando varias lecturas en formato Table golpean ese CRD al mismo tiempo, el JSONPath parseado se comparte entre goroutines y choca. En el mejor caso, es un crash del apiserver (denial of service). En el peor, los investigadores confirmaron **ejecución remota de código** corriendo como el proceso del apiserver, según el binario y la CPU.

## Qué actualizar y qué hacer mientras tanto

Los fixes están en **v1.37.4, v1.36.8 y v1.35.12**, y en `client-go` v0.37.4, v0.36.8 y v0.35.12. La recomendación oficial es derecha: **actualiza ya** kube-apiserver, kube-controller-manager y client-go. Los parches no cambian el comportamiento de configuraciones válidas, así que el upgrade es de bajo riesgo.

Si no puedes parchear hoy, Kubernetes sugiere mitigaciones vía **ValidatingAdmissionPolicy**:

- Bloquear CRDs cuyo `jsonPath` contenga `range`.
- Rechazar valores en `ownerReferences[].name` con `/`, `%`, `.` o `..`.
- Negar llamadas al subrecurso proxy desde `generic-garbage-collector`.
- Revisar audit logs buscando llamadas proxy raras o ediciones de CRD sospechosas.

**Fuentes:** [Kubernetes issue #144789](https://github.com/kubernetes/kubernetes/issues/144789) · [Kubernetes issue #144790](https://github.com/kubernetes/kubernetes/issues/144790) · [SecurityOnline](https://securityonline.info/kubernetes-security-vulnerabilities-cve-2026-124275/) · [Hol.org análisis CVE-2026-126533](https://hol.org/blog/kubernetes-garbage-collector-token-cve-2026-126533)
