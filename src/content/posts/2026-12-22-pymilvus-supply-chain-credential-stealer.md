---
title: "PyMilvus 3.0.6: un bot de CI secuestrado cuela un ladrón de credenciales en PyPI"
author: "Nauta Lab"
pubDatetime: 2026-12-22T12:30:00Z
slug: pymilvus-supply-chain-credential-stealer
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - Cloud
  - Supply Chain
  - Python
  - Open Source
description: "Un bot de CI de Milvus fue comprometido y su cuenta publicó pymilvus 3.0.6 con un ladrón de credenciales de AWS, Kubernetes y agentes de código en PyPI."
---

![Vector de base de datos con tuberías de código Python y credenciales de nube siendo drenadas por una tubería maliciosa](../../assets/images/pymilvus-supply-chain-credential-stealer.jpg)

## Qué pasó

Este martes a las 07:06 UTC, la cuenta de GitHub `sre-ci-robot` —el bot de CI del proyecto— empujó un commit sin firmar directo a la rama `master` de `milvus-io/pymilvus`, el SDK oficial de Python para la base de datos vectorial Milvus. El mensaje decía `fix: module initialization update` y metía 163 líneas al inicio de `pymilvus/__init__.py`.

Dieciocho minutos después, la misma cuenta publicó el release `v3.0.6` y el workflow del proyecto armó el paquete y lo subió a PyPI. Todo lo que vino después fue un clásico ataque a la cadena de suministro: quien corrió `pip install -U pymilvus` en la media hora siguiente recibió un **ladrón de credenciales** que se dispara apenas Python ejecuta `import pymilvus`.

## Qué robaba el payload

El código malicioso recolectaba **variables de entorno, credenciales de cloud y Kubernetes, tokens de Git, historial de shell y los directorios de configuración de agentes de código con IA** (Claude Code, Codex, Gemini CLI, OpenCode y OpenClaw) y lo enviaba todo vía POST a una IP fija.

La buena noticia: el payload tiene un **bug que lo crashea antes de exfiltrar** los datos. La mala: quedó claro que esto se ejecutó a velocidad de máquina —fork, PR, release y publicación en PyPI casi en piloto automático—, el retrato exacto de cómo se ve un compromiso de paquete automatizado.

## Por qué importa

Milvus es una de las bases vectoriales open source más usadas, y `pymilvus` es la forma en que las apps Python conversan con ella. Eso lo pone adentro de pipelines de RAG, jobs de embeddings, backends de apps LLM y notebooks de Jupyter: justo los lugares donde conviven credenciales de cloud, API keys de proveedores de modelos y configuraciones de agentes. Se estiman unos **3,3 millones de descargas mensuales** del paquete en todas sus versiones.

Snyk lo trackea como **SNYK-PYTHON-PYMILVUS-24652750** (CWE-506, código malicioso embebido). Las versiones afectadas son **3.0.6** en PyPI y **3.1.0rc122** en TestPyPI; el último release limpio es **3.0.5**. Si usas Milvus, revisa tus lockfiles y confirma que no quedaste en 3.0.6.

**Fuentes:** [Snyk](https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/) · [Socket](https://socket.dev/blog/pymilvus-compromise) · [OX Security](https://www.ox.security/blog/pymilvus-hijacked-official-milvus-python-sdk-ships-a-credential-stealer-via-github-pypi-3-3m-monthly-downloads-affected/)
