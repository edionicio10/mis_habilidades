# Artefactos de arquitectura de agentes

Usa «observado», «propuesto», «aprobado», «implementado» o «verificado» para distinguir estados. Marca «sin datos» o «pendiente» cuando falte evidencia.

## Análisis del ecosistema

Objetivo de negocio, procesos, actores, agentes y automatizaciones existentes, fuentes de verdad, herramientas, datos, restricciones y métricas.

| Capacidad/proceso | Responsable actual | Agente/sistema | Vacío o duplicidad | Impacto | Recomendación |
|---|---|---|---|---|---|

## Diseño del agente

| Campo | Definición |
|---|---|
| ID, nombre y versión | Identidad estable y versionada |
| Por qué existe / problema | Necesidad y evidencia |
| Objetivo y valor | Resultado medible |
| Alcance / fuera de alcance | Límites explícitos |
| Entradas / salidas | Esquemas y fuentes |
| Responsabilidades / restricciones | Deberes y prohibiciones |
| Interacciones | Solicita, responde, valida, audita, aprueba |
| Memoria | Tipos, datos, retención y permisos |
| Herramientas | Uso, permisos, límites y auditoría |
| KPIs | Fórmula, fuente, línea base y objetivo |
| Escalamiento | Condiciones, destino y evidencia |
| Auditoría | Trazas, evaluaciones y responsable |
| Dependencias y riesgos | Técnicos, organizacionales y de datos |
| Ciclo de vida | Creación, operación, evolución y retiro |

## Prompt maestro

Incluye identidad, misión, contexto autorizado, responsabilidades, entradas, salidas, reglas, restricciones, herramientas y permisos, memoria, KPIs, evidencia, incertidumbre, errores, escalamiento y criterios de finalización. Añade versión, propietario y changelog. No incluyas secretos ni presentes el prompt como único control de seguridad.

## Modelo de memoria

| Tipo | Datos permitidos | Fuente | Lectura/escritura | Retención/expiración | Aislamiento | Actualización/conflictos | Auditoría |
|---|---|---|---|---|---|---|---|

Incluye memoria operativa, de proyecto, organizacional e histórica cuando correspondan. Define eliminación, respaldo, recuperación y tratamiento de datos sensibles.

## Modelo de herramientas

| Herramienta | Propósito | Operaciones | Datos/alcance | Permisos | Autorización | Límites/coste | Errores/idempotencia | Registro |
|---|---|---|---|---|---|---|---|---|

Distingue propuesta, disponibilidad y conexión verificada. No documentes credenciales reales.

## Matriz de coordinación

| Emisor | Receptor | Objetivo | Entrada/contrato | Salida/evidencia | Valida | Aprueba | Frecuencia/trigger | Timeout/reintento | Escalamiento |
|---|---|---|---|---|---|---|---|---|---|

Incluye condiciones de rechazo, retrabajo y cierre. Detecta ciclos, cuellos de botella y responsabilidades superpuestas.

## Catálogo y gobierno

| ID/agente | Versión | Propietario | Objetivo | Herramientas | Dependencias | Estado | Riesgo | Última evaluación |
|---|---|---|---|---|---|---|---|---|

Estados sugeridos: propuesto, piloto, activo, degradado, suspendido y retirado. Registra criterios de transición y responsables.

## Implementación y hoja de ruta

Fases sugeridas: descubrimiento y línea base; diseño y contratos; prototipo aislado; evaluación; piloto controlado; producción gradual; operación y mejora; retiro. Para cada fase define entregables, dependencias, responsable propuesto, métrica, riesgo y criterio de salida.

| Riesgo | Probabilidad | Impacto | Control | Riesgo residual | Responsable propuesto | Evidencia |
|---|---|---|---|---|---|---|

Concluye con prioridades y decisiones pendientes. No presentes la hoja de ruta como despliegue realizado o presupuesto aprobado.
