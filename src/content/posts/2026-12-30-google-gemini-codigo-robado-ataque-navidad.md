---
title: "Google confirma robo de código de Gemini 4 en un ataque de Navidad"
author: "Nauta Lab"
pubDatetime: 2026-12-30T13:00:00Z
slug: google-gemini-codigo-robado-ataque-navidad
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - Google
description: "Atacantes robaron código de Gemini 4 Hydrogen y Carbon explotando una credencial de empleado en un entorno de pruebas. Sin datos de clientes, pero con investigación en curso."
---

![Ilustración editorial de un candado digital y servidores protegiendo el código de modelos de IA de Google](../../assets/images/2026-12-30-google-gemini-codigo-robado-ataque-navidad.jpg)

Google confirmó este martes un incidente que enfría la Navidad tecnológica: durante el **24 y 25 de diciembre**, atacantes accedieron a un **entorno de pruebas aislado** y exfiltraron código de dos de sus modelos de IA más usados, **Gemini 4 Hydrogen** y **Gemini 4 Carbon**.

## Qué pasó y qué se llevaron

El vector fue clásico y doloroso: una **vulnerabilidad ligada a una credencial de empleado**. Con eso, los intrusos entraron al entorno de testing en la nube y se llevaron copias del código de ambos modelos, que son públicos.

Google fue enfático en lo que *no* pasó: no hay señales de manipulación de modelos, de participación de insiders, ni de acceso a datos de clientes, usuarios o de entrenamiento. Tampoco hay indicios de que tocaran los modelos no lanzados de próxima generación.

## El contexto: una campaña, no un caso aislado

La empresa enmarcó el ataque como parte de una serie de intentos —la mayoría fallidos— por **acceder, destilar o exfiltrar código de modelos de IA** de Google y de otras compañías. La respuesta, dicen, combina detección automatizada, muestreo anti-destilación y aplicación rápida de controles de cuenta, sobre el **Secure AI Framework (SAIF)**.

El incidente ya escaló a lo formal: Google lo reportó al regulador vía un **8-K ante la SEC**. Aunque ni el blog ni el formulario detallan cuánto código se llevó ni su sensibilidad, el mensaje queda claro: en la carrera por la IA, el espionaje industrial contra los modelos ya es parte del paisaje. Y las credenciales de empleados siguen siendo la puerta de entrada favorita.

**Fuentes:** [Google Blog](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) · [The Stack](https://www.thestack.technology/hackers-make-off-with-googles-gemini-model-code-in-christmas-attack/) · [SEC 8-K](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)
