---
title: "Traefik Proxy 3.8 'Salers': Yaegi v2 para plugins Go y Gateway API 1.7 sin apego a lo propietario"
author: "Nauta Lab"
pubDatetime: 2026-11-29T21:40:00Z
slug: traefik-proxy-3-8-yaegi-v2-gateway-api
featured: false
draft: false
tags:
  - Kubernetes
  - Open Source
  - DevOps
description: "Traefik Proxy 3.8 reescribe su intérprete de plugins Go (Yaegi v2), adopta Gateway API 1.7 con mTLS y suma el middleware Tap: menos configuración propietaria en el edge."
---

![Ilustración editorial de un enrutador de tráfico digital con múltiples carriles de datos fluyendo hacia contenedores en una malla de nube](../../assets/images/traefik-proxy-3-8-yaegi-v2-gateway-api.jpg)

Traefik Labs sacó **Traefik Proxy 3.8**, nombre de pila "Salers", y aunque a primera vista parezca un release menor, trae dos movimientos que importan si Operas ingress en Kubernetes: un motor de plugins Go reescrito desde cero y un abrazo más firme a **Gateway API**, el estándar que viene desplazando la configuración propietaria de Ingress.

## Yaegi v2: plugins Go sin compilar, pero en serio

La pieza estrella es **Yaegi v2**, el intérprete de Go que permite ejecutar plugins middleware sin compilar nada. La reescritura usa ahora la infraestructura nativa de parsing y type-checking de Go, y el salto no es cosmético:

- **Compatibilidad real con el ecosistema**: los plugins ahora pueden usar generics y bibliotecas como gRPC, Protobuf, el SDK de AWS, OpenTelemetry y el client de Kubernetes. Antes, esa era la lista de cosas que no podías tocar.
- **Rendimiento**: los plugins que manipulan headers HTTP o hacen operaciones de regex corren **el doble de rápido**, según Traefik Labs.
- **Límites de recursos por plugin**: ejecución, memoria y goroutines ahora se pueden acotar individualmente. Un plugin con leak deja de ser un problema del proceso completo.

Ojo con el asterisco: Yaegi v2 llega como **experimental** y hay que habilitarlo explícitamente; Yaegi v1 sigue siendo el runtime por defecto. Migración gradual, no big bang.

## Gateway API 1.7 y el resto del menú

Del lado Kubernetes, Traefik 3.8 implementa **Gateway API 1.7**, incluyendo recursos **ListenerSet**, aislamiento de listeners y autenticación **mTLS** tanto para conexiones entrantes como hacia el backend. El punto práctico: timeouts de requests HTTP, retries, **traffic mirroring** y CORS ahora se configuran con recursos estándar de Gateway API — cada vez menos CRDs y annotations propias de Traefik para lograr lo mismo.

Lo demás que suma el release:

- **Middleware Tap**: captura requests y responses HTTP como registros JSON y los envía a servicios configurables para auditoría o análisis de tráfico. Útil, con advertencia incluida de fábrica: los registros capturados pueden incluir headers de autenticación y cookies sensibles.
- **Routing**: matching de doble wildcard para subdominios anidados, timeouts por router y timeouts de lectura/escritura separados hacia el backend.
- **ForwardAuth con NTLM y Kerberos**: para los que viven en ambientes enterprise con Active Directory de por medio.
- **Consumo de memoria reducido en clusters grandes** y lookups de servicios de Ingress optimizados — el tipo de mejora invisible que se agradece cuando tienes miles de pods.
- **Tres vulnerabilidades de seguridad corregidas** en el mismo paquete.

La conclusión operativa: si Traefik es tu edge, este release reduce la superficie de configuración propietaria que mantener. Y si estabas esperando Gateway API maduro antes de saltar de annotations a recursos estándar, la lista de pendientes se achicó bastante. El engine nuevo de plugins, mientras tanto, se prueba con cuidado en staging — experimental es experimental.

**Fuentes:** [Traefik Blog](https://traefik.io/blog/announcing-traefik-proxy-v3-8) · [GitHub Release](https://github.com/traefik/traefik/releases/tag/v3.8.0) · [Linuxiac](https://linuxiac.com/traefik-proxy-3-8-released-with-a-redesigned-go-plugin-engine/)
