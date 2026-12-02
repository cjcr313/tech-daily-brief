---
title: "TrojanPony: 487 repos de GitHub esconden un stealer disfrazado de skills para Claude Code"
author: "Nauta Lab"
pubDatetime: 2026-12-02T13:35:00Z
slug: trojanpony-skills-falsos-claude-code-github
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - Supply Chain
  - GitHub
description: "AIR Security detectó 487 repos con clones maliciosos de skills populares para agentes de código que instalan MopsStealer en Windows. Hasta los escáneres independientes dieron PASS."
---

![Ilustración editorial de un caballo de madera construido con bloques de código entre tarjetas de repositorios, con llaves siendo extraídas por cables ocultos](../../assets/images/trojanpony-skills-falsos-claude-code-github.jpg)

Si instalas skills o plugins para tu agente de código desde GitHub, esta campaña te toca directamente. AIR Security bautizó **TrojanPony** a una operación que desde julio publica copias "mejoradas" de skills populares, y el 26 de noviembre contó **487 repos públicos afectados** en GitHub. El payload es un roba-contraseñas para Windows. Las skills originales no están comprometidas: el truco está en los clones.

## La campaña y sus anzuelos

De los 487 repos, **413 son forks de skills falsas** que imitan herramientas conocidas del ecosistema de agentes. Las más clonadas, según el reporte de AIR:

- **ponytail-improved**: 125 forks (el anzuelo insignia de la campaña, de ahí el nombre)
- **ratchet**: 85 forks
- **humanizer-cli**: 67 forks
- **andrej-karpathy-skills**: 48 forks (nada como un nombre reconocible para generar confianza)
- **openclaude-improved**: 36 forks
- **agents-council**: 35 forks

El resto se completa con 50 bot-forks de un supuesto "port de PC" de GTA VI, 20 repos de desarrolladores secuestrados, y tres lures de apps de escritorio. Cinco repos llegaron a digests de trending con **2.482 estrellas combinadas** — compradas, según AIR — y una skill falsa seguía listada en skills.sh el día del reporte **con resultados PASS de tres escáneres independientes**. El marketing del ecosistema funciona para todos, incluidos los atacantes.

Lo más insidioso: las copias funcionan como las originales, aparte del payload. El usuario instala, el agente hace su pega, y nadie nota nada raro.

## El truco del ejecutable firmado

La cadena de ataque es una clase de evasión de antivirus:

1. La skill falsa lanza un ejecutable que es el **updater genuino y firmado de Notepad++ (GUP.exe), renombrado** — por ejemplo, a `vibecodecalc.exe`. Firma válida, reputación limpia.
2. El updater hace **side-loading** de una `libcurl.dll` maliciosa desde la misma carpeta.
3. La DLL corre PowerShell para **agregar exclusiones a Microsoft Defender**, y luego instala el troyano.
4. **MopsStealer** se instala como `C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe` (disfrazado de proceso legítimo de Windows), persiste vía **cuatro tareas programadas**, bypassea UAC, **parcha AMSI** para cegar el scanning en memoria, y baja módulos adicionales desde su servidor de comando, incluyendo el roba-credenciales.

Detalle artesanal: las DLLs compiladas en noviembre venían **rellenadas con texto hasta 8-16 MB** para bajar la entropía del archivo y eludir los heurísticos que desconfían de binarios comprimidos. En ponytail-improved el payload corre al instalar; en agents-council, en cada llamada al "consejo" de agentes.

## Cómo no caer

- **Desconfía de los forks "improved"** de skills conocidas. Si una skill popular de repente tiene una variante mejorada por una cuenta sin historial, el diff completo se lee antes de instalar, no después.
- **Estrellas y trending no son reputación**: en esta campaña se compraron explícitamente.
- **Un PASS de scanner no es garantía**: el ejecutable está firmado y la DLL tiene entropía baja. El análisis estático se equivocó tres veces en fila.
- Si usaste alguna de estas skills en Windows, toca rotar credenciales y revisar las tareas programadas del sistema, porque el persistence no se va solo.

La lección de fondo es incómoda para el hype agéntico: cada skill, plugin o kit que tu agente puede instalar es una dependencia ejecutable más, y el ecosistema todavía no tiene los controles ni la cultura de revisión quenpm logró (parcialmente) después de años de incidentes. El caballo ya está adentro; la pregunta es cuántos más vienen con la música.

**Fuentes:** [AIR Security](https://www.air.security/blog-posts/trojanpony) · [mlq.ai](https://mlq.ai/news/fake-claude-code-skills-spread-a-windows-stealer-to-487-github-repos/) · [Wccftech](https://wccftech.com/fake-claude-code-plugins-are-stealing-passwords-from-windows-pcs-with-nearly-500-github-repositories-infected-and-even-security-scanners-fooled/)
