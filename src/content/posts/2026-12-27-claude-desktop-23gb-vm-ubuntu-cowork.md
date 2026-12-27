---
title: "Claude Desktop esconde 23,6 GB en tu Mac: 19 GB son una VM de Ubuntu para el modo Cowork"
author: "Nauta Lab"
pubDatetime: 2026-12-27T13:00:00Z
slug: claude-desktop-23gb-vm-ubuntu-cowork
featured: false
draft: false
tags:
  - IA
  - DevOps
  - Seguridad
description: "Una auditoría reveló que Claude Desktop guarda 23,6 GB en macOS: 19 GB son una máquina virtual de Ubuntu para el modo Cowork, con solo unos 318 MB de trabajo real del usuario."
---

![Claude Desktop como gestor de infraestructura local: una máquina virtual de Ubuntu de 19 GB corriendo en macOS para el modo Cowork](../../assets/images/2026-12-27-claude-desktop-23gb-vm-ubuntu-cowork.jpg)

Giorgio Natili, Head of AI Engineering en ISSNAF, estaba buscando cómo reutilizar instrucciones y configuraciones de MCP entre herramientas cuando se topó con algo inesperado: **más de 23,6 GB de datos** dentro de `~/Library/Application Support/Claude` en macOS. De eso, unos 19 GB son una máquina virtual completa de Ubuntu 22.04 LTS ARM64 que Claude Desktop baja silenciosamente para su modo **Cowork**.

## De chat a gestor de infraestructura local

El hallazgo ilustra un cambio de fondo: los clientes de escritorio de IA ya no son simples envoltorios de UI, sino **gestores de infraestructura local**. Cowork no usa sandboxes remotos ni contenedores: levanta una workstation virtual persistente sobre el hipervisor `Virtualization.framework` de Apple.

El audit dividió la carpeta en cuatro capas con perfiles muy distintos:

- **Identidad criptográfica**: IDs de dispositivo, cachés de tokens OAuth y link keys (nunca portables).
- **Binarios de runtime**: el bundle de 19 GB de la VM y los builds de Claude Code (617 MB), infraestructura regenerable.
- **Datos de sesión**: historial, skills y notas de memoria (~1,8 GB), lo único realmente irremplazable.
- **Estado de Chromium**: perfiles del navegador de preview (1,1 GB) y cachés (~867 MB).

Dentro de la VM hay una estación de trabajo preconfigurada: Python 3.10, Node 22, Ruby, TypeScript, ffmpeg, git, pandoc, ImageMagick, ripgrep, jq y librerías como pandas, numpy y OpenCV. El aislamiento se apoya en cuatro capas anidadas: hipervisor, sandbox bubblewrap por sesión, filtrado syscall con seccomp BPF y el runtime del agente.

## Los números que duelen

La red sale por un proxy con allowlist que solo permite tres destinos —la API de Anthropic, PyPI y npm—, bloqueando todo lo demás (DNS incluido). Un MITM interno valida los tokens OAuth para que las credenciales jamás lleguen al guest.

El bundle aloja dos imágenes de disco de 10 GB: un rootfs base y un `sessiondata.img` mutable. Ahí viene lo curioso: de ~6,1 GB de datos vivos en el disco de sesión, la gran mayoría era basura de paquetes reinstalables. Una sola sesión de transcripción dejó 3,8 GB de librerías CUDA/PyTorch. **El trabajo real del usuario —scripts, análisis, PDFs, decks— sumaba ~318 MB en 1.655 archivos**, cerca del 3% del disco asignado.

Otra trampa: borrar `rootfs.img` no es permanente. En la siguiente tarea de Cowork, la app lo reconstruyó desde su seed comprimido y terminó ocupando **9,8 GB** (más que los 7,4 GB originales), con otros ~1,2 GB de caché de pre-stage al lado.

Natili publicó un lector ext4 en Python puro para recuperar artefactos sin bootear la VM y generar un "context pack" de 661 KB en Markdown con el resumen de cada sesión. La lección para equipos: revisen qué está guardando el agente en disco antes de que el disco se los coma.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/claude-local-machine/)
