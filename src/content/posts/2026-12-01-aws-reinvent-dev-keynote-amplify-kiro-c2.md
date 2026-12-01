---
title: "re:Invent día 1: Amplify renace agéntico, Kiro Crew se vuelve multiplayer y Project C2 caza 800 bugs que la IA no ve"
author: "Nauta Lab"
pubDatetime: 2026-12-01T13:15:00Z
slug: aws-reinvent-dev-keynote-amplify-kiro-c2
featured: false
draft: false
tags:
  - Cloud
  - AWS
  - DevOps
  - IA
description: "El día 1 de re:Invent 2026 fue puro developer tooling: Amplify renació agéntico, Kiro Crew ahora se comparte por equipo y Project C2 cazó más de 800 bugs en software open source."
---

![Ilustración editorial de una tripulación de agentes de IA colaborando sobre una plataforma de nube, con paneles de código flotante y un escudo de verificación que detecta errores ocultos](../../assets/images/aws-reinvent-dev-keynote-amplify-kiro-c2.jpg)

Mientras Las Vegas espera el keynote estelar de Matt Garman (hoy martes por la mañana, con Sam Altman y Tony Xu de DoorDash en escena), el día 1 de re:Invent ya dejó tela que cortar. El developer keynote del lunes vino cargado de herramienta para quien construye software de verdad, y el hilo conductor fue uno: **el equipo completo trabajando con agentes, no el dev solitario con su copilot**. Tres anuncios merecen atención seria.

## Amplify: el eterno regreso, ahora en versión agéntica

AWS relanzó **Amplify** como la plataforma "todo en uno" para lanzar aplicaciones que escalan: hosting, backend y CI en un solo lugar, con precios planos y controles de gasto. La promesa es directa — *launch en menos de un minuto, escala a millones de usuarios* — y el diseño es agéntico de origen: los agentes de código pueden desplegar y operar la app con barreras de seguridad que evitan que la velocidad se convierta en desastre.

The New Stack lo puso con sorna: *"AWS once again tries to make its Amplify app platform a thing"*. Y sí, Amplify ya tuvo varios intentos de despegue. La diferencia ahora es el contexto: si los agentes van a escribir y desplegar buena parte del código, una plataforma pensada para que *ellos* operen con tarifa plana tiene mucho más sentido que en 2021. Empezar es gratis; después, precio fijo con límites de gasto.

## Kiro Crew compartido: la memoria del equipo, no la del individuo

El segundo anuncio evoluciona algo que ya conocíamos: **Kiro Crew pasa a modo compartido**. Antes, cada dev tenía su crew de agentes asíncronos (el sistema que AWS liberó en agosto y que ya usaban 39.000 desarrolladores internos). Ahora el crew es del **equipo completo**: una sola memoria compartida, las mismas skills, los mismos schedules.

Lo interesante es el detalle pedagógico: **las correcciones que hace un desarrollador se convierten en skills para todos**. Si alguien le enseña al crew que en este repo los tests van antes del merge, ese aprendizaje queda instalado para el equipo entero. Se le pueden asignar responsabilidades formales — revisar código, actualizar dependencias — y cualquier persona puede tomar el control cuando el crew se atasca o hace algo cuestionable. Traducción: el agente deja de ser un apéndice personal y se vuelve infraestructura de equipo.

## Project C2: donde los agentes encuentran los bugs que los modelos no ven

El anuncio más provocador para quien opera infraestructura. **Project C2** combina IA agéntica con *automated reasoning* — ese campo de la computación que usa lógica matemática para demostrar o refutar comportamientos de un sistema — para cazar bugs que ni los modelos más avanzados detectan.

Los números que AWS reporta son de otro nivel: probado sobre **22 proyectos populares de open source, encontró más de 800 bugs**, desde condiciones de carrera complejas hasta problemas de thread-safety. Es el argumento técnico del ensayo de Garman de la semana pasada: la IA no se hace confiable confiando en que el modelo "se porte bien", sino rodeándola de verificación formal. El acceso abre para un grupo limitado de clientes, con expansión gradual.

## Lo que se coló entre medio

- **Marketplace agéntico con x402**: AWS Marketplace ahora deja que *agentes* compren, evalúen y desplieguen software dentro de guardrails de presupuesto y cumplimiento, con pagos vía el protocolo x402. Cada transacción queda registrada en CloudTrail y un humano confirma la compra. Que AWS adopte un protocolo de pagos para máquinas — del estilo que Cloudflare venía promoviendo — es una señal para seguir de cerca.
- **Neptune Graph Sessions en GA**: cada agente, usuario o tarea puede tener su propio mini grafo que escala a cero tras 15 minutos de inactividad y despierta en segundos, sin el mínimo de 16 m-NCU del grafo aprovisionado. Menos glamoroso, pero es la plomería exacta que GraphRAG y los multi-agentos necesitan: memoria por agente que no cuesta nada mientras duerme.

## Lo que viene hoy

El martes temprano (hora de Las Vegas) llega el plato fuerte: el keynote de Matt Garman con Sam Altman y Tony Xu confirmados, y durante la semana Swami Sivasubramanian con su bloque **context** — la primitiva de contexto para agentes que suena a estándar en formación. AWS creció 39% el último trimestre, su mejor ritmo en casi cinco años, y con más de 60.000 asistentes en Vegas la presión por sostener la narrativa agéntica está a full. Acá seguimos el rastro.

**Fuentes:** [AWS re:Invent News Briefing](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) · [The New Stack](https://thenewstack.io/aws-amplify-coding-agents/) · [The New Stack](https://thenewstack.io/aws-kiro-crew-shared-teams/) · [The New Stack](https://thenewstack.io/aws-c2-automated-reasoning/) · [The Stack](https://www.thestack.technology/re-invent-day-1-aws-wants-a-bite-of-microsoft-office-neptune-gives-agents-baby-graphs-and-more/) · [diginomica](https://diginomica.com/aws-reinvent-2026-aws-looks-make-ai-enabled-software-development-faster-more-collaborative-and)
