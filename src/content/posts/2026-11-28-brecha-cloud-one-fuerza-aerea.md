---
title: "Hackers pusieron un pie dentro de Cloud One, la nube de la Fuerza Aérea de EE.UU."
author: "Nauta Lab"
pubDatetime: 2026-11-28T21:06:00Z
slug: brecha-cloud-one-fuerza-aerea
featured: false
draft: false
tags:
  - Seguridad
  - Cloud
  - Gobierno
description: "Hackers accedieron a funciones de Cloud One, la plataforma cloud que usa la Fuerza Aérea de EE.UU. para soportar a 750.000 militares. Qué se sabe (y qué no) del incidente."
---

![Ilustración editorial de una plataforma cloud militar con una intrusión cruzando su perímetro](../../assets/images/2026-11-28-brecha-cloud-one-fuerza-aerea.jpg)

Federal News Network reportó que intrusos accedieron a la plataforma Cloud One, el entorno de cómputo empresarial de la Fuerza Aérea estadounidense, y la preocupación es seria: la persona familiar con el incidente indica que los atacantes habrían llegado a funciones de la plataforma, incluyendo algunas que requieren acceso administrativo. Duración, autoría y vía de entrada: todo desconocido por ahora.

## Qué se sabe (y qué no)

Poco, y eso es parte de la historia. No está claro cuánto duró el acceso, quiénes fueron ni cómo entraron. La Fuerza Aérea se limitó a declarar que "toma medidas prudentes continuamente" y que sigue evaluando; el portavoz no confirmó qué información pudo ver el atacante ni si el incidente afectó al personal u operaciones.

Lo confirmado: los atacantes habrían tenido alcance sobre funciones de Cloud One, con nivel administrativo incluido. En una plataforma que concentra tanta misión, ese solo dato ya justifica el ruido.

## Qué es Cloud One (y por qué pesa)

Cloud One existe desde 2017 como el hub de servicios cloud de la Fuerza Aérea: la idea era conectar aplicaciones de misión a una de cuatro nubes comerciales (AWS, Microsoft Azure, Google, entre otras) y modernizar bases de datos y software dispersos. Hoy soporta de forma continua a unos 750.000 warfighters y aloja infraestructura de personal y sueldos, logística y mantenimiento de la Fuerza Aérea y la Fuerza Espacial.

La historia contractual también es parte del contexto: Leidos lanzó el programa como contratista principal, lo perdió ante SAIC en 2020, y a fines del año pasado recuperó el mando con "Cloud One Next", un contrato de cinco años por hasta US$455 millones. SAIC protestó el premio. O sea: la plataforma crítica cambia de manos mientras el riesgo se acumula.

No es la primera voz de alarma. Nicolas Chaillan, ex jefe de software de la Fuerza Aérea, dijo en su momento que la plataforma "nunca avanzó a la velocidad de la amenaza" y criticó métodos de acceso menos seguros que los que recomendaba: "Los atacantes se mueven a velocidad de máquina mientras los defensores llenan formularios".

## La lectura para cualquier plataforma

Más allá del contexto militar, el patrón es reconocible: una plataforma única que concentra autenticación, administración y datos de decenas de sistemas críticos es un riesgo concentrado. Cuando el atacante entra con credenciales administrativas, la segmentación interna y la detección de comportamiento anómalo pasan a ser lo único que queda entre un incidente contenido y uno histórico. Cloud One es el recordatorio a escala máxima de algo que vale para tu clúster de producción: el perímetro exterior es la mitad del trabajo; la otra mitad es qué pasa cuando ya están adentro.

**Fuentes:** [Federal News Network](https://federalnewsnetwork.com/air-force/2026/11/hackers-breach-air-forces-cloud-one-computing-environment/)
