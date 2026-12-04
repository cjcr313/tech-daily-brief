---
title: "Kubernetes 1.38: 69 mejoras y 18 cambios de seguridad para revisar antes de actualizar"
author: "Nauta Lab"
pubDatetime: 2026-12-04T13:15:00Z
slug: kubernetes-1-38-seguridad
featured: false
draft: false
tags:
  - Kubernetes
  - Seguridad
  - Open Source
description: "Kubernetes 1.38 llega con 69 mejoras y 18 cambios de seguridad: autorización condicional, cgroups escribibles sin privilegios y WebSockets estable. Guía rápida."
---

![Ilustración del timón de un barco de carga dentro de una estructura de celosía digital protegida](../../assets/images/kubernetes-1-38-seguridad.jpg)

Con el *sneak peek* oficial ya publicado, **Kubernetes 1.38** está a la vuelta de la esquina con **69 mejoras**, y el equipo de Sysdig ya hizo la tarea: identificó **18 cambios con implicancias de seguridad** que vale revisar antes de apretar el botón de upgrade. Resumen ejecutivo para los que operan clústeres de verdad.

## Cambios que pueden romper tu upgrade

Primero lo urgente. Hay deprecaciones viejas que en 1.38 dejan de ser opcionales:

- **WebSockets reemplaza a SPDY, y ya no se puede desactivar**: si tus políticas de RBAC o intermediarios de red filtraban por protocolo, revisa antes de actualizar. Este es el clásico cambio "inofensivo" que despierta a ops un domingo.
- **Validación más estricta de IP/CIDR** se estabiliza: objetos con rangos mal formados que antes pasaban ahora se rechazan.
- En kubectl, usar `name` como alias de `command` en el allowlist de plugins queda deprecado.

Además, el release expone **más datos vía API** (razones de fallo más granulares para `PodFailurePolicyRule`, Node Lifecycle Conditions). Útil para administración, pero también útil para atacantes que quieran mapear tu infraestructura. La recomendación de siempre: audita quién tiene acceso al API y aplica mínimo privilegio.

## Lo nuevo en seguridad

- **cgroups escribibles para contenedores sin privilegios** (alpha, feature gate `CgroupOptions`): los contenedores que se auto-limitan memoria y CPU ya no necesitan correr en modo privilegiado, eliminando un vector de escape clásico. Se activa con `mountMode: ReadWrite` en el securityContext.
- **Autorización condicional** (alpha, feature gate `ConditionalAuthorization`): quizás el cambio más profundo. Los webhooks de autorización podrán responder con un **ConditionsMap**, habilitando políticas del tipo "Alice puede crear PersistentVolumeClaims, pero solo si el storageClassName es 'dev'". Autorización de grano fino por atributos del objeto, algo que hoy requiere admit-webhooks o OPA externo.
- Más cambios en **network-isolated pods** y otras piezas que iremos viendo en detalle cuando el release sea oficial.

## Checklist antes del salto

Si 1.38 entra en tu radar de upgrade: revisa RBAC para tráfico WebSocket, valida rangos IP/CIDR en tus manifiestos, revisa el allowlist de plugins de kubectl, y evalúa en staging los feature gates nuevos. El patrón de los últimos releases se mantiene: seguridad más granular, pero con más piezas que requieren operación consciente.

**Fuentes:** [Sysdig](https://www.sysdig.com/blog/kubernetes-1-38-new-security-features) · [Kubernetes v1.38 Sneak Peek](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/)
