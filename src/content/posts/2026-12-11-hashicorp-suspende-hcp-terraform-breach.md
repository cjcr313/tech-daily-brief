---
title: "HashiCorp suspende HCP Terraform tras detectar acceso no autorizado en su nube"
author: "Nauta Lab"
pubDatetime: 2026-12-11T21:00:00Z
slug: hashicorp-suspende-hcp-terraform-breach
featured: false
draft: false
tags:
  - Seguridad
  - DevOps
  - Terraform
  - Supply Chain
description: "HashiCorp suspendió HCP Terraform (Terraform Cloud) tras hallar acceso no autorizado, días después del breach en su CI de GitHub. Qué quedó afectado y qué no."
---

![Ilustración editorial de una nube de infraestructura como código apagada y suspendida, con bloques de Terraform y un candado de seguridad ámbar](../../assets/images/2026-12-11-hashicorp-suspende-hcp-terraform-breach.jpg)

## Qué pasó

HashiCorp (hoy filial de IBM) suspendió **HCP Terraform** —antes conocido como Terraform Cloud y Terraform SaaS— después de detectar **acceso no autorizado dentro del entorno**. El anuncio, publicado en su boletín de seguridad, no da fecha de restauración: solo promete actualizaciones regulares mientras "toman medidas para contener la actividad".

Esto llega **días después** del breach en sus sistemas de integración continua (CI), reportado el 7 de diciembre bajo el boletín **HCSEC-2026-64**. Aunque ambos incidentes aparecen en el mismo comunicado, HashiCorp **no ha dicho si están conectados** ni si las credenciales robadas del CI se usaron para entrar a HCP Terraform.

## Qué está afectado (y qué no)

La distinción es clave para no entrar en pánico generalizado:

- **Afectado:** HCP Terraform, el servicio cloud de HashiCorp. Suspendido por completo: sin *terraform apply*, sin acceso al dashboard con logs de auditoría y sin acceso al estado (state) alojado en su nube.
- **NO afectado:** los productos self-managed y on-premises —**Vault, Terraform, Packer, Boundary, Consul y Nomad**—. Según la investigación hasta ahora, los clientes de Vault Self Hosted y Terraform Self Hosted tampoco están impactados.
- **Releases:** HashiCorp dice no tener evidencia de compromiso en los releases publicados (community ni enterprise), y que verificó la autenticidad de los releases y la integridad de los providers de Terraform (AWS, Azure y GCP) y los plugins de Vault.

Sobre la clave de firma **"Signore1"**, la revisión concluyó que **no hay evidencia de que haya sido comprometida o exfiltrada**.

## El dolor real de los clientes

Más allá del comunicado oficial, la reacción de los usuarios en Hacker News es dura. Varios equipos reportan que **no pueden correr ningún terraform apply**, que no tienen acceso al estado y que cayeron en un proceso de emergencia manual ("clickops"). Otros cuentan que se enteraron por Hacker News, sin comunicación previa de HashiCorp/IBM, y que ya están migrando a **Spacelift** (Terraform Cloud) y **AWS Secrets Manager** (Vault).

La recomendación práctica que circula entre afectados: **revocar integraciones OIDC** y accesos de HashiCorp a tus sistemas para cortar cualquier movimiento lateral.

## El cuadro completo

La firma **Aikido Security** rastreó el incidente del CI a dos cuentas bot de GitHub de HashiCorp que empujaron código robador de secretos en 12 repositorios el 5 de diciembre, extrayendo credenciales de al menos seis: Vault, Packer y los providers de AWS, Google y Azure. Es decir: lo que empezó como un robo de claves de firma escaló a un **acceso efectivo a su SaaS**.

Para los equipos que corren infraestructura como código, la lección es incómoda: cuando tu state y tus pipelines viven en la nube de un tercero, un incidente de ese tercero te deja la operación en pausa.

### Update: 16 de diciembre

**HCP Terraform volvió a estar online** después de casi seis días caído. HashiCorp anunció la restauración este martes a las 05:33 UTC en su boletín de seguridad: "hemos restaurado por completo el servicio y los clientes pueden retomar sus operaciones".

Lo importante para los afectados:

- **Auto-apply quedó apagado** en todos los runs y workspaces: cada equipo tiene que entrar y volver a encenderlo cuando esté listo, para retomar a su ritmo.
- **Retención de logs de auditoría extendida**: los planes Standard y Premium ahora ven logs hasta el **26 de noviembre** (la ventana extendida termina el 28 de diciembre, cuando vuelve a 14 días).
- HashiCorp dice haber **rotado todas las credenciales cloud** del entorno HCP Terraform, las de servicios internos, las de control de fuentes y las claves criptográficas internas. Además **eliminó todos los bots** de su organización de GitHub.

Sobre las claves de firma, la conclusión oficial: la investigación **no encontró evidencia de que las claves de firma hayan sido comprometidas o extraídas**, y la revisión del signing entre el 4 y el 12 de diciembre no halló firmas no autorizadas.

La crisis de comunicación, eso sí, dejó heridas: el cofundador **Mitchell Hashimoto** calificó de "absolutamente horrible" la falta de updates, y al menos un cliente, **Ataccama**, dice que se va: "perdimos la confianza en HashiCorp".

### Update: 18 de diciembre

HashiCorp dio por cerrada la investigación y el balance es mixto. La conclusión oficial: **no hay evidencia de que se haya accedido a datos de clientes** a través de un compromiso de HCP Terraform ni de sus sistemas criptográficos. El cierre del boletín HCSEC-2026-64 se publicó el 17 de diciembre a las 20:22 UTC.

Lo nuevo es que ahora describen **dos vectores de ataque superpuestos**:

- El **CI interno**, comprometido el 5 de diciembre, con credenciales de automatización expuestas.
- Un **posible uso malicioso de tokens API de clientes** en un puñado de organizaciones, a las que HashiCorp notificó para que revisaran sus cuentas.

Sobre esos tokens, la conclusión es que **se usaron dentro de los permisos que ya tenían**, y que HashiCorp solo almacena hashes unidireccionales de los mismos. Lo que **no aclaró**: cómo se obtuvieron los tokens, cuántos clientes se vieron afectados ni si los dos ataques están conectados entre sí.

Mientras tanto, **Aikido Security** mantiene su versión más dura y cuestiona la narrativa oficial, insistiendo en que el alcance fue mayor al reportado. La versión de Terraform sigue en **1.17.3**, con firma y checksum verificados, y los logs de auditoría para clientes Standard y Premium llegan hasta el **26 de noviembre** (la ventana extendida vence el 28 de diciembre).

**Fuentes:** [The Next Web](https://thenextweb.com/news/hcp-terraform-restored-hashicorp-breach-github-bots) · [HashiCorp Status](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/) · [Sulat](https://news.sulat.com/2026/12/18/hcp-terraform-investigation/)
