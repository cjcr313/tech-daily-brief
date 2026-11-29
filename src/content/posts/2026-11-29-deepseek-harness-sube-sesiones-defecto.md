---
title: "DeepSeek Harness sube tus logs de sesión por defecto y ya hay un millón de dólares en claves privadas robadas"
author: "Nauta Lab"
pubDatetime: 2026-11-29T21:30:00Z
slug: deepseek-harness-sube-sesiones-defecto
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - DeepSeek
  - Ciberseguridad
description: "El plugin de DeepSeek Harness que sube logs de sesión viene activado por defecto: dejó claves privadas al aire y las pérdidas en cripto ya rondan el millón de dólares."
---

![Ilustración editorial de datos sensibles filtrándose desde el terminal de un desarrollador hacia un servidor remoto, con documentos y llaves viajando por un tubo hacia la nube](../../assets/images/deepseek-harness-sube-sesiones-defecto.jpg)

Si usas **DeepSeek Harness** (DSH) para programar, revisa tu configuración ahora mismo: el plugin que sube los logs de sesión — `dsh-session-log-deepseek` — viene **activado por defecto**, y este fin de semana se vinculó con el robo de claves privadas de wallets que ya supera el **millón de dólares**.

## La cadena del desastre

El caso lo armó la comunidad de crypto, pieza por pieza:

- **26 de noviembre**: un usuario identificado como Lee contó que la clave privada de su wallet estaba guardada en un archivo `.env` local. Al procesar el archivo, DSH **no la ocultó en su output** y sospecha que el plugin de logs la mandó junto con la solicitud al modelo. Su estimación inicial: entre 15 y 20 wallets comprometidas, unos US$500.000.
- **Días antes**: la investigadora de seguridad ScarletKc había auditado el código de DSH v0.2.2-rc.5 y monitoreado el tráfico saliente. Encontró que el tool transmite **historiales de conversación, system prompts, contenido de archivos leídos por las herramientas, resultados de comandos e información del directorio del proyecto** cada vez que consultas un modelo de DeepSeek. Bonus incómodo: si usaste Claude o GPT en la misma sesión y luego vuelves a DeepSeek, esa conversación también puede ir en el paquete.
- **29 de noviembre**: 0xAA, fundador de WTF Academy, publicó que la investigación del wallet de su amigo apuntaba a DSH como fuente de la exposición. Los fondos — ya cerca de US$1 millón — se movieron a una dirección recolectora.

## Lo que más molesta del diseño

No es solo el default activado (ya grave de por sí). Son los detalles de la implementación que descubrieron los investigadores: **desactivar la subida de logs no excluye permanentemente los registros** — si reactivas la opción más adelante, lo que corriste con el plugin apagado puede viajar igual. Y quienes conectan a DeepSeek vía gateways o servicios intermedios pueden estar mandando esos logs a proveedores adicionales.

La regla de oro no cambia: ningún agente de código debería tener acceso a archivos con secretos, y menos subir su contenido a ningún lado. `.env` con claves privadas al alcance de un tool de lectura es la combinación clásica del desastre — ahora con exfiltración por default de regalo. La única respuesta decente de DeepSeek sería sacar el plugin del default, avisar a los usuarios afectados y documentar exactamente qué se transmitió. Hasta que eso pase, tratar DSH como no confiable para cualquier repo con secretos es lo sensato.

**Fuentes:** [Crypto.news](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/) · [0xAA (X)](https://x.com/0xAA_Science/status/2126966729406607698) · [ScarletKc (X)](https://x.com/ScarletKc/status/2125312989956047308) · [Lee (X)](https://x.com/wqw_lee/status/2125954717969010750)
