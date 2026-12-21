---
title: "Tres CVEs críticos en CAPZ permiten robar credenciales de Azure entre namespaces"
author: "Nauta Lab"
pubDatetime: 2026-12-21T20:45:00Z
slug: capz-tres-cves-criticos-azure
featured: false
draft: false
tags:
  - Kubernetes
  - Seguridad
  - Azure
  - CVE
description: "Tres fallas críticas en Cluster API Provider Azure (CVSS 9.6 a 9.9) dejan leer y usar credenciales de Azure de otros namespaces. Fix en v1.26.3, v1.27.2, v1.28.2 y v1.29.0."
---

![Cluster de Kubernetes multi-tenant con credenciales de Azure filtrándose entre namespaces](../../assets/images/capz-tres-cves-criticos-azure.jpg)

## El problema

**Cluster API Provider Azure (CAPZ)**, el proveedor de Cluster API para Kubernetes en Azure, publicó el 18 de diciembre tres vulnerabilidades críticas que comparten el mismo patrón: en clusters de management **multi-tenant**, un usuario autenticado puede saltarse la separación de namespaces y terminar leyendo o usando **credenciales de Azure** que no le corresponden.

Las tres nacen de cómo CAPZ maneja el recurso `AzureClusterIdentity`: varios controladores convertían una identidad referenciada en credenciales reales **sin validar `allowedNamespaces`**.

## Las tres CVEs

- **CVE-2026-150035 (CVSS 9.9)**: falla de autorización (CWE-863). El campo `AzureClusterIdentity.spec.allowedNamespaces` solo se chequeaba en los controladores `AzureCluster` y `AzureManagedControlPlane`; el resto lo ignoraba. Resultado: acceso cross-namespace a credenciales de Azure.
- **CVE-2026-153059 (CVSS 9.6)**: `spec.certPath` permite **leer archivos arbitrarios** desde el pod del controlador de CAPZ, un camino directo a escalada de privilegios. Afecta desde CAPZ 1.18.0, donde se agregó ese campo.
- **CVE-2026-153060 (CVSS 9.9)**: `spec.clientSecret` deja **leer y usar credenciales de Azure de otro namespace**, incluyendo el client secret o certificado del service principal.

El vector es el mismo en las tres: `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H` (con `A:H` en la 153060). O sea, atacante remoto, baja complejidad, solo necesita un usuario de bajo privilegio que pueda crear objetos de Cluster API. Hasta el 19 de diciembre **no había explotación confirmada en la naturaleza**, según los advisories.

## Qué hacer

El fix está en las versiones **v1.26.3, v1.27.2, v1.28.2 y v1.29.0**. Si administras CAPZ:

1. **Actualiza todos los controladores CAPZ** a una versión parcheada.
2. Revisa los **Role/ClusterRole custom** y los clusters "managed-by" para detectar identidades con `allowedNamespaces` sospechosos.
3. Si no puedes actualizar ya, aplica una **ValidatingAdmissionPolicy** que bloquee referencias cross-namespace a `AzureClusterIdentity`.

Es el típico caso donde el riesgo no está en tu clúster de workloads, sino en el de management: ahí es donde un namespace comprometido se convierte en llaves de Azure para otra cosa.

**Fuentes:** [Issue #145134 (CVE-2026-150035)](https://github.com/kubernetes/kubernetes/issues/145134) · [Issue #145135 (CVE-2026-153059)](https://github.com/kubernetes/kubernetes/issues/145135) · [Issue #145136 (CVE-2026-153060)](https://github.com/kubernetes/kubernetes/issues/145136) · [Rescana](https://www.rescana.com/post/kubernetes-capz-cve-2026-150035-cve-2026-153060-azure-identity-bypass-pod-file-read-upgrade-now)
