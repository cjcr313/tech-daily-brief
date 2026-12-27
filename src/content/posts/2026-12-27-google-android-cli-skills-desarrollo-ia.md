---
title: "Android CLI y Skills: Google apuesta por el desarrollo Android asistido por agentes de IA"
author: "Nauta Lab"
pubDatetime: 2026-12-27T21:00:00Z
slug: google-android-cli-skills-desarrollo-ia
featured: false
draft: false
tags:
  - IA
  - DevOps
  - Android
  - Google
description: "Google expande el Android CLI y su repositorio de skills para desarrollo Android asistido por IA: previews de Compose, Crashlytics, perfiles y plugins para Codex y Claude Code."
---

![Un agente de IA integrado a una herramienta de línea de comandos sobre un smartphone Android](../../assets/images/2026-12-27-google-android-cli-skills-desarrollo-ia.jpg)

## Un CLI pensado para agentes

Google amplió el **Android CLI** y su **repositorio de skills** para que los agentes de IA puedan trabajar con la toolchain de Android sin tanto ensayo y error. La idea de fondo es simple: los modelos no están entrenados con los últimos cambios de API ni de plataforma, y los skills los aterrizan con guías oficiales y evaluadas desde developer.android.com.

Entre las capacidades nuevas del CLI destacan el renderizado de **previews de Jetpack Compose** (exportar a PNG sin IDE ni emulador), la integración con **Firebase Crashlytics** para traer crashes, ANRs, stack traces y heap dumps, el descubrimiento y reserva de dispositivos remotos, interacción de UI por gestos, **perfiles de rendimiento** y análisis de artefactos APK/AAB/AAR/JAR con menos consumo de tokens.

## Plugins para los agentes de moda

El Android CLI ahora está disponible como **plugin oficial para Google Antigravity, Claude Code y OpenAI Codex**, lo que lo mete de lleno en los flujos de desarrollo asistido por IA que ya se usan en producción.

Del lado de los skills, Google sumó y actualizó guías para seguridad de permisos y JNI, optimización de rendimiento en Jetpack Compose, migración de iOS a Android, Wear OS, Glance, Android XR y ML Kit GenAI. El skill de rendimiento de Compose ya lo usan los equipos de **Google Photos y Google Health** para cazar scopes de invalidación y escrituras al revés que disparan recomposiciones innecesarias.

Un detalle que levanta cejas: el acceso a Crashlytics entrega reportes que pueden incluir identificadores de usuarios, así que varios ya piden controles de acceso más estrictos para esa integración.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/android-cli-skills-updates/) · [Android Developers](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling)
