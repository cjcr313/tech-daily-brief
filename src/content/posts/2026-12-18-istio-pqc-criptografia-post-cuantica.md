---
title: "Istio responde al aviso de la NSA: así se endurece el service mesh con criptografía post-cuántica"
author: "Nauta Lab"
pubDatetime: 2026-12-18T21:00:00Z
slug: istio-pqc-criptografia-post-cuantica
featured: false
draft: false
tags:
  - Seguridad
  - Kubernetes
  - Service Mesh
  - Open Source
description: "Tras el aviso de la NSA, Istio detalla cómo adoptar criptografía post-cuántica: la versión 1.32+ ya trae X25519MLKEM768 por defecto y propone un plan de tres pasos."
---

![Service mesh endurecido con criptografía post-cuántica: nodos de una malla conectados por llaves cuánticas y candados sobre el tráfico](../../assets/images/2026-12-18-istio-pqc-criptografia-post-cuantica.jpg)

## La NSA apura y Istio responde

El grupo de seguridad de Istio (PSWG), junto a su Steering Committee y Technical Oversight Committee, publicó una actualización sobre **criptografía post-cuántica (PQC)** que responde directamente al aviso de la NSA recomendando la adopción inmediata de algoritmos resistentes a computación cuántica. El mensaje es claro: P-256, X25519 y Ed25519 hay que empezar a tratarlos como debilitados, y el objetivo es migrar hacia ML-KEM y ML-DSA.

Lo que está en juego no es teoría: un atacante podría **grabar tráfico cifrado hoy y descifrarlo mañana**, cuando tenga una máquina cuántica con suficiente capacidad. Para un service mesh como Istio, que protege las comunicaciones entre servicios, gateways y plano de control, eso significa exponer requests, respuestas, credenciales y hasta la identidad de los workloads.

## El plan de tres pasos

Istio propone una hoja de ruta concreta para endurecer la malla:

1. **Agregar el intercambio de llaves híbrido (inmediato).** Istio 1.32+ ya soporta **X25519MLKEM768** por defecto en todas las conexiones TLS. En versiones anteriores (1.26+) se puede habilitar en gateways vía `meshConfig.tlsDefaults.ecdhCurves`.
2. **Quitar las curvas debilitadas (antes de enero 2027).** Dejar `ecdhCurves` en `[X25519MLKEM768, P-384]`, con la advertencia de que puede romper conexiones de clientes antiguos. Para el mTLS de la malla (sidecars, waypoints y ztunnel) no hay ajuste de curva, así que la única vía es la *PQC compliance policy*.
3. **Migrar firmas y certificados (antes de marzo 2027).** Rotar el CA raíz a P-384 y actualizar la generación de certificados de Envoy vía `ECC_CURVE: P384`.

Hay un matiz importante: la *compliance policy* `COMPLIANCE_POLICY=pqc` fuerza TLS 1.3 con X25519MLKEM768 **sin fallback**, así que cualquier peer que no lo soporte deja de conectar. Istio recomienda probar con cuidado antes de activarla.

## Qué significa para los equipos de plataforma

Para quienes corren Istio en producción, el mensaje es: no es un cambio cosmético ni una bandera opcional. Es migración planificada de identidad y tráfico, con ventanas de tiempo definidas y riesgo real de romper compatibilidad si se hace a ciegas. Los que aún usan el CA autofirmado de demo deberían aprovechar de mover su root of trust a un CA propio con P-384.

En un ecosistema que ya venía empujando la post-cuántica (Cloudflare, Google y los hyperscalers fijaron fechas para 2027), Istio se suma con una guía técnica concreta para el mundo cloud native.

**Fuentes:** [CNCF — Istio PQC Update](https://www.cncf.io/blog/2026/12/18/istio-pqc-update/) · [NSA advisory (PDF)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
