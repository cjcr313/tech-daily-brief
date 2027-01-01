---
title: "Kubernetes 1.38: kubectl drain ahora reporta su progreso con Node Conditions"
author: "Nauta Lab"
pubDatetime: 2027-01-01T21:00:00Z
slug: kubernetes-1-38-kubectl-drain-node-conditions
featured: false
draft: false
tags:
  - Kubernetes
  - DevOps
  - Open Source
description: "Kubernetes 1.38 suma en alpha dos Node Conditions (DrainInProgress y Drained) para que kubectl drain reporte su progreso y deje un registro consultable del drenado."
---

![Nodo de Kubernetes reportando el progreso de un drenado mediante condiciones de ciclo de vida](../../assets/images/2027-01-01-kubernetes-1-38-kubectl-drain-node-conditions.jpg)

Quien haya corrido `kubectl drain` en producción conoce la incertidumbre: ves que el nodo queda *cordoned* y que los Pods empiezan a evictarse, pero no hay una señal clara de cuándo termina la operación ni si quedó a medias. Kubernetes 1.38 llega justo a atacar ese hueco con una feature nueva en alpha.

## El problema: drenar a ciegas

Hoy `kubectl drain` muestra su progreso por la salida estándar del comando. El operador ve el `Ready` del nodo, el campo `unschedulable` y el estado de los Pods, pero ninguna de esas señales dice directamente que alguien está drenando el nodo ni si ya se cumplieron los criterios del drenado. Para dashboards, controladores de mantenimiento o cualquier automatización que necesite actuar sobre ese contexto, reconstruir todo eso desde varios recursos es una lata.

## La solución: Node Conditions para el drain

La feature, parte del esfuerzo más amplio de *Specialized Lifecycle Management*, hace que `kubectl drain` publique el estado del drenado a través de dos *Node lifecycle conditions*: `DrainInProgress` y `Drained`. Con eso, cualquier herramienta puede consultar `kubectl get node` y leer el estado sin adivinar.

Las condiciones de ciclo de vida del nodo que quedan disponibles son:

- `DrainInProgress`: el nodo está siendo drenado según los criterios seleccionados.
- `Drained`: los criterios seleccionados del drenado ya se cumplieron.
- `MaintenancePlanned`: se espera que el nodo tenga un cambio a futuro.
- `MaintenanceInProgress`: el nodo está en mantenimiento activo.
- `GracefulNodeShutdownInProgress`: hay un apagado graceful en progreso.

## Cómo reporta kubectl el progreso

Al ser alpha, el reporte viene apagado por defecto y se activa con una variable de entorno (requiere `kubectl` v1.38 o posterior):

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true kubectl drain <nombre-del-nodo>
```

A medida que avanza, `kubectl` va actualizando las condiciones según el evento:

- Al empezar: `DrainInProgress=True`, `Drained=False` (`KubectlDrainStarted`).
- Al cumplirse los criterios: `DrainInProgress=False`, `Drained=True` (`KubectlDrainCompleted`).
- Si falla o expira: ambas en `False` (`KubectlDrainFailed`).
- Al hacer `uncordon`: ambas en `False` (`KubectlUncordoned`).

Tras un drenado exitoso, el nodo queda con algo como:

```
DrainInProgress=False reason=KubectlDrainCompleted
Drained=True reason=KubectlDrainCompleted
```

## Ojo con lo que significa "Drained"

El equipo de Kubernetes es explícito acá: `Drained=True` tiene un significado deliberadamente acotado. Quiere decir que se cumplieron los criterios de *esa* invocación puntual de `kubectl drain`, no que el nodo quedó sin Pods, ni que otra implementación de drenado elegiría los mismos Pods, ni que el nodo está listo para apagarse. Es una señal de "esta operación terminó", no una certificación de "nodo vacío".

## Devolver el nodo a servicio

Cuando termina el mantenimiento, se usa `kubectl uncordon` como siempre. Para limpiar las condiciones publicadas, hay que habilitar el mismo flag en el comando de `uncordon`:

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true kubectl uncordon <nombre-del-nodo>
```

## Permisos y manejo de fallas

Publicar condiciones usa el subrecurso `nodes/status`, así que el usuario necesita permiso de *patch* sobre `nodes/status`, separado del permiso para cordonear el nodo. El reporte es *best effort*: si la actualización de estado falla, `kubectl` imprime un warning y conserva el resultado original del drenado. Eso sí, una falla de proceso o del host puede dejar un `DrainInProgress=True` obsoleto, que un admin autorizado puede revisar por timestamps y corregir.

Otro detalle: los programas que usan la librería de `kubectl drain` no publican estas condiciones automáticamente; deben configurar el `ConditionReporter` del helper de drain si quieren emitir observaciones de ciclo de vida.

## Qué viene después

La gracia de separar observación de política es que la comunidad pueda decidir cómo usar este contexto de ciclo de vida. El trabajo futuro (seguido en KEP-5683: *Node Lifecycle Conditions*) podría apoyarse en esta señal para que controladores y automatización tomen mejores decisiones sobre nodos en mantenimiento o en proceso de baja, sin que las condiciones impongan esos comportamientos por adelantado.

**Fuentes:** [Kubernetes Blog — v1.38: Reporting Node Drain Progress](https://kubernetes.io/blog/2026/12/31/kubernetes-v1-38-kubectl-drain-node-conditions/) · [KEP-5683: Node Lifecycle Conditions](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/5683-node-lifecycle-conditions)
