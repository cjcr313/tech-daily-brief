---
title: "re:Invent día 2: AWS Context mapea el negocio y Greenlight pone reglas que los agentes no pueden negociar"
author: "Nauta Lab"
pubDatetime: 2026-12-01T21:05:00Z
slug: aws-context-greenlight-gobernanza-agentes
featured: false
draft: false
tags:
  - Cloud
  - AWS
  - IA
  - Seguridad
description: "El día 2 de re:Invent trajo la capa de confianza para agentes: AWS Context en GA mapea el negocio, Greenlight convierte reglas en inglés en barreras matemáticas y cada agente tendrá identidad IAM."
---

![Ilustración editorial de un grafo de negocio conectado bajo una barrera de validación que frena acciones de agentes fuera de límite](../../assets/images/aws-context-greenlight-gobernanza-agentes.jpg)

El martes en Las Vegas llegó el plato fuerte de re:Invent: el keynote del CEO Matt Garman, con Sam Altman de invitado y una tesis clara — ya pasamos de construir agentes a **confiarles el negocio**. Y la confianza, en la versión de AWS, no se pide por favor: se construye por capas. **AWS Context** (ya disponible), **Greenlight** (en preview) y un paquete de identidad, auditoría y presupuesto que cambia la pregunta de "¿qué puede hacer este agente?" a "¿qué se le permite hacer, y quién responde cuando lo hace?".

## AWS Context: el mapa compartido del negocio

Pregunta clásica de empresa: ¿cuántas órdenes salieron la semana pasada? Finanzas cuenta al facturar, operaciones al despachar. Un agente con acceso a ambas tablas puede escribir SQL impecable y igual entregar el número equivocado para lo que preguntaste.

AWS Context ataca eso con un **context graph**: un mapa vivo de cómo conectan los datos, los términos de negocio y las reglas. Los equipos lo revisan antes de que los agentes lo usen, y las correcciones se comparten entre agentes: si un analista de cadena de suministro confirma que dos fábricas usan IDs distintos para la misma pieza, el agente de compras **y** el de finanzas heredan ese mapeo. Los resultados trazan de vuelta a la fuente, y los agentes heredan los permisos IAM ya existentes.

El caso temprano es 3M: supply chain, finanzas y servicios globales compartieron una definición única de datos de órdenes de venta y, según AWS, la precisión en sus preguntas más frecuentes **se duplicó**, con cada respuesta trazable a una fuente certificada. Crear y almacenar los grafos es gratis para los servicios soportados (Aurora, DynamoDB, Athena y Redshift); las conexiones a catálogos de Snowflake y Databricks están en preview, igual que la importación de ontologías propias.

## Greenlight: reglas en inglés, enforcement en matemática

Acá viene lo más interesante del paquete. Con Greenlight (preview), un equipo escribe una regla en inglés plano — "reembolsos sobre US$200 requieren aprobación" — y el servicio la convierte en una regla formal que un motor de verificación puede chequear. Cuando el agente intenta emitir el reembolso de US$201, **el motor lo bloquea**. Lo clave: la verificación ocurre **fuera del modelo**, en el sandbox open source Strands Box, accesible desde Kiro, Claude Code y Codex.

La herencia técnica le da credibilidad. Es la línea del **automated reasoning** que AWS cultiva desde que un ingeniero describió el algoritmo de replicación de DynamoDB en TLA+ y el verificador encontró una secuencia de 35 pasos capaz de perder datos — algo que ni los stress tests en hardware real ni las code reviews cazaron. El Automated Reasoning Group nació de eso en 2016, y sus herramientas ya alimentan S3 Block Public Access e IAM Access Analyzer. La apuesta de Greenlight: reglas que ningún prompt ingenioso pueda rodear, porque no viven dentro del modelo que el prompt convence.

## El resto del paquete: identidad, auditoría y presupuesto

- **IAM for Agents**: identidad estable para cada agente o workload — se sabe qué agente hizo qué.
- **AWS Assurance**: monitoreo continuo que junta evidencia para auditorías.
- **AWS Continuum** se expande a paquetes maliciosos, agent skills y servidores MCP, con respuesta a amenazas en producción y visibilidad de qué agentes corren y qué pueden tocar.
- **Bedrock Gateway y smart routing** (gated preview): quién puede usar qué modelo, con límites de dinero por usuario, grupo o rol; el router manda el resumen rutinario al modelo más barato de la familia. AWS reporta 40-50% menos costo de inferencia a calidad comparable en tests tempranos, y permite probar el router contra tu propio tráfico antes de encenderlo.

Y el guiño geopolítico: la alianza con OpenAI se expandió — GPT-6 Cyber llega a Bedrock vía Daybreak Red (con GPT-6.2 Cyber en camino), Continuum se integra con Daybreak y hay hasta US$25 millones en créditos para clientes de servicios esenciales, más ingenieros de ambas compañías embebidos en los equipos de clientes.

Para quien opera agentes, el mensaje del martes es incómodo de tan directo: la pregunta ya no es si el agente es suficientemente capaz, sino si la organización tiene el mapa, las reglas y la trazabilidad para dejarlo trabajar solo. AWS acaba de venderle el kit completo.

### Update: 2 de diciembre, 2026

El keynote de datos e IA de Swami Sivasubramanian (día 3 de re:Invent) profundizó Context con carne fresca: el grafo interno de Amazon ya supera los **9 millones de nodos** y un millón de dashboards y datasets, y según AWS ayuda a los agentes a encontrar el dashboard correcto un 40% más seguido. El caso de BBVA es más contundente: precisión de agentes evaluando riesgo de default en préstamos desde 54% antes de Context a 89% en tests tempranos y **hasta 97% tras correcciones** propagadas por el grafo. En preview sumaron ontologías propias y soporte de catálogos de Snowflake y Databricks, y confirmaron que **Context para código llega a comienzos de 2027**. Las novedades de bases de datos del mismo keynote — Aurora agent-ready con branching y replicación a Iceberg — las cubimos [acá](/posts/aws-aurora-agent-ready-branching/).

**Fuentes:** [eWeek](https://www.eweek.com/news/aws-reinvent-2026-keynote-ai/) · [About Amazon — News Briefing día 2](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) · [AWS Context](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation) · [AWS Greenlight](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents) · [AWS y OpenAI](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)
