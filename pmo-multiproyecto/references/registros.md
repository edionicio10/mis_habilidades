# Registros de gestión

Usar solo registros confirmados. Campos desconocidos: null en JSON o N/D en informes. Todo registro lleva id estable, fuente, fecha_actualizacion y estado_validacion. Registrar cambios con fecha, motivo, responsable y valores anterior/nuevo cuando correspondan.

## Portfolio y producto
Proyecto: id, nombre, ecosistema, producto_id, objetivo_ids, alcance, exclusiones, estado, sponsor, responsable, fecha_inicio, fecha_objetivo, presupuesto, moneda, coste_real, capacidad, avance, fuente_avance.
Producto: id, nombre, objetivos, usuarios, propuesta_valor, indicadores, proyecto_ids, roadmap_ids.
Objetivo: id, descripción, indicador, línea_base, meta, horizonte, responsable.
Roadmap/plan director: id, objetivo_ids, iniciativa_ids, hitos, horizonte, dependencias, decisiones, restricciones de arquitectura y recursos.

## Trabajo y entregas
Elemento: id, proyecto_id, tipo, parent_id, objetivo_ids, título, descripción, criterios_aceptacion, prioridad, motivo_prioridad, esfuerzo, unidad_esfuerzo, confianza, riesgo, impacto, método_priorizacion, entradas_puntuacion, estado, responsable, dependencias, sprint_id, release_id, evidencia_terminado.
Sprint: id, proyecto_id, inicio, fin, objetivo, capacidad, unidad_capacidad, backlog_ids, entregables, riesgos, criterio_terminado, observaciones_diarias.
Release: id, proyecto_id, fecha_propuesta, alcance_ids, entregables, evidencia_QA, bloqueos, responsable, estado_aprobacion.

## Riesgos y dependencias
Riesgo: id, proyecto_ids, descripción_causa_evento_efecto, probabilidad, impacto, puntuacion, nivel, prioridad_respuesta, mitigacion, contingencia, disparador, responsable, fecha_revision, estado.
Dependencia: id, tipo, proveedor_id, consumidor_id, elemento_origen, elemento_destino, condición_desbloqueo, fecha_necesaria, fecha_prevista, responsable, estado, impacto_retraso.
Conflicto/decisión: id, proyecto_ids, descripción, evidencia, alternativas, impactos, recomendación, justificacion, decisor, estado_aprobacion.

## Arquitectura, agentes e indicadores
Componente: id, proyecto_ids, tipo, propósito, propietario, datos_tratados, integracion_ids, estado_actual_o_propuesto.
Integración: id, origen_id, destino_id, API_o_mecanismo, autenticacion_conocida, contrato, dependencias, riesgos. Nunca registrar secretos.
Encargo de agente: id, rol, objetivo, entradas, entregable, criterio_aceptacion, dependencias, estado, evidencia, responsable_revision.
Indicador: id, categoría, nombre, valor, unidad, periodo, fórmula, fuente, fecha_corte, cobertura, confianza.

## Plan 30/60/90
Por horizonte: objetivo_ids, resultado_esperado, acciones_ids, proyecto_ids, prioridad, responsable, capacidad_requerida, dependencias, riesgos, métrica_éxito, criterio_salida y decisión_pendiente. Las fechas son propuestas hasta validación.
