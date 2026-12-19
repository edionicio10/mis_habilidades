# Artefactos de automatización

Marca cada elemento como observado, propuesto, implementado o verificado. Usa «sin datos» o «pendiente» cuando falte evidencia.

## Mapa de proceso

Objetivo, alcance, disparador, fin, actores, sistemas, volumen, frecuencia, tiempos y línea base.

| Paso actual | Actor/sistema | Entrada | Acción/decisión | Salida | Tiempo | Problema/control |
|---|---|---|---|---|---|---|

Identifica tareas sin valor, duplicidad, retrabajo, esperas, cuellos de botella, errores y oportunidades. Diseña primero el proceso objetivo simplificado.

## Diseño de automatización

| Paso | Trigger/entrada | Validación/regla | Procesamiento/integración | Salida | Estado/evidencia | Excepción/compensación |
|---|---|---|---|---|---|---|

Incluye identificador de correlación, idempotencia, concurrencia, timeout, cierre y propietario. Explica qué permanece humano y por qué.

## Diagrama y puntos de control

Representa paso a paso el camino principal, decisiones, errores, espera, reintentos, revisión humana, conciliación y escalamiento. Para cada punto de control define criterio, evidencia, responsable propuesto y acción al fallar.

## Plan de integración

| Origen | Destino | Contrato/API/webhook | Autenticación | Frecuencia/trigger | Mapeo/validación | Límites | Error/reintento | Propietario |
|---|---|---|---|---|---|---|---|---|

Añade sistema de registro, resolución de conflictos, paginación, versionado, sandbox, secretos referenciados y datos sensibles. No incluyas credenciales reales.

## Gestión de errores y operación

| Fallo | Tipo | Impacto | Detección | Reintento | Compensación/conciliación | Alerta/escalamiento | Runbook |
|---|---|---|---|---|---|---|---|

Define logs, métricas, trazas, dashboard, dead-letter, reejecución segura, backup y recuperación. Diferencia diseño de pruebas ejecutadas y recuperación verificada.

## Matriz de riesgos

| Riesgo | Probabilidad | Impacto | Control | Riesgo residual | Responsable propuesto | Evidencia/estado |
|---|---|---|---|---|---|---|

Incluye pérdida o duplicación, bucles, permisos, exposición de datos, dependencia de proveedor, costes, límites, cambio de contrato, indisponibilidad y errores de IA.

## KPIs e impacto

| KPI | Fórmula | Línea base/fuente | Objetivo o escenario | Período | Supuestos | Propietario |
|---|---|---|---|---|---|---|

Incluye productividad, operación, negocio y calidad. Para ROI separa ahorro, plataforma, implementación, mantenimiento y coste de excepciones. Usa rangos y no inventes datos.

## Plan de implementación

Fases: optimización del proceso; diseño y contratos; prototipo; pruebas aisladas; piloto; despliegue gradual; operación y mejora. Para cada fase indica entregables, dependencias, responsables propuestos, esfuerzo, riesgo, métrica y criterio de salida. Incluye rollback o compensación y decisión pendiente.
