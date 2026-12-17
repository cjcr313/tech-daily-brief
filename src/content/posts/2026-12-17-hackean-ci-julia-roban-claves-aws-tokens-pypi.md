---
title: "Hackean el CI del lenguaje Julia y roban claves de AWS y tokens de PyPI"
author: "Nauta Lab"
pubDatetime: 2026-12-17T13:00:00Z
slug: hackean-ci-julia-roban-claves-aws-tokens-pypi
featured: false
draft: false
tags:
  - Seguridad
  - DevOps
  - Open Source
  - Supply Chain
description: "Atacantes vulneran los sistemas de CI del lenguaje Julia y roban cuatro claves de AWS y dos tokens de PyPI. Es la segunda brecha de este tipo en el proyecto."
---

![Candado roto sobre tuberías de integración continua con íconos de nube y paquetes de código](../../assets/images/hackean-ci-julia-roban-claves-aws-tokens-pypi.jpg)

## Qué pasó

Los mantenedores del **lenguaje de programación Julia** revelaron el 16 de diciembre una nueva brecha en sus sistemas de integración continua (CI). Los atacantes se llevaron **credenciales vivas**: cuatro claves de acceso de **AWS** y dos tokens de publicación de **PyPI**, además de otros secretos del entorno de build.

No es la primera vez. Esta es la **segunda brecha de CI** que sufre el proyecto: según los reportes, los atacantes reutilizaron una **clave de sellado (sealing key)** que ya había quedado comprometida en el incidente de mayo. Eso permitió volver a acceder a los secretos del pipeline.

## El detalle que importa

Los dos tokens de PyPI robados estaban activos y daban acceso a las cuentas **enzyme-ad** y **enzyme-jax**, dos paquetes que se distribuyen desde el registro oficial de Python. En el peor escenario, eso habría permitido a los atacantes publicar **versiones maliciosas** de esos paquetes y distribuirlas como si fueran legítimas.

Los mantenedores reaccionaron rápido: **revocaron las claves y tokens comprometidos** y emitieron un aviso de seguridad aclarando que **los usuarios finales no necesitan tomar ninguna acción**. El golpe, de todas formas, vuelve a poner el foco en un punto que la industria conoce pero subestima: el **CI/CD se convirtió en un objetivo preferente** para los atacantes, porque ahí se concentran secretos de nube, registros de paquetes y firma de releases.

El patrón es el mismo que ya vimos con otros proyectos grandes: no atacan el código del lenguaje, atacan **la cadena de suministro que lo publica**. Y en un ecosistema donde un solo paquete comprometido puede propagarse a miles de proyectos downstream, ese es el eslabón más barato y más rentable de romper.

**Fuentes:** [The Hacker News](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html) · [Aviso oficial en Discourse de Julia](https://discourse.julialang.org/t/security-advisory-no-user-action-required-wide-scale-compromise-of-ci-secrets/143871) · [CryptoBriefing](https://cryptobriefing.com/julia-programming-language-ci-breach-aws-keys/)
