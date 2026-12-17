---
title: "Amazon RDS simplifica el cifrado y la restauración de snapshots entre cuentas"
author: "Nauta Lab"
pubDatetime: 2026-12-17T13:00:00Z
slug: amazon-rds-cifrado-restore-snapshots-cross-account
featured: false
draft: false
tags:
  - Cloud
  - AWS
  - Bases de datos
  - Seguridad
description: "Amazon RDS ahora permite cifrar una instancia sin cifrar, cambiar la clave KMS al restaurar y restaurar snapshots cifrados compartidos entre cuentas sin copia previa."
---

![Servidor de base de datos con un candado y flechas de restauración entre dos nubes](../../assets/images/amazon-rds-cifrado-restore-snapshots-cross-account.jpg)

## Cifrado sin tanto trámite

Amazon RDS eliminó una de esas fricciones que obligaban a hacer malabares con snapshots: ahora puedes **cifrar una instancia que nació sin cifrar**, o **cambiar la clave de KMS** de una ya cifrada, directamente al momento de restaurar. Antes, el cifrado solo se definía al crear la instancia; si te equivocabas (o cambiaba el requisito de compliance), tocaba hacer un snapshot, copiarlo con la clave nueva y restaurar la copia. Tres pasos, tiempo y costo de sobra.

Ahora basta con pasar **KmsKeyId** en `RestoreDBInstanceFromDBSnapshot`, `RestoreDBInstanceToPointInTime` o `CreateDBInstanceReadReplica`. Para quienes necesitan **mínimo downtime**, se puede usar un **despliegue blue/green** con `TargetKmsKeyId`: se levanta el entorno "green" con la clave nueva y se hace el switch cuando esté listo.

## Snapshot compartido, sin copia de por medio

La segunda mejora va al caso de **cuentas distintas**. Antes, si otra cuenta te compartía un snapshot cifrado, tenías que copiarlo a tu cuenta y recién ahí restaurarlo. Ahora puedes **restaurarlo directamente en tu cuenta**, eliminando el paso de copia, su costo de almacenamiento y el snapshot residual, con lo que se acorta el tiempo total de restauración.

Hay condiciones, como era esperable: el snapshot debe ser **manual, cifrado con una clave administrada por el cliente (CMK)**, y la cuenta de origen debe **otorgarte acceso a esa clave**. Es decir, el control de la llave sigue estando del lado de quien comparte.

Ambas capacidades están disponibles para **todos los motores de Amazon RDS**, en **todas las regiones comerciales de AWS** y en las regiones de **GovCloud (US)**. Se activan desde la consola, la CLI o los SDK.

Es un cambio de los que no salen en el titular, pero que le quita un dolor de cabeza real a los equipos de plataforma y de seguridad: gestionar cifrado en bases de datos deja de ser un proyecto aparte y pasa a ser una opción más del flujo normal de restauración.

**Fuentes:** [Amazon RDS — cifrado de recursos (docs)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html) · [Restaurar desde un snapshot (docs)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html) · [MWPro](https://mwpro.co.uk/blog/2026/12/17/amazon-rds-simplifies-encryption-changes-and-cross-account-snapshot-restores/)
