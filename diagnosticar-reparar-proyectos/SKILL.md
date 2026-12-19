---
name: diagnosticar-reparar-proyectos
description: Revisar integralmente proyectos de software, reproducir problemas, corregir sus causas y verificar resultados. Usar para diagnóstico y reparación de aplicaciones existentes, incluidos fallos de carga de documentos o datos en Streamlit, e implementar mejoras directamente relacionadas con los problemas detectados.
---

# Diagnosticar y reparar proyectos

Resolver los problemas del proyecto indicado con cambios verificables y proporcionales. Responder en español salvo preferencia del usuario. La revisión puede abarcar todo el repositorio; la implementación debe mantenerse dentro del objetivo solicitado. Si el usuario solicita solo diagnóstico, no modificar código.

## Reconocer el proyecto

1. Resolver la ruta a partir del contexto accesible. Leer las instrucciones AGENTS.md aplicables, documentación de ejecución, manifiestos, configuración de ejemplo y pruebas. Consultar el estado de Git y preservar cambios preexistentes. No asumir una ruta, stack o versión por el nombre del proyecto.
2. Identificar puntos de entrada, interfaz, servicios, contratos, persistencia, integraciones y despliegue. Examinar todo el proyecto por capas, excluyendo dependencias vendorizadas, entornos virtuales, binarios y datos masivos. Profundizar en el recorrido afectado; no afirmar revisión exhaustiva de archivos no inspeccionados.
3. Comprobar qué aplicación, entorno, versión y directorio de trabajo se ejecutan realmente. Contrastar interfaz y comportamiento observados con el código antes de diagnosticar. Si falta un dato necesario, pedir el error, los pasos o un ejemplo mínimo anonimizado y continuar las comprobaciones independientes.

## Usar las especialidades disponibles

Descubrir las skills y herramientas disponibles en la sesión y leer las instrucciones de las pertinentes antes de aplicarlas. Los nombres siguientes son referencias a complementos personales; no suponer que están instalados ni inventar herramientas:

| Capacidad | Skill de referencia | Cuándo utilizarla |
|---|---|---|
| Auditoría de software | auditor-tecnico-software:auditoria-tecnica | Evidencias, riesgos y preparación técnica |
| Auditoría transversal | auditor-tecnico-ia:auditoria-integral | Problemas que atraviesan varias capas operativas |
| Implementación | desarrollador-full-stack-ia:desarrollo-full-stack | Correcciones de código e integraciones |
| Pruebas | qa-tecnico-ia:qa-tecnico | Reproducción, regresiones y criterios de aceptación |
| Arquitectura | arquitecto-empresarial-ia:arquitectura-empresarial | Contratos, límites y causas estructurales |
| Entorno y operación | especialista-devops-ia:devops | Dependencias, Docker, configuración y ejecución |
| Coordinación técnica | lider-tecnico-ia:tech-lead | Priorizar varias correcciones relacionadas |
| Automatizaciones | ingeniero-automatizaciones-ia:automatizaciones | Workflows, webhooks y procesamiento automatizado |

Aplicar solo las especialidades necesarias. No cargar todos los complementos por defecto ni duplicar sus instrucciones. Si alguno falta, informar la limitación y continuar con las capacidades disponibles. Para instalar otro complemento, comprobar su procedencia, capacidades y permisos; respetar la autorización vigente. No delegar en agentes independientes salvo autorización explícita aplicable; utilizar una skill no equivale a lanzar un agente.

Para Streamlit, usar developing-with-streamlit cuando esté disponible y ejecutar su descubrimiento con la ruta real del proyecto. Consultar únicamente las referencias pertinentes a la versión instalada. Si faltan referencias locales, utilizar documentación oficial compatible y dejar constancia; no actualizar Streamlit solo para obtener documentación.

## Diagnosticar con evidencia

Reproducir cada fallo prioritario con pasos concretos y datos de prueba. Registrar comportamiento esperado, resultado observado y evidencia (archivo y línea, error, prueba o log depurado). Separar defectos confirmados, hipótesis y comprobaciones bloqueadas.

Seguir el dato desde la entrada hasta el resultado: interfaz → validación → transformación → servicio → persistencia → lectura o exportación. Comprobar configuración y contratos en los límites. Para cargas de archivos y datos, consultar [references/carga-datos.md](references/carga-datos.md).

Priorizar pérdida o corrupción de datos, aislamiento y seguridad, bloqueos funcionales y después defectos secundarios. Definir criterios de aceptación observables para cada corrección. No convertir hallazgos incidentales en una reescritura general.

## Corregir y verificar

- Implementar la solución más pequeña que resuelva la causa. Reutilizar servicios y convenciones existentes; mantener los contratos y documentar cambios de comportamiento necesarios.
- Preservar datos y cambios del usuario. No eliminar bases, documentos ni configuraciones para hacer pasar pruebas. Usar directorios temporales y bases aisladas; no registrar secretos o contenido sensible.
- Corregir y comprobar en iteraciones. Tras dos intentos fallidos sobre la misma hipótesis, revisar la causa y la evidencia antes de insistir; si existe un bloqueo externo, explicar lo que falta y avanzar en lo independiente.
- Ejecutar pruebas relevantes existentes y añadir regresiones cuando el comportamiento modificado lo justifique. Cubrir el caso que fallaba, un caso válido y errores pertinentes. Las pruebas deben comprobar resultados; buscar texto en código o comprobar que existe un archivo no demuestra funcionalidad.
- Usar el entorno y gestor del proyecto. Ejecutar compilación, tipos, lint o integración cuando correspondan. Ampliar las pruebas si los cambios afectan contratos compartidos. Verificar la interfaz con las herramientas disponibles; distinguir validación de lógica y comprobación real en navegador.
- Identificar mocks y servicios externos no comprobados. No presentar una simulación como integración real ni una prueba pendiente como aprobada.
- Continuar hasta completar las correcciones autorizadas o identificar un impedimento concreto. No pedir aprobación para cada edición reversible. Despliegues, operaciones destructivas, migraciones de riesgo o acciones externas requieren la autorización que corresponda a su alcance.

## Entregar

Informar de forma proporcional:

1. Problemas confirmados y causa, con evidencia.
2. Correcciones aplicadas y archivos relevantes.
3. Comprobaciones ejecutadas y resultados, distinguiendo fallidas, omitidas o bloqueadas.
4. Riesgos o pendientes concretos y pasos para reproducir o verificar el flujo corregido.

No afirmar que todo el proyecto está libre de errores ni listo para producción por una revisión parcial. Si el usuario solicita un informe persistente, seguir las convenciones del repositorio; no crear documentación auxiliar por defecto.
