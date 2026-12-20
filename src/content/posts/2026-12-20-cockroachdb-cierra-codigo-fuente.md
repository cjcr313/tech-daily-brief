---
title: "CockroachDB cierra su código fuente: las nuevas versiones dejan de ser open source"
author: "Nauta Lab"
pubDatetime: 2026-12-20T13:05:00Z
slug: cockroachdb-cierra-codigo-fuente
featured: false
draft: false
tags:
  - Infraestructura
  - Open Source
  - Bases de Datos
description: "Cockroach Labs anunció que las próximas versiones de CockroachDB y Pebble se desarrollarán en repos privados, citando exploits y clonación por IA. El repo público quedó congelado."
---

![Candado digital cerrándose sobre una base de datos distribuida con nodos interconectados, estilo editorial tech](../../assets/images/2026-12-20-cockroachdb-cierra-codigo-fuente.jpg)

## El anuncio que cayó mal

Cockroach Labs confirmó el 18 de diciembre algo que la comunidad venía oliendo hace rato: **las nuevas versiones de CockroachDB y de Pebble (su motor de almacenamiento) se van a desarrollar en repositorios privados**. Traducido: el código fuente de los próximos releases deja de estar disponible públicamente.

La justificación oficial es doble. Por un lado, la empresa apunta a **exploits y clonación asistida por IA**: modelos que absorben el código y lo regurgitan en forks competidores. Por otro, el clásico argumento de proteger el negocio ante la competencia de los proveedores cloud.

El dato que mejor resume el cambio: el repo público pasó de **115 commits en junio de 2026 a 2 en diciembre**, y esos dos commits son, literalmente, avisos internos diciéndole a los empleados que **no hagan fork**. Tampoco hay tags públicos de v26.3 ni v26.4.

## Qué significa para el ecosistema

Aclaremos lo que NO cambia: las versiones ya publicadas bajo la licencia **Business Source License (BSL)** siguen siendo abiertas en el sentido de "puedes leer y compilar el código". Lo que se cierra es el futuro: la 26.3 en adelante ya no tendrá fuente pública.

El golpe va más allá de CockroachDB. Es la tercera vez en pocos años que una base de datos relevante camina hacia el cerrojo —ahí están los antecedentes de Elastic y de Redis— y reabre el debate de fondo: **¿es sostenible el modelo open-core cuando los hyperscalers y los LLM pueden absorber tu trabajo gratis?**

La reacción en foros y redes ha sido mayoritariamente negativa: usuarios que sienten que construyeron operaciones sobre una promesa de transparencia que ahora se rompe, y mantenedores de forks que evalúan si vale la pena seguir empujando una alternativa.

Para quien corre CockroachDB en producción, la recomendación inmediata es la de siempre: **congelar versiones, revisar la dependencia del roadmap y tener un plan B**. Porque un proyecto que apaga la luz del código, rara vez la vuelve a encender.

**Fuentes:** [Sulat News](https://news.sulat.com/2026/12/19/cockroachdb-private-source/) · [DEV Community](https://dev.to/frankchu/115-commits-to-2-cockroachdb-public-repo-froze-ece) · [Product Watch](https://productwatch.io/stories/cockroachdb-goes-dark-new-versions-will-no-longer-be-open-source)
