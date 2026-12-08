---
title: "HashiCorp frena releases de Terraform y Vault tras un breach en su CI de GitHub"
author: "Nauta Lab"
pubDatetime: 2026-12-08T13:00:00Z
slug: hashicorp-breach-github-claves-firma-terraform-vault
featured: false
draft: false
tags:
  - Seguridad
  - DevOps
  - Open Source
  - Supply Chain
description: "HashiCorp detectó actividad maliciosa en su CI de GitHub y frenó nuevos releases de Terraform y Vault. Las claves de firma podrían estar expuestas. Esto es lo que debes hacer hoy."
---

![Cadena de suministro de software rota: un candado con el eslabón agrietado sobre infraestructura cloud](../../assets/images/2026-12-08-hashicorp-breach-github-claves-firma-terraform-vault.jpg)

## Qué pasó

El 5 de diciembre HashiCorp detectó actividad potencialmente maliciosa en sus sistemas de integración continua (CI), y el 7 de diciembre publicó el boletín de seguridad **HCSEC-2026-64**. El resumen corto: **alguien se metió a sus pipelines de GitHub y frenaron los releases de Terraform y Vault mientras investigan**.

Según la firma de seguridad **Aikido**, que destapó el incidente, dos cuentas bot de HashiCorp fueron comprometidas y usadas para ejecutar workflows que roban credenciales en al menos **12 repositorios**. Lo más delicado: los atacantes pudieron haber metido mano a las **claves usadas para construir, firmar y distribuir software**.

## Qué sabe HashiCorp (y qué no)

Hasta ahora la postura oficial es cauta: **no hay evidencia de que los releases publicados —community o enterprise— hayan sido comprometidos**. La investigación sigue abierta, están rotando credenciales y, como precaución, **restringieron la publicación de software nuevo** mientras validan la cadena.

El punto importante es que la palabra clave es "hasta ahora": esto es un incidente de cadena de suministro **en curso**, no uno cerrado.

## Qué hacer hoy

HashiCorp pide a usuarios y clientes tres cosas concretas:

- **Fijar dependencias de Terraform** usando archivos de lock para evitar que cambien las versiones de los providers.
- **Usar solo canales oficiales** de distribución, como el Terraform Registry.
- **Suspender temporalmente las actualizaciones automáticas** de Terraform, providers y demás software de HashiCorp hasta que roten las claves de firma.

También publicaron indicadores de compromiso (IPs y dominios) para que revises tus logs en busca de actividad sospechosa.

## Por qué pega fuerte

Esto no es un CVE más: es un ataque directo a la **cadena de confianza** de dos herramientas que están en el corazón de la infraestructura moderna. Terraform y Vault firman y distribuyen a medio mundo; si las claves de firma caen en manos equivocadas, el riesgo no es una máquina, es el supply chain completo.

La lectura de fondo es incómoda: el atacante no fue a buscar una vulnerabilidad en el código, fue a buscar las **credenciales que firman el código**. Y en una era donde todo se instala desde CI/CD, eso es apuntar a la arteria principal.

**Fuentes:** [HashiCorp HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/) · [Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) · [The Register](https://www.theregister.com/security/2026/12/07/hashicorps-keys-to-the-kingdom-allegedly-nicked-in-github-raid/5314969)

