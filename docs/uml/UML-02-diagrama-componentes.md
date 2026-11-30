# UML-02 — Diagrama de componentes

| Campo | Valor |
|---|---|
| **Identificador** | `UML-02` |
| **Responsable** | Matías Santos (Arquitectura y Documentación) |
| **Estado** | Actualizado según el diagrama de componentes en PNG |
| **Fecha de revisión** | 2026-11-29 |
| **Referencias** | `ADR-000`, `ADR-001`, `ADR-002`, `ADR-003`, `ADR-004`, `MOD-01` |
| **Diagrama vigente y fuente editable** | [DC_HW.drawio.png](DC_HW.drawio.png), con el modelo de draw.io incorporado |
| **Correspondencia con el código** | `frontend/src/`, `backend/app/`, `opsx/docker-compose.yml` |

## 1. Alcance

Vista lógica de los componentes principales de HumWorld según el nuevo diagrama `DC_HW.drawio.png`. Se organiza en **Presentación**, **Lógica de negocio**, **Modelo** y **Servicios externos**. Dentro de Lógica de negocio se agrupan los **Controladores**; dentro de Modelo se distingue la **Base de datos**.

Estas agrupaciones describen responsabilidades, no microservicios ni unidades de despliegue independientes. El frontend consume la API REST; el backend reúne los servicios de aplicación, el planificador y el acceso a datos. Los componentes del dibujo pueden reunir varios módulos del repositorio.

El modelo de datos se detalla en [MOD-01](MOD-01-modelo-er-inicial.md); los casos de uso, en [UML-01](UML-01-casos-de-uso.md). Puertos, variables de entorno y contenedores se documentan en [opsx](../../opsx/README.md).

## 2. Diagrama vigente

![Diagrama de componentes de HumWorld: presentación, lógica de negocio, modelo y servicios externos](DC_HW.drawio.png)

[Abrir el PNG en tamaño completo](DC_HW.drawio.png).

Los rectángulos con icono UML representan componentes y los contenedores agrupan sus responsabilidades. Las conexiones emplean interfaces ofrecidas y requeridas: el **círculo** representa el servicio ofrecido por el proveedor y el **semicírculo** representa el servicio requerido por el consumidor. Las etiquetas identifican los servicios intercambiados, como «Inicio y cierre de sesión», «Solicita captura» y «Accede al almacenamiento persistente».

El PNG es el artefacto vigente y contiene su modelo editable de draw.io. Sustituye a la representación anterior en PlantUML y SVG; no requiere ejecutar PlantUML ni Graphviz para visualizarlo o mantenerlo.

## 3. Responsabilidades y correspondencia con el código

Los nombres de los componentes corresponden al PNG; las responsabilidades internas se resumen bajo esas agrupaciones. En cada celda, las rutas parten de la raíz del repositorio y los nombres abreviados comparten el directorio de la primera ruta.

| Grupo | Componente del diagrama | Responsabilidad | Implementación principal |
|---|---|---|---|
| Presentación | Panel de administración | Gestiona fuentes, canales, diccionario y parámetros; permite captura y purgado manuales e integra la sesión administrativa. | `frontend/src/features/auth/`, `frontend/src/features/sources/`, `frontend/src/features/dictionary/`, `frontend/src/features/config/` y sus vistas en `frontend/src/pages/` |
| Presentación | Dashboard | Presenta mapa, evolución, nube de palabras, noticias influyentes y desglose de términos. | `frontend/src/features/dashboard/`, `frontend/src/pages/Dashboard/` |
| Presentación | Landing Pública | Presenta la portada y una previa de resultados; consulta datos reales y conserva ejemplos si no obtiene datos utilizables. | `frontend/src/features/landing/` |
| Lógica de negocio | API REST | Expone los casos de uso, valida solicitudes, aplica el control de acceso administrativo y serializa respuestas. | `backend/app/api/`, `backend/app/main.py`, `backend/app/auth.py` |
| Lógica de negocio / Controladores | Captura y procesamiento de noticias | Descarga feeds, coordina el análisis de sentimiento y la atribución geográfica, y guarda los resultados. Agrupa los servicios de procesamiento que antes se representaban por separado. | `backend/app/services/capture.py`, `sentiment_analysis.py`, `sentiment_engine.py`, `geographic_attribution.py` |
| Lógica de negocio / Controladores | Gestión administrativa | Aplica las reglas de fuentes, canales, diccionario y configuración. Proporciona periodicidad y caducidad, y solicita reprogramar tareas al cambiar la periodicidad. | `backend/app/services/sources.py`, `channels.py`, `dictionary.py`, `configuration.py`, `sentiment_configuration.py` |
| Lógica de negocio / Controladores | Purgado de noticias | Elimina noticias según la caducidad configurada, mediante ejecución manual o programada. | `backend/app/services/purging.py` |
| Lógica de negocio / Controladores | Consultas analíticas | Recupera agregados, evolución, términos influyentes, ranking y desglose de noticias para las vistas públicas. | `backend/app/services/dashboards.py` |
| Lógica de negocio | Planificador de tareas | Ejecuta periódicamente captura y purgado con APScheduler. | `backend/app/scheduler.py` (`CaptureScheduler`) |
| Modelo | Repositorios de datos | Consultan y guardan recursos, persisten noticias procesadas, eliminan noticias caducadas y recuperan resultados analíticos. | `backend/app/repositories/` |
| Modelo | Persistencia SQLAlchemy | Proporciona modelos ORM, motor y sesiones para ejecutar las operaciones de los repositorios. | `backend/app/models/`, `backend/app/database.py` |
| Modelo / Base de datos | PostgreSQL DB | Almacena noticias, términos, fuentes, configuración y atribuciones geográficas. | Modelos y migraciones de `backend/`; servicio PostgreSQL en `opsx/docker-compose.yml` |
| Servicios externos | CDN de cartografía — jsDelivr | Proporciona la geometría del mapa del dashboard. La landing utiliza cartografía empaquetada localmente. | `frontend/src/features/dashboard/presentation/DashboardMap.tsx`, `frontend/src/features/landing/presentation/WorldMap.tsx` |
| Servicios externos | Feeds RSS | Proporcionan las noticias de los medios configurados. | `HttpxFeedparserClient` en `backend/app/services/capture.py` |
| Servicios externos | Clerk | Proporciona identidad y sesiones administrativas. | `frontend/src/features/auth/`, `backend/app/auth.py` |

## 4. Interfaces y flujos principales

| Relación del PNG | Servicio representado |
|---|---|
| Panel de administración ↔ Clerk | Inicio y cierre de sesión. |
| Panel de administración ↔ API REST | Gestión, captura y purgado bajo demanda. |
| Dashboard ↔ API REST | Consultas del dashboard, con la etiqueta «Manejo de términos» en el dibujo. La edición del diccionario pertenece al panel de administración. |
| Landing Pública ↔ API REST | Previa de resultados. |
| Dashboard ↔ CDN de cartografía — jsDelivr | Geometría del mapa. |
| API REST ↔ Controladores | Solicitud de captura, operaciones administrativas, solicitud de purgado y obtención de resultados. |
| Captura y procesamiento de noticias ↔ Feeds RSS | Descarga de noticias. |
| Gestión administrativa ↔ Purgado de noticias | Obtención de la caducidad configurada. |
| Gestión administrativa ↔ Planificador de tareas | Consulta de periodicidad y reprogramación de tareas. |
| Planificador de tareas ↔ Captura y procesamiento / Purgado | Ejecución de capturas y purgado periódicos. |
| Controladores ↔ Repositorios de datos | Obtención y almacenamiento de noticias y recursos, eliminación de noticias caducadas y recuperación de agregados, ranking y desglose. |
| Repositorios de datos ↔ Persistencia SQLAlchemy ↔ PostgreSQL DB | Ejecución de operaciones y acceso al almacenamiento persistente. |

Las conexiones resumen contratos lógicos; no introducen nuevas interfaces de código. En particular:

- **Acceso público y administrativo.** La landing y el dashboard consumen consultas públicas. Las operaciones de administración requieren un token Bearer válido en la API, además del guard del navegador.
- **Sesión.** El backend valida el token de Clerk con la clave pública configurada; el diagrama no implica una llamada remota a Clerk por cada petición. HumWorld no mantiene una tabla propia de usuarios ni una lista paralela de administradores. Véase [autenticación con Clerk](../operations/clerk-authentication.md).
- **Procesamiento.** Captura y procesamiento de noticias reúne el motor de sentimiento y el reconocedor geográfico. La captura no llama al endpoint de análisis puntual; el desglose analítico utiliza resultados persistidos.
- **Planificación.** Los trabajos programados son captura y purgado, y comparten la periodicidad configurada. El planificador vive dentro del backend; el despliegue actual requiere una sola instancia de Uvicorn para evitar tareas duplicadas. Véase [backend](../../backend/README.md).

## 5. Relación con las decisiones de arquitectura

La vista conserva las tres capas de [ADR-000](../adr/ADR-000-arquitectura-tres-capas.md): Presentación, Lógica de negocio y datos, esta última rotulada **Modelo** en el PNG. Servicios externos reúne las dependencias ajenas a HumWorld. Controladores agrupa los servicios de aplicación; no equivale únicamente a los routers HTTP de `backend/app/api/`.

El procesamiento y las consultas corresponden a [ADR-001](../adr/ADR-001-algoritmo-calculo-humor.md) y [ADR-002](../adr/ADR-002-criterio-noticia-influyente.md). El stack se describe en [ADR-003](../adr/ADR-003-stack-tecnologico.md), y la organización interna del frontend, en [ADR-004](../adr/ADR-004-arquitectura-interna-frontend.md).

La separación entre repositorios y persistencia resume la estructura principal, sin afirmar un aislamiento absoluto en todos los archivos: algunos servicios usan tipos ORM o de repositorios, y `warn_if_scale_differs_from_dictionary()` contiene una consulta SQLAlchemy de diagnóstico durante el arranque. Esa excepción respecto de `ADR-000` R-3 queda fuera de las dependencias principales del dibujo.

## 6. Mantenimiento del diagrama

1. Abrir [DC_HW.drawio.png](DC_HW.drawio.png) en draw.io / diagrams.net para editar el modelo incorporado.
2. Exportar nuevamente como PNG con los datos del diagrama incluidos y guardar en la misma ruta, para conservar tanto la visualización como la edición posterior.
3. Actualizar esta página si cambian los componentes, sus interfaces o su correspondencia con el código, y revisar la fecha de revisión.

La ruta de esta página se conserva como referencia documental de `UML-02` para los enlaces del README y los cierres de sprint.

*Documento UML-02 — Proyecto HumWorld, Universidad Andrés Bello, curso Uso de IA en Ingeniería de Software 2026-27.*
