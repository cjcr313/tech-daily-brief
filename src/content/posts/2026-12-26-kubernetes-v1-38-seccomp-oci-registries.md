---
title: "Kubernetes v1.38: perfiles seccomp desde registros OCI (alpha)"
author: "Nauta Lab"
pubDatetime: 2026-12-26T21:05:00Z
slug: kubernetes-v1-38-seccomp-oci-registries
featured: false
draft: false
tags:
  - Seguridad
  - Kubernetes
description: "Kubernetes v1.38 permite bajar perfiles seccomp desde un registro OCI con digest pinneado, versionando la seguridad de cada workload junto a sus imágenes."
---

![Perfil de seguridad seccomp empaquetado como artefacto OCI, versionado y firmado junto a las imágenes del contenedor](../../assets/images/2026-12-26-kubernetes-v1-38-seccomp-oci-registries.jpg)

Kubernetes v1.38 suma una feature alpha que cambia cómo se gestionan los perfiles seccomp: en vez de tenerlos como archivos locales en cada nodo, ahora un Pod puede bajarlos desde un registro OCI, igual que sus imágenes de contenedor.

## Adiós al perfil localhost

Un perfil seccomp restringe las syscalls que puede hacer un contenedor. Hasta ahora, un perfil `Localhost` tenía que existir como archivo en cada nodo que pudiera correr el Pod: horneado en la imagen del nodo, copiado con un DaemonSet privilegiado, o sincronizado con el Security Profiles Operator.

El problema es que el perfil vive separado del workload que lo necesita. Se despliega con otro calendario, y si un nodo no tiene el archivo, el contenedor simplemente no arranca.

Los registros ya resuelven esto para las imágenes. Un perfil en un registro queda al lado de las imágenes de la app, se versiona, se puede firmar y replicar con las mismas herramientas, y se baja con las mismas credenciales. Como la referencia va pinneada por digest, el Pod apunta a exactamente un perfil.

## Cómo funciona

Con el feature gate `SecurityProfileOCI` habilitado, un Pod referencia el perfil así:

```yaml
securityContext:
  seccompProfile:
    type: OCI
    oci:
      ref: registry.example.com/profiles/app@sha256:<digest>
```

El campo `oci.ref` debe incluir el registro y quedar fijado con un digest `sha256`, `sha384` o `sha512`. El API server rechaza tags y referencias sin registro.

Antes de crear el sandbox del Pod, el kubelet le pide al runtime bajar cada perfil referenciado a través de una nueva llamada CRI (`PullSecurityProfile`), con las mismas credenciales que usa para las imágenes. El kubelet registra un evento `SecurityProfilePulled` y expone la métrica `kubelet_security_profile_pull_duration_seconds`.

Si el pull falla, el Pod queda en `Pending` con un evento `SecurityProfilePullFailed` y reintenta con backoff. Si el runtime rechaza el artefacto (no es un perfil, es muy grande o tiene contenido inválido), el Pod falla con `SecurityProfileRejected`.

## Merge por intersección: nunca más laxo

El runtime no carga el perfil tal cual. Lo fusiona con un perfil base por intersección: una operación se permite solo si ambos perfiles la permiten. La base es el perfil seccomp por defecto del runtime o un baseline que configure el admin del nodo. También puedes definir `oci.baseProfile` apuntando a un perfil `Localhost`.

Así, un perfil bajado de un registro puede hacer un workload **más estricto, pero jamás más laxo**. CRI-O ya lo soporta desde la v1.38 (usando la librería `security-profiles-merger`); el soporte en containerd está en camino.

**Fuentes:** [Kubernetes Blog](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/) · [Kubernetes Docs: seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/)
