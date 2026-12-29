---
title: "De Confluence a RAG: la calidad de tu búsqueda IA se define antes del embedding"
author: "Nauta Lab"
pubDatetime: 2026-12-29T13:00:00Z
slug: rag-confluence-markdown-ai-search
featured: false
draft: false
tags:
  - IA
  - Arquitectura
  - RAG
  - Open Source
  - MCP
description: "Un ingeniero convirtió todo su Confluence en Markdown interconectado para alimentar RAG: la calidad de la búsqueda IA se define antes del embedding."
---

![Ilustración editorial de un pipeline que convierte conocimiento corporativo de Confluence a Markdown para alimentar sistemas RAG](../../assets/images/2026-12-29-rag-confluence-markdown-ai-search.jpg)

Todo el conocimiento de una empresa puede estar guardado en Confluence —runbooks, decisiones de arquitectura, guías de onboarding, postmortems— y aun así ser inútil para la búsqueda humana y para el retrieval de un LLM. **Gabor Koos** se topó con ese muro y lo resolvió convirtiendo todo el espacio en Markdown local interconectado, resolviendo los dos problemas a la vez.

La lección central que destaca en InfoQ es directa: **la calidad de un RAG empresarial se decide antes del embedding, en la extracción**. Si una página nunca se crawlea, ningún modelo de embedding la recupera; si los links están rotos, el retrieval pierde contexto de navegación; si falta la procedencia, las respuestas no se pueden fundamentar. Los embeddings solo operan sobre el corpus que lograste extraer.

## Por qué no sirvió ninguna herramienta existente

Los exports de Confluence (HTML, PDF, Word) sirven para leer casual, pero no producen un corpus limpio: el HTML trae ruido de navegación, el PDF pierde estructura que importa para el chunking. Y los conectores RAG que ingieren Confluence directo a un vector store se saltan la capa de archivos locales estables, lo que deja el contenido en una base de datos en vez de en archivos portables con estructura determinista.

## Un pipeline de tres capas con contratos claros

Koos evitó el monolito y dividió el trabajo en tres herramientas en Go, cada una con su contrato de salida:

- **confluence2md** (extracción): crawlea Confluence, convierte a Markdown y escribe metadata.
- **confluence2md-indexer** (indexación): chunking, embeddings y retrieval léxico/vectorial/híbrido sobre SQLite.
- **confluence2md-mcp** (integración IA): expone el retrieval como herramientas MCP para clientes asistente.

El detalle técnico que distingue el enfoque: Confluence se trata como un **grafo**, no como una lista plana de páginas. El crawler hace un recorrido breadth-first por links internos con set de visitados, concurrencia acotada, rate limiting y reintentos. Y la API de Confluence Cloud está a mitad de migración entre dos versiones incompatibles (v1/v2), lo que obliga a un cliente híbrido.

El resultado es la diferencia entre un proof of concept y un pipeline operable: nombres de archivo estables, front matter determinista y actualizaciones incrementales.

**Fuentes:** [InfoQ](https://www.infoq.com/articles/feeding-enterprise-knowledge-rag-systems/) · [confluence2md](https://github.com/gkoos/confluence2md)
