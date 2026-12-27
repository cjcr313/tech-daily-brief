---
title: "Estudio de Evil Martians: los tipos estáticos no hacen que los agentes resuelvan más bugs"
author: "Nauta Lab"
pubDatetime: 2026-12-27T13:00:00Z
slug: tipos-estaticos-no-mejoran-agentes-codigo
featured: false
draft: false
tags:
  - IA
  - DevOps
description: "Evil Martians midió si los tipos estáticos mejoran a los agentes de código: la tasa de resolución no cambió, pero el chequeo de tipos se comió entre un 20 y un 28 % del tiempo."
---

![Investigación empírica sobre el impacto de los tipos estáticos en la tasa de éxito de los agentes de código](../../assets/images/2026-12-27-tipos-estaticos-no-mejoran-agentes-codigo.jpg)

La consultora Evil Martians publicó un estudio empírico que pone en duda una creencia cada vez más instalada: que los agentes de código producen mejor código cuando usan tipos estáticos. Su conclusión: **los tipos no cambiaron la tasa de resolución** de los problemas, y encima el chequeo de tipos se comió entre un 20% y un 28% del tiempo del agente.

## De dónde venía la fe en los tipos

La idea no salió de la nada. El informe Octoverse 2025 de GitHub atribuyó a la IA que TypeScript se haya convertido en el lenguaje #1 de GitHub, y citó que el 94% de los errores de compilación generados por LLMs eran fallos de chequeo de tipos. Simon Willison, co-creador de Django, incluso dijo que se estaba "rindiendo" ante la idea de los type hints ahora que un agente escribe el código por él.

El problema, según la CEO de Evil Martians Irina Nazarova, es que ese 94% salía de un estudio de PLDI 2025 sobre generación de tokens restringida, no de repositorios reales: "te dice qué errores rompen un build tipado, pero nada sobre si los agentes terminan más tareas con tipos".

## Lo que pasó en los benchmarks

El estudio combinó dos métodos. Primero auditó benchmarks públicos (SWE-bench Multilingual, Multi-SWE-bench y SWE-PolyBench Verified) corrigiendo etiquetas y ajustando dificultad. Resultado: TypeScript quedó **2 a 6 puntos por debajo** de JavaScript puro (8-10 puntos en modelos más nuevos, en un benchmark). Dentro de Material UI —el único repo con suficientes issues en ambos lenguajes— empataron.

Después corrieron experimentos controlados: las mismas 25 tareas JS/TS en Claude Code (Opus 5.5), con y sin el plugin typescript-lsp de Anthropic. Con el plugin, el pass rate de TypeScript cayó de 92% a 77%, acercándose al de JavaScript (75%).

Para eliminar más variables, Vladimir Dementyev corrió cuatro modelos (GPT-6.1 Sol, GPT-6 Luna, GLM-5.3 Flash y DeepSeek V4.1 Flash) sobre las mismas tareas en el mismo codebase (Fizzy, de 37signals), en Ruby plano y Ruby tipado (RBS/Steep y Sorbet/Tapioca). La tasa de resolución no se movió. **La cuenta sí**: Sorbet consumió 20% del tiempo de agente y RBS un 28%. Y como resumió el equipo: "cada tarea fallida se redujo a lógica o diseño, el tipo de bug que un type checker no puede ver".

La discusión en Reddit y Hacker News quedó dividida. Varios se negaron a revisar sus supuestos, y otros notaron que TypeScript venció a JavaScript en todos los setups —lo que no descarta que el modelo haga el chequeo de tipos internamente, sin depender de las herramientas del lenguaje.

**Fuentes:** [InfoQ](https://www.infoq.com/news/2026/12/types-make-agents-no-better/) · [Evil Martians](https://evilmartians.com/chronicles)
