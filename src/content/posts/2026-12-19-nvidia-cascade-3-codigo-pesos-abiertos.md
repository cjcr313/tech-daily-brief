---
title: "NVIDIA libera Cascade-3, su modelo de código agéntico con pesos abiertos"
author: "Nauta Lab"
pubDatetime: 2026-12-19T20:00:00Z
slug: nvidia-cascade-3-codigo-pesos-abiertos
featured: false
draft: false
tags:
  - IA
  - NVIDIA
  - Open Source
  - DevOps
description: "NVIDIA publica los pesos de Nemotron-Labs Cascade-3, un MoE de 30B parámetros enfocado en código agéntico, terminal y tareas de ingeniería de software."
---

![Un circuito con engranajes y líneas de código flotando, representando un modelo de IA que escribe software, ilustración tech editorial](../../assets/images/2026-12-19-nvidia-cascade-3-codigo-pesos-abiertos.jpg)

## Un modelo de código con pesos a la vista

NVIDIA presentó **Nemotron-Labs Cascade-3**, su modelo de código agéntico, y lo publicó con **pesos abiertos y sin gating** en Hugging Face. Es un **mixture-of-experts (MoE) de 30 mil millones de parámetros** con solo **3 mil millones activados** por inferencia, post-entrenado desde la base `NVIDIA-Nemotron-3-Nano-30B-A3B`.

El foco no es solo generar código: Cascade-3 está pensado para **tareas de terminal e ingeniería de software**, front-end, ciberseguridad y hasta creación 3D. NVIDIA lo describe como "best-in-class" en capacidades agénticas, aunque vale aclarar que por ahora es un claim de la compañía, no un resultado independiente.

## Cómo lo entrenaron

Según NVIDIA, el entrenamiento escaló a **casi un millón de entornos y tareas combinados**, usando **Cascade RL** y destilación on-policy multi-dominio. El model card confirma que Cascade-2 usó la misma base, dejando clara la línea evolutiva del proyecto.

El detalle pendiente: la compañía prometió un **reporte técnico** con los detalles de datos y entrenamiento que todavía no publica. Por ahora, los pesos están disponibles para inspección y uso en el repo público de Hugging Face.

**Fuentes:** [NVIDIA Research](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3) · [Hugging Face](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) · [Superpower Daily](https://superpowerdaily.com/posts/nvidia-releases-cascade-3-coding-ai-with-publicly-accessible-model-weights)
