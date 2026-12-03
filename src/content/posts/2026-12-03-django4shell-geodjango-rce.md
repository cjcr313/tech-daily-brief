---
title: "Django4Shell: Django parchea un RCE vía GeoDjango junto a una inyección SQL de CVSS 9,8"
author: "Nauta Lab"
pubDatetime: 2026-12-03T21:20:00Z
slug: django4shell-geodjango-rce
featured: false
draft: false
tags:
  - Seguridad
  - Open Source
  - Python
  - Django
description: "Django 6.1.4, 6.0.11 y 5.2.20 corrigen siete vulnerabilidades, incluida Django4Shell, un RCE vía RasterField de GeoDjango, y una inyección SQL crítica de CVSS 9,8. Actualiza ya."
---

![Ilustración editorial de un escudo protector desplegándose sobre una biblioteca de código Python mientras fragmentos de código intentan colarse por una grieta](../../assets/images/django4shell-geodjango-rce.jpg)

Django publicó un **release de seguridad** que corrige **siete vulnerabilidades** en las versiones 6.1.4, 6.0.11 y 5.2.20, y la que se llevó el nombre de guerra es **Django4Shell (CVE-2026-124827)**: un bug de escritura de archivos del lado del servidor en el **RasterField de GeoDjango** que, según la configuración, escala directo a **ejecución remota de código**. Fue descubierta y bautizada por el investigador **Mohamed Fathy** (Robusta Technology Group), y aunque no hay explotación activa confirmada, el flujo de ataque está documentado al detalle.

## De RasterField a sitecustomize.py

La historia es una clase magistral de cómo se arma un RCE con las piezas que ya tenías en casa:

- En Django 6.1.2 los mantenedores habían blindado los lookups de QuerySet contra rasters maliciosos (CVE-2026-87890), pero ese guardián **nunca se ejecuta en el camino de validación de un ModelForm**.
- En un formulario, RasterField degrada a un CharField plano. Un usuario **staff** puede mandar un string JSON raster con nombre de archivo custom y un driver no estándar.
- Durante `form.is_valid()`, el JSON crudo llega a `GDALRaster()`, y el driver **EHdr de GDAL escribe bytes arbitrarios en disco** con los privilegios del proceso web. Ni siquiera necesitas una tabla PostGIS.
- Si ese archivo es un **`sitecustomize.py`** en un path escribible, Python lo ejecuta automáticamente al reiniciar el worker. Game over.

El parche deja **RasterField con `editable=False` por defecto** y lanza `GDALException` para drivers no estándar, salvo que la app envuelva la entrada en un objeto GDALRaster confiable. Ojo: quedan riesgos de SSRF si igual le pasas input no confiable al campo.

## La que más asusta es otra: SQLi con CVSS 9,8

Entre las otras seis fallas, la de mayor severidad según el reporte es **CVE-2026-132092 (CVSS 9,8)**: una **inyección SQL** en los lookups `range` e `in` cuando las consultas usan signos de porcentaje en aliases o key transforms. El resto del lote: XSS en `truncatechars_html` (CVE-2026-115868), un buffer overflow en `OGRGeometry.wkb` para geometrías sobre 4GB, cache poisoning por segmentos con puntos en `build_absolute_uri()`, y dos filtraciones de datos en el changelist del admin.

## Qué hacer

- **Actualiza ya**: 6.1.4, 6.0.11 o 5.2.20 según tu rama. Django 4.2 y anteriores están **fuera de soporte** y no reciben nada.
- Después de parchear, **limpia las caches web** (por el cache poisoning).
- **Audita todo modelo con RasterField** y valida el input antes de construir objetos GDALRaster.
- Como capa extra: carpetas de código de la app **read-only para los workers web**, para bloquear la ruta del `sitecustomize.py`.

Millones de apps, APIs y CMS (Wagtail, Django CMS) corren sobre Django, y muchos exponen modelos en el admin o formularios autogenerados. El equipo de Django lo dice sin anestesia: "alentamos a todos los usuarios a actualizar tan pronto como sea posible". Palabra santa.

**Fuentes:** [Django Security Releases](https://www.djangoproject.com/weblog/2026/dec/02/security-releases/) · [SecurityWeek](https://www.securityweek.com/django-patches-django4shell-flaw-leading-to-rce/) · [Security Online](https://securityonline.info/django4shell-cve-2026-124827-django-rce-explained/)
