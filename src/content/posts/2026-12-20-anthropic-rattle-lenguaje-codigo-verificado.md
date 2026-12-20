---
title: "Anthropic libera Rattle, el lenguaje donde el código viaja con su prueba matemática"
author: "Nauta Lab"
pubDatetime: 2026-12-20T21:40:00Z
slug: anthropic-rattle-lenguaje-codigo-verificado
featured: false
draft: false
tags:
  - IA
  - Open Source
  - Seguridad
  - DevOps
description: "Anthropic liberó Rattle, un lenguaje estilo Rust con tipos dependientes donde el código viaja con su prueba matemática verificada hasta el bytecode x86."
---

![Lenguaje de programación con pruebas matemáticas verificadas encadenadas desde el código fuente hasta el bytecode de la máquina](../../assets/images/anthropic-rattle-lenguaje-codigo-verificado.jpg)

## Un lenguaje donde el código viaja con su prueba

Anthropic liberó en GitHub **Rattle**, un lenguaje de programación estilo Rust, **con tipos dependientes**, pensado para que el código venga acompañado de su **prueba matemática de corrección**. La gracia: esa prueba no se queda en la superficie, sino que se **verifica hasta el bytecode de la máquina (x86)**.

En pocos días pasó los **10.000 stars** en GitHub, un número notable para un proyecto de este calibre. El repo ya muestra demostraciones potentes: un **zlib verificado ~1.5x más rápido que libdeflate**, más de **230.000 teoremas de Mathlib comprobados** y hasta **Linux arrancando** sobre componentes verificados.

## Qué resuelve (y qué no, todavía)

La promesa de Rattle es atacar un problema viejo: **¿cómo confiar en código crítico —y peor, en código escrito por IA— sin auditar línea por línea?** Si la máquina verifica la prueba y el humano solo lee el contrato, la confianza deja de depender de la revisión manual.

Anthropic lo viene probando para **código generado por IA**, que es justamente donde más duele la falta de garantías. Eso sí, la propia documentación advierte: **Rattle no está auditado en seguridad**, así que todavía no es para desplegar ni para verificar código no confiable o malicioso. Es investigación seria, no un producto terminado.

## La señal para el resto

Que un laboratorio de IA invierta en un lenguaje con verificación formal no es un capricho. Es una apuesta por hacer que el código salido de modelos sea *demostrablemente* correcto, no solo plausible. En un mundo donde cada vez más software lo escribe una máquina, herramientas como Rattle pueden ser el contrapeso técnico a la confianza ciega.

**Fuentes:** [GitHub — anthropics/rattle](https://github.com/anthropics/rattle) · [MLQ.ai](https://mlq.ai/news/anthropic-open-sources-rattle-a-rust-like-language-for-verified-code/)
