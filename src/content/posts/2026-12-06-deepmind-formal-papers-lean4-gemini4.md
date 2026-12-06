---
title: "Google DeepMind libera 27.940 papers formalizados en Lean 4 generados por Gemini 4"
author: "Nauta Lab"
pubDatetime: 2026-12-06T21:00:00Z
slug: deepmind-formal-papers-lean4-gemini4
featured: false
draft: false
tags:
  - IA
  - Open Source
  - Investigación
description: "DeepMind publicó Formal Papers y PaperLib bajo Apache-2.0: 27.940 demostraciones matemáticas en Lean 4 generadas autónomamente por Gemini 4."
---

![Ilustración editorial de teoremas matemáticos y estructuras lógicas conectadas por nodos luminosos en un entorno de código formal](../../assets/images/deepmind-formal-papers-lean4-gemini4.jpg)

Google DeepMind acaba de soltar un repositorio pesado para el mundo de la verificación formal y la IA científica: **Formal Papers** y **PaperLib**, liberados bajo licencia Apache-2.0 sobre **Lean 4**. No es un juguete académico; hablamos de **55.174 archivos de librería compartida** acompañados de **27.940 formalizaciones independientes** de papers publicados entre 2004 y 2026, todas generadas de manera autónoma por **Gemini 4** y sin un solo `sorry` pendiente en el código compilado.

## Qué trae exactamente el repositorio

El proyecto se divide en repositorios anuales (`formal-papers-2004` hasta `formal-papers-2026`) que empaquetan resultados matemáticos de distintas áreas en un formato verificable por máquina. Para que el árbol de dependencias no explote cuando un paper se apoya en un resultado clásico o aún no demostrado en Lean, DeepMind introdujo una etiqueta especial: `@[megatheorem]`, que marca axiomas o teoremas pilar pendientes de prueba completa.

Esto permite que la comunidad pueda compilar, auditar y extender demostraciones reales sin tener que reconstruir desde cero toda la matemática previa. En términos prácticos, convierte décadas de PDFs estáticos en un grafo de conocimiento vivo y verificable por compilador.

## El asterisco importante de la auto-formalización

DeepMind fue transparente con la letra chica: aunque el código Lean compile sin `sorry`, **las declaraciones auto-formalizadas pueden divergir del sentido original del paper informal**. Es el clásico problema de traducción entre lenguaje natural (o LaTeX ambiguo) y lógica estricta de tipos. Un modelo puede demostrar con éxito una versión ligeramente distinta —o trivializada— del teorema que el autor humano tenía en mente.

Aun con esa salvedad, el volumen del dataset marca un antes y un después para entrenar y evaluar sistemas de razonamiento matemático. Tener casi 28 mil papers traducidos a Lean 4 abre la puerta a que otros modelos y equipos de investigación iteren sobre una base abierta, en vez de empezar desde la página en blanco.

**Fuentes:** [Google DeepMind Formal Papers (GitHub)](https://github.com/google-deepmind/formal-papers) · [Formal Papers 2026 (GitHub)](https://github.com/google-deepmind/formal-papers-2026)
