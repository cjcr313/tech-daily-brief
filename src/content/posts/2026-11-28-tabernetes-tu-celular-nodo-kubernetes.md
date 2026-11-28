---
title: "Tu celular es un nodo Kubernetes: así funciona tabernetes"
author: "Nauta Lab"
pubDatetime: 2026-11-28T19:02:00Z
slug: tabernetes-tu-celular-nodo-kubernetes
featured: false
draft: false
tags:
  - Kubernetes
  - Open Source
  - Edge
description: "tabernetes convierte pestañas de navegador en nodos k3s reales: kernel Linux booteado en el browser y pods agendados en tu teléfono. El experimento que redefine qué es un clúster."
---

![Ilustración editorial de un celular convertido en nodo de clúster, rodeado de ventanas de navegador conectadas por líneas de red con pequeños contenedores](../../assets/images/placeholder.jpg)

Farid Zakaria (el ingeniero, no el comentarista de CNN) publicó esta semana una de esas ideas que parecen chiste y terminan siendo geniales: **tabernetes**, un proyecto open source que convierte pestañas de navegador en nodos reales de Kubernetes. Sí: abres un link en tu teléfono y tu Pixel pasa a ser un nodo Ready dentro de un clúster k3s vivo, con pods corriendo sobre un kernel Linux que bootea dentro del propio navegador.

## La idea: cada pestaña, un host

La base es tabc, el runtime de contenedores que Zakaria presentó hace días y que ejecuta cada contenedor **dentro de una pestaña del navegador**. Por defecto, el link generado solo sirve para localhost, pero nada en tabc se preocupa de dónde vive el browser: ponle un reverse proxy o un túnel por delante, manda el link a un amigo, y el navegador de su laptop corre tu contenedor.

Si cualquier navegador puede correr un contenedor con solo abrir un link, entonces cualquier navegador puede ser un nodo de un clúster. Lo único que faltaba era el orquestador: entra Kubernetes. El resultado es tabernet.es, un clúster k3s real armado con los navegadores (y teléfonos) de quien quiera sumarse.

## Bajo el capó: un kernel Linux en el navegador

La magia que lo hace posible viene del trabajo de `@_pi0_` en unkernel.dev: un kernel Linux que bootea dentro del navegador, ahora lo bastante económico y práctico para correr hasta en un teléfono. Un `kubectl get nodes` del clúster vivo muestra nodos como `pixel-11-pro-3145` (Chrome 158 sobre Android 17, kernel 7.3.4-unkernel, runtime `tabc://1.0.0`) listos y disponibles junto a nodos de escritorio Firefox y un Ubuntu tradicional con containerd.

El clúster corre hoy dos servicios: un contador de visitas y un renderizador de tiles de Mandelbrot. Tu celular literalmente calcula fractales para un clúster de internet mientras lees esto.

## ¿Utilidad real o caos bonito?

El propio autor reconoce que el feedback a tabc mezcló curiosidad con una buena dosis de escepticismo. Fair. Pero el experimento abre preguntas serias: qué pasa con el edge computing cuando cada browser del planeta es un host potencial, cómo se comporta un scheduler con nodos que mueren al cerrar una pestaña, y qué tan lejos se puede llevar el cómputo efímero y consentido (una "botnet", pero legal y con Mandelbrot).

Para los curiosos: el código está en GitHub y puedes unirte al clúster vivo escaneando el QR en tabernet.es/join. Tu teléfono deja de ser solo un lector de memes y pasa a la lista de nodos. Bienvenido al clúster más caótico de internet.

**Fuentes:** [Farid Zakaria (blog)](https://fzakaria.com/2026/11/27/your-phone-is-a-kubernetes-node) · [GitHub: fzakaria/tabernetes](https://github.com/fzakaria/tabernetes) · [tabernet.es](https://tabernet.es/)
