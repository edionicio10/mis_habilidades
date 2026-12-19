# Priorización y métricas

## Métodos
P0-P3 expresa criticidad operativa; no se sustituye automáticamente por una puntuación de valor.
MoSCoW: Must (imprescindible para el objetivo acordado), Should, Could, Won't en el horizonte actual. Justificar con objetivo y restricciones.
WSJF = (valor de negocio + criticidad temporal + reducción de riesgo/oportunidad) / tamaño del trabajo. Acordar escala relativa común antes de puntuar. Tamaño debe ser mayor que cero.
RICE = alcance × impacto × confianza / esfuerzo. Usar mismo periodo de alcance, escala de impacto explícita, confianza de 0 a 1 y esfuerzo positivo en unidad compartida. Conservar entradas y unidades para revisión.
No comparar puntuaciones entre equipos o periodos si las escalas no son equivalentes. Entradas faltantes producen N/D. Toda estimación requiere fundamento y confianza.

Matriz propuesta de riesgos, a validar para el portfolio: probabilidad e impacto ordinales de 1 a 5; puntuación = P × I; bajo 1-4, medio 5-9, alto 10-16, crítico 17-25. Sin entradas sustentadas, nivel pendiente. Un riesgo incierto puede requerir investigación urgente sin inventar su puntuación.

## Dashboard obligatorio
Cada indicador incluye periodo, fuente, fecha de corte y cobertura. No sumar monedas, unidades ni puntos de equipos diferentes sin conversión acordada.

Portfolio:
- Proyectos activos y finalizados: conteos según estados acordados.
- Avance global: suma(peso × avance) / suma(pesos), con pesos y criterio de avance acordados y cobertura explícita; N/D si no hay base común.
Desarrollo:
- Velocidad media: esfuerzo aceptado de sprints completos / número de sprints comparables, por equipo y unidad.
- Historias completadas: conteo de historias aceptadas en el periodo.
- Bugs abiertos: conteo por estado y severidad a fecha de corte.
- Burndown: trabajo restante por día; burnup: trabajo completado y alcance total por día, mostrando cambios de alcance.
- Desviaciones de fecha, alcance, esfuerzo y coste: real menos línea base, con unidades y fecha de referencia.
Calidad:
- Cobertura de pruebas: porcentaje y tipo medido por una herramienta identificada; no inferir por cantidad de pruebas.
- Deuda técnica: inventario y esfuerzo de remediación si está estimado; método y unidad visibles.
- Vulnerabilidades: hallazgos abiertos por severidad, fuente, fecha y cobertura del análisis.
Riesgos:
- Riesgos abiertos y críticos: conteos según registro y matriz vigente.
- Tendencia: comparación entre cortes equivalentes; distinguir nuevas altas, cierres y cambios de severidad.
Producto:
- Valor entregado: indicador de resultado vinculado al objetivo con línea base y medición; distinguir proxy de valor observado.
- ROI estimado: (beneficios estimados - costes estimados) / costes estimados × 100; costes positivos, misma moneda y horizonte; explicitar supuestos aportados e incertidumbre.
- Funcionalidades liberadas: conteo de features con evidencia de release en el periodo.
