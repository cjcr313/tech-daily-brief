---
title: "SPIRE 1.17: el salto de P-256 a P-384 y el camino a la cripto ágil"
author: "Nauta Lab"
pubDatetime: 2026-12-26T12:20:00Z
slug: spire-1-17-cryptoagilidad-post-cuantica
featured: false
draft: false
tags:
  - Seguridad
  - CNCF
  - Open Source
  - Criptografía
description: "SPIRE 1.17 cambia la curva de firma por defecto de P-256 a P-384 y suma ML-DSA post-cuántico: un paso concreto hacia la criptoagilidad en identidad de cargas de trabajo."
---

![Identidad de cargas de trabajo firmada con criptografía post-cuántica entre servicios distribuidos](../../assets/images/2026-12-26-spire-1-17-cryptoagilidad-post-cuantica.jpg)

## ¿Cuándo puedes jubilar un algoritmo de firma?

Esa es la pregunta que abre un post de la comunidad CNCF firmado por Andrés Vega y Ryan Hurst (M42), y la respuesta tiene nombre propio: **SPIRE**, la implementación open source del estándar SPIFFE para identidad de cargas de trabajo.

El argumento es simple pero potente. Mantener una librería te dice cuándo lanzaste el parche de seguridad, pero **no cuándo la última aplicación que la usa lo adoptó**. Y ese desfase es justo lo que define la criptoagilidad: cuántos releases hay que coordinar para migrar de algoritmo.

## De P-256 a P-384, y de ahí a lo post-cuántico

El **21 de diciembre** el proyecto liberó **SPIRE 1.17.0**, que cambió la curva elíptica por defecto para firmar credenciales de trabajo de **P-256 a P-384**. El detalle operativo es importante: si dejaste los defaults, el primer token tras el upgrade puede venir firmado con ES256 y, tras la rotación, con ES384. Si configuraste P-256 explícitamente, SPIRE lo respeta.

¿Y lo post-cuántico? En la versión anterior, **SPIRE 1.16.1**, ya habían añadido soporte para **ML-DSA**, el algoritmo de firma post-cuántico estandarizado por el NIST. El camino queda dibujado: primero mover la base instalada a una curva clásica más fuerte, y después a lo resistente a ordenadores cuánticos.

## La lección: la criptoagilidad se mide en coordinación

El mensaje de fondo es que la criptoagilidad **no es solo un problema criptográfico, es un problema de coordinación**. Si el servicio que recibe los tokens ya acepta ES384 y mantiene al día las claves públicas de SPIRE, **ningún equipo de aplicación tiene que lanzar un release**. Un servicio que solo acepta ES256 parecerá funcionar tras el upgrade... hasta que reciba su primer token ES384 y falle.

**Fuentes:** [CNCF Blog](https://www.cncf.io/blog/2026/12/25/when-can-you-retire-a-signing-algorithm/) · [SPIRE v1.17.0](https://github.com/spiffe/spire/releases/tag/v1.17.0) · [SPIRE v1.16.1](https://github.com/spiffe/spire/releases/tag/v1.16.1)
