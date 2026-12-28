---
title: "Policy as code para inferencia de IA multi-tenant con Kyverno y Gateway API"
author: "Nauta Lab"
pubDatetime: 2026-12-28T13:00:00Z
slug: kyverno-gateway-api-inferencia-ia-multitenant
featured: false
draft: false
tags:
  - Kubernetes
  - IA
  - Cloud
description: "Cómo usar Kyverno y la Inference Extension de Gateway API para gobernar el acceso a modelos de IA compartidos en clústeres Kubernetes multi-tenant y evitar abusos de GPU."
---

![Un gate de políticas filtrando las rutas entre namespaces aislados y pools de inferencia con GPU en un clúster Kubernetes](../../assets/images/2026-12-28-kyverno-gateway-api-inferencia-ia-multitenant.jpg)

## RBAC llega hasta donde llega

Los equipos de plataforma corren modelos de IA sobre clústeres Kubernetes compartidos. Con la **Inference Extension de Gateway API**, enrutar tráfico hacia un modelo es igual que enrutarlo a cualquier otro backend: un `HTTPRoute` apunta a un `InferencePool`, que agrupa los pods del modelo y elige el mejor para cada request.

Para compartir el clúster, se le da a cada equipo un rol RBAC en su propio namespace y listo. El problema es que ese rol responde una sola pregunta: *¿puede este usuario crear este tipo de objeto en este namespace?* Decide quién puede crear un `HTTPRoute`, pero no **a qué modelo** apunta esa ruta, ni cuántas GPU pide un Deployment, ni quién paga por ellas. Cuando algunos modelos corren en GPU caras y otros se entrenan con datos sensibles, esas son justo las decisiones que el equipo de plataforma necesita controlar.

## Donde RBAC se queda ciego

Un post del blog de CNCF (de Alessandro Fael Garcia y Ciara Stacke, de F5) lo ilustra con tres escenarios sobre NGINX Gateway Fabric, aunque las políticas funcionan con cualquier implementación que soporte InferencePools. En todos, un equipo con los permisos que legítimamente recibió termina haciendo un cambio que la plataforma nunca aprobó, y RBAC lo deja pasar:

- **Compartir modelos entre namespaces**: un equipo apunta su ruta al modelo fine-tuned de otro namespace. La Gateway API exige un `ReferenceGrant`, pero eso solo cubre la referencia, no la política de quién puede usar qué modelo.
- **Saltarse a un modelo más caro**: un equipo aprobado solo para el modelo chico (`llama-8b` en GPU L4) redirige su tráfico al grande (`llama-70b` en H100). RBAC no ve la diferencia de costo.
- **Escalarse GPU sin permiso**: el equipo pide más réplicas o GPU de las que su tier le asigna, y nada se lo impide.

La respuesta son políticas de **Kyverno escritas en CEL** (Common Expression Language) que cierran cada hueco: validan qué modelos puede usar cada namespace según etiquetas como `tier`, bloquean rutas hacia modelos no autorizados y limitan los recursos de GPU que cada equipo puede solicitar.

## Lo que deja en claro

El mensaje de fondo es que en clústeres multi-tenant que comparten modelos de IA, el control de acceso no puede quedarse en los objetos de Kubernetes: tiene que bajar al nivel de los modelos, las GPU y el costo. RBAC responde *quién puede hacer qué tipo de objeto*; la política como código responde *qué modelo, cuánta GPU y con qué presupuesto*.

Es un patrón que va a hacerse cada vez más común a medida que las plataformas conviertan la inferencia en un recurso más del clúster, con Gateway API como la capa de enrutado y herramientas como Kyverno encargadas de que la autonomía de los equipos no se convierta en una factura inesperada de H100.

**Fuentes:** [CNCF Blog](https://www.cncf.io/blog/2026/12/28/policy-as-code-for-multi-tenant-ai-inference-with-kyverno-and-the-gateway-api/) · [Kyverno](https://kyverno.io/) · [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/)
