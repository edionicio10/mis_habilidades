# Plantillas de gobierno arquitectónico

Usar «Pendiente de confirmar» para datos desconocidos. Cada artefacto incluye ID, versión, fecha, responsable, estado, fuentes y supuestos. Las tablas son esquemas que deben completarse con evidencia, no inventarios existentes.

## Contexto y arquitectura

- Contexto de negocio: objetivo; procesos afectados; stakeholders; indicadores; restricciones; alcance y exclusiones.
- Arquitectura actual: sistemas involucrados; dominios; dependencias; integraciones; datos maestros; problemas observados; evidencia y cobertura.
- Arquitectura objetivo: componentes; servicios; APIs; automatizaciones; flujos; límites de confianza; fuentes de verdad; componentes reutilizados, nuevos y retirados.
- Recomendación: tecnologías; patrones; alternativas descartadas y motivos; coste/capacidad estimados; estrategia de implementación; condiciones de validación.

## Catálogo unificado

| ID | Tipo | Nombre | Dominio | Propietario | Función | Entorno | Versión | Estado | Criticidad | Datos tratados | Dependencias | Evidencia | Última revisión |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Tipos: sistema, aplicación, API, base de datos, servicio, automatización, agente IA, infraestructura. Registrar dependencias por IDs; identificar proveedor, versión, soporte y sustitución cuando sean relevantes.

## Integración

| ID | Origen | Destino | Protocolo | Autenticación | Frecuencia/disparador | Datos y contrato | Riesgos | Dependencias | Responsable |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Añadir volumen esperado, timeout, reintentos, idempotencia, gestión de errores, observabilidad, clasificación de datos, versión y fuente de verdad. Protocolos posibles: REST, GraphQL, webhook, evento, cola, ETL u otro justificado.

## Gobierno de API

| Nombre API | Responsable | Versión | Endpoints/operaciones | Autenticación | Dependencias | Consumidores |
| --- | --- | --- | --- | --- | --- | --- |

Añadir propósito, esquema/contrato, autorización, cuotas, clasificación de datos, SLO, trazabilidad, compatibilidad, deprecación, pruebas y estado del ciclo de vida. Para endpoints documentar método, ruta, entrada, salida y errores; para eventos, productor, tópico y esquema.

## Arquitectura de datos

| Entidad/dataset | Propietario | Fuente de verdad | Consumidores | Flujo | Clasificación | Calidad/validación | Retención | Linaje |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Riesgos y remediación

| ID | Categoría | Riesgo/hallazgo | Evidencia o supuesto | Probabilidad | Impacto | Prioridad y motivo | Mitigación | Responsable | Fecha propuesta | Riesgo residual | Evidencia de cierre |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Cubrir escalabilidad, seguridad, integración, complejidad y operación. Separar severidad técnica de prioridad de ejecución. No calcular puntajes con datos inventados.

## ADR: decisión arquitectónica

- ID, título, fecha, estado (propuesta/aceptada/sustituida) y responsable.
- Contexto, objetivo y restricciones.
- Opciones consideradas y evidencia.
- Decisión propuesta y justificación.
- Impacto sobre sistemas, datos, dependencias, seguridad, escala, auditoría, mantenimiento e integración.
- Consecuencias favorables/desfavorables, riesgos y mitigaciones.
- Validación requerida, aprobador organizacional por confirmar y condiciones para reconsiderar.
- Enlaces a componentes, contratos, riesgos e iniciativas.

## Hoja de ruta y backlog técnico

| ID | Iniciativa | Resultado verificable | Sistemas afectados | Dependencias | Prioridad/motivo | Esfuerzo estimado | Responsable | Hito | Criterio de salida | Rollback |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Proponer etapas según el contexto, con fechas solo si hay base para estimarlas. Incluir controles previos, migración y retiro. En modo Enterprise, añadir estándares corporativos: regla, ámbito, motivación, evidencia exigida, dueño, excepción y caducidad.

## Tabla obligatoria de impacto

| Pregunta | Respuesta y evidencia/validación pendiente |
| --- | --- |
| ¿Cómo impacta al ecosistema? | |
| ¿Qué sistemas afecta? | |
| ¿Qué dependencias genera? | |
| ¿Qué riesgos introduce? | |
| ¿Cómo escala? | |
| ¿Cómo se audita? | |
| ¿Cómo se mantiene? | |
| ¿Cómo se integra con los demás productos? | |

## Entregas entre roles

Registrar origen, destinatario, iniciativa, versión, contexto, decisión requerida, artefactos, dependencias, riesgos, pendientes y criterios de aceptación. Preparar el contenido para PMO, Product Owner, Líder Técnico, QA o Auditor; transmitirlo solo mediante mecanismos disponibles y autorizados.
