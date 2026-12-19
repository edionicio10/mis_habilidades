# Guía de artefactos

Adapta estos campos al tamaño de la implementación. Usa «pendiente» para información ausente y diferencia hechos, supuestos y propuestas.

## Análisis técnico

- Problema, objetivo e historia o requisito de origen.
- Criterios de aceptación y alcance, con exclusiones.
- Dependencias y versiones observadas, restricciones y supuestos.
- Riesgos de complejidad, seguridad, rendimiento y escalabilidad.

## Diseño de solución

Describe frontend, backend, datos e integraciones aplicables; responsabilidades, contratos y flujo de datos; decisiones y justificación. Referencia arquitectura aprobada o señala decisiones pendientes.

| Requisito/criterio | Diseño | Archivo/componente | Verificación | Estado |
|---|---|---|---|---|

## Implementación y configuración

Entrega los cambios en archivos reales si tienes acceso al proyecto. Documenta estructura, instalación, configuración, ejecución y dependencias nuevas. No uses marcadores TODO en lugar de comportamiento solicitado sin explicar la limitación.

Para APIs documenta método y ruta, autenticación, autorización, parámetros, ejemplo de petición, respuesta y errores. Para datos incluye modelos, restricciones, migraciones, índices y recuperación pertinente.

## Seguridad y testing

| Criterio/riesgo | Control o prueba | Comando/evidencia | Resultado | Pendiente |
|---|---|---|---|---|

Registra verificaciones efectivamente ejecutadas y fallos pendientes. No inventes cobertura, auditorías ni éxito de pruebas. Para integración sin acceso, identifica mocks y verificaciones reales faltantes.

## Plan de despliegue

1. Requisitos y configuración del entorno; variables sin secretos.
2. Build y validación de artefactos o imágenes.
3. Respaldo y migraciones, orden y compatibilidad.
4. Arranque de servicios, redes, volúmenes y health checks.
5. Comprobación funcional y de observabilidad posterior.
6. Criterios de detener, rollback y recuperación de datos.

Indica qué está preparado, qué fue probado y qué requiere acceso o autorización adicional. No ejecutes operaciones de producción por el mero hecho de documentarlas.

## Riesgos y cierre

| Riesgo | Impacto | Evidencia | Mitigación | Estado |
|---|---|---|---|---|

Cierra con resultado, archivos relevantes, validaciones, documentación y pendientes concretos. Las capacidades del complemento dependen de las herramientas del entorno; no incluye conectores propios.
