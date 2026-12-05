---
title: "«Ya no es un simulacro»: ocho gigantes tech piden migrar ya a criptografía post-cuántica"
author: "Nauta Lab"
pubDatetime: 2026-12-03T13:14:00Z
slug: gigantes-tech-piden-migracion-post-cuantica
featured: false
draft: false
tags:
  - Seguridad
  - Criptografía
  - IA
description: "Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle respaldan la guía de EE. UU. que urge acelerar la migración a los estándares PQC de NIST tras el hallazgo de la semana."
---

![Ilustración editorial de un candado que se transforma en una cerradura de rejilla cristalina mientras ocho emblemas se pasan una llave brillante](../../assets/images/gigantes-tech-piden-migracion-post-cuantica.jpg)

La saga criptográfica de la semana acaba de escalar de rumores a política industrial. Después de los papers de Anthropic sobre la debilidad teórica en los estándares post-cuánticos — que revisamos acá mismo — llegó la respuesta coordinada: **Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle publicaron una declaración conjunta** respaldando la guía del gobierno de EE. UU. que pide a las organizaciones migrar cuanto antes a la criptografía post-cuántica de NIST. The Guardian lo resumió con la frase que ya circula por todos lados: *esto ya no es un simulacro*.

## Qué dice la declaración

El texto es corto y directo: las ocho empresas **apoyan fuertemente** la guía emitida por el gobierno de EE. UU. que urge a las organizaciones a moverse a los algoritmos de los estándares PQC de NIST y **acelerar la migración lo antes posible**, y se comprometen a ayudar a organizaciones y gobiernos a implementar el cambio a través de internet. Nada de tecnicismos evasivos: el mensaje es agenda, plata y prioridad.

La guía que respaldan llegó tras el hallazgo de Anthropic, y la cobertura lo dejó claro: *"No estamos condenados, los investigadores actuaron con responsabilidad y hay tiempo antes de que existan técnicas potenciales, pero esto ya no es un simulacro"*, resumió uno de los expertos citados por la prensa. Traducción: RSA sigue en pie, el ataque teórico requiere más qubits que átomos hay en el universo observable — pero el margen de comodidad se acabó.

## Por qué ahora

Los estándares en cuestión — **ML-KEM** para establecer conexiones seguras y **ML-DSA** para firmas — ya se despliegan en híbrido por los grandes proveedores desde hace un par de años. Lo nuevo es el empuje: cuando ocho empresas que mueven la mayoría del tránsito de internet hablan al mismo tiempo, no es una recomendación, es una señal de mercado. Y ojo con el detalle incómodo: la debilidad encontrada estaba justamente en la estructura repetida de estos esquemas, por eso la conversación ya incluye diversificar familias criptográficas en vez de apostar todo a una sola.

## Qué hacer si te toca operar

Nada de pánico, pero tampoco letargo:

- **Inventario cripto**: certificados, claves TLS, firmas de software, VPN. No puedes migrar lo que no sabes que tienes.
- **Cripto-agilidad**: capacidad de rotar algoritmos sin reescribir la aplicación. Si tu stack tiene algoritmos incrustados en el código, ese es tu primer refactor.
- **Híbrido ya**: los esquemas híbridos (clásico + ML-KEM) ya son estándar de facto en los grandes proveedores; adoptarlos temprano es el camino de menor riesgo.

La migración completa a post-cuántico se medirá en años, igual que TLS 1.3. La diferencia es que ahora el cronómetro lo están mirando los bancos centrales — y el Parlamento británico ya preguntó primero.

### Update: 5 de diciembre de 2026 — Anthropic y OpenAI confirman hallazgos separados y adelantan su migración a 2027

Hoy **Anthropic y OpenAI publicaron una declaración conjunta** que aclara el origen real del alerta emitido esta semana por la NSA y CISA. Según ambos laboratorios, mientras probaban modelos aún no liberados en los últimos meses, investigadores de **ambas compañías encontraron por separado debilidades en parte de la criptografía actual que protege internet** — fallas matemáticas que siempre existieron en esos esquemas.

Dos precisiones críticas de la declaración conjunta:
- Los hallazgos **no están relacionados con los papers recientes de Anthropic sobre criptografía de retículas (*lattices*)** ni afectan a los **estándares post-cuánticos de NIST**, que operan bajo principios matemáticos distintos y tampoco representan una amenaza pública inmediata.
- Ambos laboratorios reportaron los descubrimientos en privado al gobierno estadounidense (lo que detonó el aviso del 2 de diciembre) y **adelantaron su propia migración interna hacia criptografía post-cuántica para la primera mitad de 2027**, con sus sistemas críticos migrando antes. Además, restringieron el acceso a los métodos descubiertos, endurecieron la seguridad sobre sus modelos más capaces y reforzaron salvaguardas para evitar que modelos comerciales o internos ayuden a desarrollar ataques contra la criptografía desplegada hoy.

**Fuentes:** [OpenAI PQC](https://openai.com/index/joint-statement-post-quantum-cryptography/) · [Anthropic Joint Statement](https://www.anthropic.com/news/joint-statement-cryptography) · [OpenAI Joint Statement](https://openai.com/index/joint-statement-recent-advances-cryptography/) · [The Guardian](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption) · [CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
