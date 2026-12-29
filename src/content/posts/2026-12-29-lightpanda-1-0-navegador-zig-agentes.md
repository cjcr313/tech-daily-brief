---
title: "Lightpanda 1.0: el navegador headless en Zig que quiere jubilar a Chrome para agentes y scraping"
author: "Nauta Lab"
pubDatetime: 2026-12-29T13:00:00Z
slug: lightpanda-1-0-navegador-zig-agentes
featured: false
draft: false
tags:
  - DevOps
  - IA
  - Open Source
  - Automatización
  - Web Scraping
description: "Lightpanda 1.0, el navegador headless escrito en Zig, llega a producción con hasta 9x más velocidad y 16x menos memoria que headless Chrome para agentes y scraping."
---

![Ilustración editorial de un navegador headless minimalista en Zig superando a headless Chrome en velocidad para agentes y scraping](../../assets/images/2026-12-29-lightpanda-1-0-navegador-zig-agentes.jpg)

**Lightpanda**, el motor de navegador headless escrito desde cero en **Zig**, lanzó su versión 1.0 y cierra dos años de beta posicionándose como alternativa lista para producción frente al Chrome headless para agentes de IA, scrapers y cargas de automatización.

La apuesta es clara: un navegador pensado para cargas dirigidas por máquinas, no para navegación visual. Corre JavaScript contra un DOM en memoria, calcula un layout parcial y no pretende reproducir el rendering gráfico de Chrome. Puppeteer, Playwright y ChromeDP se conectan por el Chrome DevTools Protocol, y Selenium funciona con WebDriver Classic o BiDi.

## Números que impresionan (pero hay que leerlos con pinzas)

En el benchmark del propio Lightpanda, un crawl de 933 páginas a 25 de concurrencia tardó 4.81 segundos con 123 MB de memoria peak, contra 46.70 segundos y 2.0 GB del Chrome headless. Son ~9x más rápido y ~16x menos memoria, pero la comparación enfrenta múltiples procesos de Lightpanda contra tabs de Chrome, así que no son resultados universales.

La versión 1.0 llega con CORS habilitado por defecto en `fetch()` y `XMLHttpRequest`, y con V8 15.5. El equipo reporta 1.739.845 subtests de Web Platform Tests aprobados (contra 2.645 en noviembre de 2024), aunque ~1.15 millones vienen de la suite de encoding, así que el total no debe leerse como un score de compatibilidad completo.

## Un campo que se llena de alternativas a Chromium

Lightpanda entra a un nicho en crecimiento de motores sin Chromium orientados a agentes y automatización, donde también juegan Obscura, Moli y Kitesurf. El partner DeveloperHub.io reporta que su servicio de prerender bajó 10x el load average tras el switch.

Ojo con las migraciones: las llamadas `fetch()` cross-origin dentro de `page.evaluate()` ahora siguen CORS (igual que Chrome), y el equipo recomienda mantener la aplicación activa, con `--disable-features cors` solo como workaround temporal. El código está en GitHub bajo licencia **AGPL-3.0**.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/lightpanda-1-zig-browser/) · [Lightpanda en GitHub](https://github.com/lightpanda-io/browser) · [Documentación](https://lightpanda.io/docs)
