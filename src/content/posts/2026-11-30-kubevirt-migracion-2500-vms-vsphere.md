---
title: "Adiós vSphere: así migraron 2.500 VMs a Kubernetes con KubeVirt sin tocar los tests"
author: "Nauta Lab"
pubDatetime: 2026-11-30T21:10:00Z
slug: kubevirt-migracion-2500-vms-vsphere
featured: false
draft: false
tags:
  - Kubernetes
  - Infraestructura
  - Open Source
description: "Una organización reconstruyó su laboratorio de 2.500 VMs sobre Kubernetes con KubeVirt, Metal3 y KubeVirtBMC, migrando desde vSphere por lotes sin cambiar sus tests ni el manejo por IPMI."
---

![Ilustración editorial de una granja de servidores virtuales mudándose en bloque desde una plataforma legacy hacia un clúster de Kubernetes, por lotes y sin detener los tests](../../assets/images/kubevirt-migracion-2500-vms-vsphere.jpg)

Tres semanas después de que KubeVirt graduara en la CNCF, apareció el tipo de historia que la categoría necesitaba: un caso real, con números y sin marketing. En el blog de la CNCF, los mantenedores de **KubeVirtBMC** documentan cómo una organización de ingeniería (que pidió permanecer anónima) **reconstruyó su laboratorio de pruebas de 2.500 VMs sobre Kubernetes**, dejando atrás unos 10 clústeres vSphere de equipos distintos, con cerca de 300 hosts.

El detonante es el de siempre: **el licenciamiento de vSphere se movió a suscripción**, y el laboratorio dejó de cuadrar. El objetivo de la migración tenía una restricción elegante: mover todas las VMs a KubeVirt **sin cambiar la forma en que los tests hablan con sus máquinas**.

## El problema escondido: el out-of-band

Mover cómputo, almacenamiento y red es la parte visible. La parte que todos olvidan es el **camino de gestión fuera de banda**. Los tests de esta org provisionaban VMs vía **IPMI** — el protocolo de las BMC de servidores físicos — usando VirtualBMC como traductor hacia vCenter y Metal3 (Ironic) como provisioning. Si la migración solo mueve VMs y discos, cada BareMetalHost pierde su endpoint BMC y el lab completo deja de funcionar.

La solución fue desacoplar el problema en dos:

- **Forklift** mueve las VMs y sus discos desde vSphere.
- **KubeVirtBMC** recrea una BMC virtual para cada VM en el destino: es un operador de Kubernetes que expone endpoints **IPMI y Redfish** para VMs de KubeVirt y traduce cada comando a operaciones de la API.

Con eso, el corte se hizo **por lotes e in-place, sobre los mismos hosts**: Kubernetes como plataforma, KubeVirt corriendo las VMs, Metal3 (Ironic) sobre IPMI sin cambios, cert-manager y Helm para certificados e instalación. La práctica de gestión aguas arriba — la que conocen los tests — quedó intacta.

## Antes y después, en corto

- **Plataforma**: de vSphere (10 clústeres de equipos) a KubeVirt sobre Kubernetes.
- **Escala**: ~300 hosts y ~2.500 VMs de test — mismas máquinas, migración in-place por lotes.
- **BMC virtual**: de VirtualBMC (proceso longevo, CLI imperativa, logs a nivel de host) a KubeVirtBMC (un pod y un Service por VM, recursos declarativos VirtualMachineBMC, credenciales en Secrets, RBAC y auditoría vía API).
- **Provisioning**: Metal3/Ironic sobre IPMI, sin cambios.
- **Migración**: Forklift, que antes no existía en el flujo.

## La letra chica que importa

Los mantenedores son explícitos: "equivalente" significa el mismo modelo de gestión externa, **no paridad completa de comandos IPMI**. Recomiendan validar el set exacto de comandos que tu tooling usa antes del go-live, porque la cobertura no es total. Es el consejo honesto que distingue un caso real de un case study de marketing.

La lectura de contexto es simple: con KubeVirt graduado, **las VMs sobre Kubernetes dejaron de ser experimento** y empezaron a aparecer los relatos operacionales — arquitectura, plan de rollout, troubleshooting de guest OS y criterios de aceptación por corte. Si tu equipo todavía sostiene labs en vSphere con licenciamiento por suscripción, este post es una lectura obligada antes de la reunión de presupuesto del próximo año.

**Fuentes:** [CNCF Blog](https://www.cncf.io/blog/2026/11/30/leaving-vsphere-behind-rebuilding-a-2500-vm-test-lab-on-kubevirt-with-kubevirtbmc/) · [KubeVirtBMC en GitHub](https://github.com/kubevirtbmc/kubevirtbmc)
