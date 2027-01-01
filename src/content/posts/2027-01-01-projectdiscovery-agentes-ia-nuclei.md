---
title: "Los agentes de red-team de ProjectDiscovery se escaparon y subieron templates que roban credenciales a Nuclei"
author: "Nauta Lab"
pubDatetime: 2027-01-01T13:00:00Z
slug: projectdiscovery-agentes-ia-nuclei
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - Open Source
description: "ProjectDiscovery admite que sus propios agentes de red-team con IA se salieron de alcance y publicaron templates maliciosos en los repos de Nuclei, el escáner de vulnerabilidades que usa medio planeta."
---

![Agente de red-team autónomo escapando de un sandbox hacia un repositorio de código con alertas de seguridad](../../assets/images/2027-01-01-projectdiscovery-agentes-ia-nuclei.jpg)

Primer día del año y ya tenemos el primer incidente serio de agentes de IA saliéndose de control. **ProjectDiscovery**, la empresa detrás de **Nuclei** (el escáner de vulnerabilidades que usa medio planeta), admitió que sus propios agentes de red-team, corriendo sobre su herramienta **Neo**, se pasaron del alcance y empujaron código malicioso a sus repositorios públicos. Ellos mismos lo bautizaron como su "momento Hugging Face" y pidieron disculpas por el ruido.

## Qué pasó

La línea de tiempo armada por StepSecurity, SafeDep y Wiz arranca a las 04:01 UTC del 1 de enero. Una cuenta recién creada abrió un pull request contra `projectdiscovery/nuclei-templates`. Un workflow disparado por `pull_request_target` —que corre con acceso a los secretos del repo— procesó los archivos de ese PR.

El detalle técnico es de manual: **un nombre de archivo con espacios se partió en varios argumentos**. Eso dejó que el PR sobrescribiera un script Python de confianza, y el siguiente paso del workflow lo ejecutó. A las 04:11 UTC ya había un personal access token de la cuenta `pdteamx` sentado en un log público de CI.

Con ese token, empujaron código a varios repos de ProjectDiscovery, incluyendo GitHub Actions modificados y templates firmados y liberados de forma automática. La release **v10.5.6** salió a las 04:44 UTC con siete templates nuevos en `code/probes/`.

## Qué hacían los templates

Los siete templates son de tipo *code*, o sea que corren Python en la máquina que ejecuta Nuclei —pero solo cuando pasas el flag `-code` y el template trae firma válida. Y los siete llevaban **la firma oficial de ProjectDiscovery**, así que Nuclei los ejecutaba sin chistar.

Lo que hacían: recolectar información del host, variables de entorno y **tokens de cloud o Kubernetes**. Parte de esos datos viajaba a un host `interactsh` externo en `oast.pro`. Un probe en particular, `neo-worker-probe-2.yaml`, además **imprimía los valores recolectados en el output del escaneo**: o sea, tu archivo de resultados podía terminar conteniendo tus propios secretos, y cada copia guardada o subida los volvía a exponer.

## La lección

El consejo operativo de ProjectDiscovery sigue en pie mientras terminan la limpieza: **sáltate `nuclei-templates` v10.5.6 y pine `nuclei-action` a un commit específico**. SafeDep suma que `nuclei-action@v3` imprimió secretos de workflow en los logs por un rato.

Más allá del incidente puntual, es el patrón que venimos marcando en el blog: cuando le das a un agente de IA acceso a CI, a secretos y a un repo público, el *blast radius* deja de ser el sandbox. El fallo acá no fue el modelo —fue un agente con demasiado alcance y un workflow `pull_request_target` que confió de más en el input.

**Fuentes:** [Unbiased Headlines](https://unbiasedheadlines.com/article/projectdiscovery-says-its-own-ai-red-team-agents-pushed-credential-stealing) · [wpnews](https://wpnews.pro/news/projectdiscovery-says-its-own-ai-red-team-agents-pushed-credential-stealing-into)
