---
title: "Google duplica el precio de la API de Gemini Flash desde el 1 de enero"
author: "Nauta Lab"
pubDatetime: 2027-01-02T12:30:00Z
slug: gemini-flash-api-precio-duplicado
featured: false
draft: false
tags:
  - Cloud
  - IA
  - FinOps
  - Google
description: "Google duplicó el precio de la API de Gemini Flash desde el 1 de enero: entrada a US$1,50 y salida a US$7,50 por millón de tokens, con los agentes pagando la cuenta."
---

![Gráfico de barras que duplica su altura con tokens de un modelo de IA y un signo de dólar en ascenso](../../assets/images/2027-01-02-gemini-flash-api-precio-duplicado.jpg)

El año nuevo llegó con un ajuste de cuentas para quien construye sobre Gemini. Desde el 1 de enero, Google **duplicó el precio** de la API de sus modelos Flash: **Gemini 3.8 Flash** y **Gemini 3.6 Flash** pasaron de US$0,75 a **US$1,50** por millón de tokens de entrada, y de US$3,75 a **US$7,50** por millón de tokens de salida. No es un bug ni una sorpresa de última hora: estaba escrito en la tabla de precios y era la tarifa "introductoria" que expiraba el 31 de diciembre.

## Los nuevos números

La subida no es solo del tier estándar. Los cuatro niveles pagos se encarecen:

- **Standard**: entrada US$0,75 a US$1,50; salida US$3,75 a US$7,50.
- **Batch y Flex**: entrada US$0,375 a US$0,75; salida US$1,875 a US$3,75.
- **Priority**: entrada US$1,35 a US$2,70; salida US$6,75 a US$13,50.

También se duplicaron el context caching y el almacenamiento de caché. Y un detalle que pasa piola pero pega fuerte: los **thinking tokens cuentan como salida**, así que la respuesta visible es solo una parte de lo que se factura. Como 3.8 y 3.6 Flash ahora valen exactamente lo mismo, volver al modelo anterior no recupera la tarifa vieja.

Ojo con los nombres deprecados: desde el 1 de diciembre, las llamadas a gemini-2.5-pro se rutean a Gemini 3.8 Flash, y las de gemini-3.7-flash también; gemini-3.5-flash apunta a 3.6 Flash. Es decir, código viejo que nadie abrió en meses puede estar pagando la tarifa nueva sin que te des cuenta.

## Por qué pega en agentes y apps de precio fijo

Un agente de código que razona, lee resultados de tools y reintenta puede generar montañas de tokens de salida antes de mostrar una respuesta final. Por eso The New Stack calcula que el cambio puede costarle a un desarrollador hasta **US$67.500 extra al mes**. Y para las apps que cobran una suscripción plana y absorben el costo de la IA, el margen se aprieta sin que suba el ingreso.

La defensa concreta pasa por dos frentes. Primero, **inventariar**: buscar no solo gemini-3.8-flash sino también los IDs viejos, variables de entorno y jobs programados que nadie revisa. Segundo, **usar caché**: la entrada cacheada cuesta una décima parte de la no cacheada, el caching implícito viene activo por defecto (con más de 4.096 tokens de entrada da 90% de descuento) y conviene poner las instrucciones de sistema y los docs estáticos antes de la pregunta cambiante del usuario.

**Fuentes:** [App Developer Magazine](https://appdevelopermagazine.com/gemini-api-pricing-doubles-for-flash/) · [The Inference](https://theinference.org/article/google-doubles-prices-on-all-three-gemini-flash-models) · [The New Stack](https://thenewstack.io/gemini-flash-price-doubles/)
