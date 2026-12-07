---
title: Notas de la versión de Cloud Manager 2026.12.0
description: Obtenga información acerca del lanzamiento de Cloud Manager 2026.12.0 en Adobe Managed Services.
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f8852a4adcf4193b69455834e9bcc8ffb518993a
workflow-type: tm+mt
source-wordcount: '299'
ht-degree: 11%
---

# Notas de la versión de Cloud Manager 2026.12.0 en Adobe Managed Services {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Obtenga información acerca del lanzamiento de [!UICONTROL Cloud Manager] 2026.12.0 en Adobe Managed Services.

Consulte también las [notas de la versión actual de Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/es/docs/experience-manager-cloud-service/content/release-notes/home).

## Fechas de lanzamiento {#release-date}

La fecha de la versión de [!UICONTROL Cloud Manager] 2026.12.0 es el jueves, 3 de diciembre de 2026.
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

La próxima versión planificada es el jueves, 21 de enero de 2027.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## Nuevas funciones {#new-features}

No hay funciones nuevas en la versión de Cloud Manager de este mes.


## Programas Beta {#beta-program}

Actualmente no hay oportunidades de programas beta disponibles.

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## Corrección de errores {#bug-fixes}

* La detención de una implementación de producción programada devolvió un error. Error HTTP 500 al cancelar una implementación de producción en el paso Programación porque el comando Cancelar se malinterpretó internamente. La detención de una implementación de producción programada ahora funciona correctamente. (CMGR-82228)
* Los detalles de ejecución de la canalización no se abrieron más allá de la primera página de resultados. Al abrir los detalles de ejecución de una canalización que no estaba en la página actual, se redirigió incorrectamente y no se pudo cargar. La canalización seleccionada ahora se carga y los detalles de ejecución se abren de forma fiable independientemente de cuántas canalizaciones tenga un programa. (CMGR-82574)
* Error de inserciones de Git superiores a 1 MB a través del proxy Git. Error en una inserción de Git cuyo paquete superaba aproximadamente 1 MB porque el encabezado HTTP se reenviaba de forma incorrecta en sentido ascendente. Las inserciones grandes ahora se completan correctamente a través del proxy Git de Cloud Manager. (CMGR-82704)
* No se mostraban errores de nombre de token de acceso al crear o cambiar el nombre de los tokens. Al crear o cambiar el nombre de un token de acceso al repositorio, no aparecían en la interfaz de usuario errores como un nombre que ya estaba en uso o un nombre reservado, lo que dejaba a los usuarios sin comentarios. Estos mensajes de validación ahora se muestran correctamente. (CMGR-81582)


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


