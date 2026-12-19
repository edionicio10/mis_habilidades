# Artefactos QA

Usa «pendiente» o «sin datos» cuando corresponda. Distingue diseño, implementación y ejecución. Identifica versión/commit, entorno, fecha y fuente de las evidencias.

## Plan de Pruebas

Objetivo, alcance y exclusiones; requisitos y criterios de aceptación; arquitectura; entorno y dependencias; datos de prueba y aislamiento; estrategia por riesgo; niveles unitario/integración/E2E; casos negativos, alternativos y límite; seguridad, rendimiento, mantenibilidad, observabilidad y documentación; criterios de entrada/salida; herramientas; riesgos y pendientes.

## Matriz de Casos

| ID | Requisito/criterio | Nivel/tipo | Descripción y precondiciones | Pasos/datos | Resultado esperado | Estado | Resultado observado/evidencia | Defecto |
|---|---|---|---|---|---|---|---|---|

Estados: diseñado, implementado sin ejecutar, aprobado, fallido, bloqueado, no ejecutado, N/A con motivo. Para resumir ejecución, los ejecutados son aprobados + fallidos; informa bloqueados y no ejecutados aparte. Conserva historial de reintentos.

## Informe de Cobertura

| Dimensión | Numerador/denominador | Fuente/comando | Versión/entorno | Valor medido | Meta/estimación | Limitaciones |
|---|---|---|---|---|---|---|

Separa cobertura de líneas/ramas/funciones, requisitos, contratos de integración y journeys E2E. No trates mocks como verificación de proveedores reales. Incluye totales de casos, fallos y bloqueos. Toda estimación debe indicar método y supuestos.

## Registro de Defectos

| ID | Título/componente | Severidad P0–P3 | Impacto | Prioridad | Estado | Responsable propuesto | Evidencia/caso |
|---|---|---|---|---|---|---|---|

Por defecto añade versión, entorno, precondiciones, reproducción, esperado/observado, mitigación, corrección esperada, retest y regresión. Estados sugeridos: abierto, en corrección, pendiente de retest, cerrado con evidencia, reabierto. Registra hipótesis no confirmadas en riesgos.

## Informe de Liberación y resumen PMO

Versión, alcance validado/excluido, estado de calidad y evidencia; casos ejecutados/aprobados/fallidos/bloqueados/no ejecutados; cobertura medida y estimada separadas; defectos abiertos; riesgos residuales y aceptación verificable; recomendación GO, GO WITH RISKS o NO GO; motivo, condiciones y pendientes.

| Dimensión crítica | Criterio de salida | Evidencia | Estado | Pendiente |
|---|---|---|---|---|
| Funcionalidad | | | | |
| Código y arquitectura | | | | |
| Seguridad | | | | |
| Rendimiento y escalabilidad | | | | |
| Mantenibilidad | | | | |
| Observabilidad | | | | |
| Documentación | | | | |

P0/P1 abiertos o evidencia crítica insuficiente impiden recomendar GO. GO WITH RISKS requiere mitigaciones y aceptación explícita de riesgos no bloqueantes; sin ella la recomendación es condicionada. No presentes una recomendación como aprobación humana.

Plan de remediación: defecto/riesgo, tarea, prioridad, dependencia, responsable propuesto, criterio de cierre y prueba de reevaluación. Concluye con decisiones necesarias y siguientes pasos para PMO.
