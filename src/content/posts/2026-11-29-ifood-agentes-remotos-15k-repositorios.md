---
title: "iFood convirtió el mantenimiento de 15.000 repositorios en llamadas REST: agentes a cuatro centavos la corrida"
author: "Nauta Lab"
pubDatetime: 2026-11-29T21:15:00Z
slug: ifood-agentes-remotos-15k-repositorios
featured: false
draft: false
tags:
  - DevOps
  - IA
  - OpenAI
  - Plataforma
description: "iFood delegó el mantenimiento de 15.000 repositorios a una plataforma de agentes remotos: cada corrida cuesta US$0,04 y las vulnerabilidades corregidas se duplicaron."
---

![Ilustración editorial de una fábrica de código automatizada: cintas transportadoras con contenedores de sandbox luminosos y brazos robóticos ensamblando solicitudes de fusión](../../assets/images/ifood-agentes-remotos-15k-repositorios.jpg)

OpenAI publicó el caso de iFood — el delivery gigante de Brasil — y es de los documentos más útiles que vas a leer esta semana si te toca mantener miles de repositorios: la plataforma **Remote Agents** de iFood ya procesó **más de 25.000 corridas** sobre **15.000 repositorios**, con un costo promedio de inferencia de **US$0,04 por run**. Y en su plataforma interna de seguridad, las vulnerabilidades corregidas **más que se duplicaron**.

## El problema: 15.000 repositorios, cero uniformidad

Cada repo de iFood necesita periódicamente las mismas tareas aburridas: validar código contra estándares internos, parchear dependencias vulnerables, correr análisis. Ninguna es difícil por separado. El problema es la multiplicación: 15.000 repositorios por tareas periódicas es un fondo de horas que ningún equipo humano cubre sin quemarse.

La solución de iFood no fue "comprar más inteligencia", sino construir **infraestructura de ejecución**: un runtime agéntico centralizado al que los equipos delegan el trabajo. "Resolver esto para un repositorio es fácil. El desafío es resolverlo a escala a través de los 15.000", resume Victor Coelho, senior software engineer de iFood.

## La arquitectura: determinismo afuera, agente adentro

El diseño es una lección de platform engineering:

- **Entrada por REST**: el usuario manda un prompt y los requisitos de entorno por API; la plataforma maneja el ciclo de vida completo.
- **Sandbox dedicado**: la ejecución corre en un runner remoto aislado, con Ubuntu y los toolchains del ecosistema (Python, Java, Kotlin, C#, TypeScript, Rust, JavaScript y Go), más acceso a Nexus, GitLab, Docker, Snyk, Kubernetes y AWS.
- **Pasos deterministas como marco**: clonar el repo, importar skills, preparar la rama al inicio; publicar el merge request al final. En el medio, la ejecución agéntica con **GPT-5.6 Luna**.
- **Verificación estructurada**: terminada la sesión, el resultado se procesa con Structured Outputs para decidir automáticamente si el agente hizo lo que se le pidió.

La elección del modelo no fue por benchmarks de inteligencia pura, sino por el balance entre inteligencia, eficiencia y velocidad de ejecución. A escala de decenas de miles de corridas, que cada run cueste cuatro centavos deja de ser detalle y pasa a ser decisión arquitectónica. Los merge requests llegan revisables; la plataforma interna de seguridad, que antes no alcanzaba a cerrar el backlog de dependencias vulnerables, ahora corrige el doble.

La moraleja para equipos de plataforma: el cuello de botella de los agentes de código no es el modelo, es el runtime. Sandboxes reproducibles, API limpia y verificación automática del resultado — eso es lo que convierte una demo en infraestructura.

**Fuentes:** [OpenAI (customer story)](https://openai.com/business/customer-stories/ifood/)
