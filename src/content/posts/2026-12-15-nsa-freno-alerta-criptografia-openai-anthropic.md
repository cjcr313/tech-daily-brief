---
title: "La NSA retrasó por semanas la alerta de OpenAI y Anthropic sobre un fallo en la criptografía del internet"
author: "Nauta Lab"
pubDatetime: 2026-12-15T21:00:00Z
slug: nsa-freno-alerta-criptografia-openai-anthropic
featured: false
draft: false
tags:
  - Seguridad
  - IA
  - OpenAI
  - Anthropic
  - Criptografía
description: "Más de 200 criptógrafos firmaron una carta abierta: la coordinación con la NSA habría retrasado hasta siete semanas la alerta de OpenAI y Anthropic sobre una debilidad en la criptografía de curva elíptica."
---

![Un candado agrietado rodeado de nodos neuronales y símbolos matemáticos sobre un fondo de azul profundo](../../assets/images/nsa-freno-alerta-criptografia-openai-anthropic.jpg)

La saga de la criptografía y la IA sumó un capítulo incómodo para Washington. Según un reporte de Axios, la coordinación con el gobierno de Estados Unidos —en particular con la NSA— retrasó entre seis y siete semanas la advertencia que OpenAI y Anthropic debían darle a la industria sobre una debilidad que sus modelos de IA encontraron en la criptografía que protege el internet.

## El hallazgo que encendió las alarmas

A principios de diciembre, OpenAI y Anthropic confirmaron en un comunicado conjunto que, mientras probaban modelos aún no lanzados, sus investigadores encontraron debilidades de forma independiente en la matemática que sostiene parte de la criptografía usada en la web, la mensajería y las transacciones bancarias. Según The New York Times, el hallazgo apunta a un ataque matemático contra la criptografía de curva elíptica (ECC).

El problema no es un bug de software: es una falla en la matemática subyacente. Eso es grave, porque si alguien logra abaratar el cálculo de la clave privada a partir de la pública, puede descifrar comunicaciones, suplantar sitios y falsificar firmas digitales. Y, según las fuentes citadas, explotar la debilidad no requiere una computadora cuántica.

La NSA ya había pedido acelerar la migración a criptografía post-cuántica, y Anthropic reaccionó con salvaguardas: prohibió usar Claude para desarrollar nuevos ataques contra la criptografía ampliamente usada. La restricción ya está activa en Claude Opus 5.5, Fable 5.2 y Mythos 5.2, con un impacto estimado en menos del 0,006% de las sesiones.

## La demora que cuestiona a la NSA

Acá está la polémica. Según Axios, los laboratorios reportaron "oportunamente" su hallazgo al gobierno, pero la coordinación con las agencias demoró el briefing a la industria. Algunos expertos externos recién se enteraron el 23 de noviembre, y los representantes de las grandes tecnológicas fueron informados el 2 de diciembre en las oficinas de Anthropic. Para entonces el reloj ya corría: Dario Amodei, CEO de Anthropic, dijo en "60 Minutes" que si ellos hicieron el descubrimiento, los laboratorios chinos están a unos seis meses de lograrlo también.

La NSA defendió su rol asegurando que su cooperación busca proteger los avances tecnológicos estadounidenses, no obstruirlos, y su director, el general Joshua Rudd, afirmó que servicios de inteligencia extranjeros están apuntando activamente a los modelos, la investigación y los empleados de estas empresas. Pero la comunidad criptográfica no compró del todo el relato: históricamente desconfía de una agencia que tiene la doble misión de proteger sistemas y espiar adversarios.

## La carta abierta de más de 200 criptógrafos

El malestar se materializó en una carta abierta firmada por más de 200 investigadores en criptografía y seguridad, incluyendo a los creadores de algunas de las tecnologías de cifrado más usadas del mundo. El pedido es directo: que OpenAI y Anthropic aflojen las nuevas restricciones para usar sus modelos en el estudio de debilidades del cifrado.

El argumento de fondo es de manual: la criptografía siempre se fortaleció con investigación abierta y revisión por pares, y estos hallazgos llevan poca o ninguna revisión independiente. Christopher Soghoian, exasesor de privacidad del senador Ron Wyden, lo resumió con filo: "El secretismo, el pánico y la especulación es lo que hizo de esto noticia mundial, no los hallazgos en sí".

**Fuentes:** [Axios](https://www.axios.com/2026/12/14/cryptographers-open-letter-openai-anthropic) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/) · [OpenAI — comunicado conjunto](https://openai.com/index/joint-statement-recent-advances-cryptography/)
