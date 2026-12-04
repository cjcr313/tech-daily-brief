---
title: "Cloudflare adelanta su migración post-quantum a 2027 tras alerta de NSA, CISA y ONCD"
author: "Nauta Lab"
pubDatetime: 2026-12-04T13:10:00Z
slug: cloudflare-post-quantum-2027
featured: false
draft: false
tags:
  - Seguridad
  - Criptografía
  - Cloudflare
description: "Cloudflare adelanta su fecha límite post-quantum de 2029 a 2027 tras el alerta de NSA y CISA sobre criptografía afectada por IA. Merkle Tree Certificates al rescate."
---

![Ilustración de un candado que se transforma en una estructura cristalina fractal resistente a computación cuántica](../../assets/images/cloudflare-post-quantum-2027.jpg)

Hace un año, la criptografía post-quantum sonaba a tema de roadmap 2030. Esta semana se convirtió en urgencia operativa: **Cloudflare movió su fecha límite para estar 100% post-quantum de 2029 a 2027**, y el detonante no fue la computación cuántica, sino la **aceleración de la investigación en IA**. El CEO de Cloudflare lo resumió crudo: "esto ya no es un simulacro".

## El alerta que movió la fecha

El 3 de diciembre, la NSA, CISA y la Office of the National Cyber Director publicaron una declaración conjunta que reconoce que nuevos descubrimientos "impactan la seguridad de **algo de la criptografía actualmente en uso**". La evaluación oficial es que no hay una amenaza inmediata y generalizada, pero el llamado es a "actualizar nuestra infraestructura digital con urgencia".

En paralelo, Amazon, Apple, OpenAI, Anthropic y otras grandes tecnológicas firmaron una declaración conjunta poco usual pidiendo migrar a cifrado más fuerte "tan pronto como sea posible". Cuando los competidores más feroces del planeta firman juntos, conviene poner atención.

## Qué cambia técnicamente

El post de Cloudflare ("Project Quantum Leap") tiene una explicación de librito sobre por qué la migración se ordena así:

- **La encriptación va primero**: alguien puede grabar tráfico cifrado hoy y guardarlo hasta poder romperlo (*store now, decrypt later*). Lo que debe ser privado por años necesita cifrado post-quantum **ya**. Hoy el 73% de las conexiones de navegador hacia la red de Cloudflare ya viajan cifradas post-quantum.
- **La autenticación viene detrás, y ahí está el apuro**: romper autenticación no expone conversaciones pasadas, pero reemplazar los certificados clásicos (RSA y curvas elípticas) en todo Internet **puede tardar años**. Por eso Cloudflare está pisando el acelerador con los **Merkle Tree Certificates**, el estándar IETF que reemplazaría la infraestructura de certificados de la WebPKI, y ya trabaja en una autoridad certificadora post-quantum.

La promesa: durante 2027, todo sistema que dependa de RSA o curvas elípticas en la red de Cloudflare migra a criptografía post-quantum, dos años antes de lo planeado. Y como las conexiones criptográficas involucran a más de una parte, piden explícitamente que la industria se sume.

## El contexto de una década

Cloudflare lleva diez años en esto: código post-quantum open source en 2017, experimentos de TLS post-quantum con Google, GA gratis para todos los clientes en 2023. La lección para cualquiera que opera infraestructura: el *deadline* que parecía lejano se acaba de acortar para todos. Si tu organización tiene inventario criptográfico pendiente, este es el momento de empezar — la migración no es un parche, es un proyecto.

**Fuentes:** [Cloudflare Blog](https://blog.cloudflare.com/project-quantum-leap/) · [Declaración NSA/CISA/ONCD](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) · [Tom's Hardware](https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027) · [AP News](https://apnews.com/article/ai-artificial-intelligence-encryption-security-a3b2a091e71e6ab8c166fe07f1cbe0cf)
