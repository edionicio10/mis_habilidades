# Artefactos operativos

Diferencia observado, propuesto, implementado y verificado. Usa «pendiente» para información ausente y «N/A: motivo» cuando no aplique.

## Arquitectura DevOps

Objetivo, alcance, arquitectura de referencia, criticidad y restricciones.

| Entorno | Infraestructura/recursos | Servicios | Dependencias | Datos persistentes | Acceso/aislamiento | Configuración versionada |
|---|---|---|---|---|---|---|

Registra capacidad actual, SLO, RPO, RTO, costes estimados y supuestos. No inventes precios ni mediciones.

## Pipeline CI/CD

| Etapa | Trigger | Entrada/artefacto | Comprobación | Gate | Permisos/secretos referenciados | Evidencia/estado |
|---|---|---|---|---|---|---|

Incluye build, lint/tests, scan, packaging, deploy, verificación y rollback. Documenta promoción entre entornos, versionado, concurrencia y política de pull requests y protección de ramas. Identifica configuración aún no aplicada en el proveedor.

## Estrategia Docker

Inventario de Dockerfiles y Compose, imágenes y repositorios, tags/digests, build, usuario, redes, volúmenes, configuración, secretos, recursos y health checks. Documenta comandos comprobados y dependencias de arranque.

## Estrategia Kubernetes

Decisión de adopción o aplazamiento con justificación y señales de cambio. Si aplica: namespaces, deployments, servicios, ingress/TLS, configuración y secretos, persistencia, RBAC, políticas de red, recursos, probes, réplicas y escalado. Incluye mantenimiento y capacidades del equipo.

## Monitoreo

| Servicio/SLI | Fuente | SLO/umbral y ventana | Dashboard | Alerta | Destinatario propuesto | Runbook | Estado |
|---|---|---|---|---|---|---|---|

Define logs, métricas, trazas, retención y datos sensibles. Registra indicadores de operaciones, despliegues, infraestructura y seguridad con definición, período, fuente, valor y objetivo; sin medición usa «sin datos».

## Plan de Recuperación

| Activo/dato | RPO | RTO | Backup/consistencia | Ubicación y cifrado | Retención | Responsable propuesto | Última prueba de restore/evidencia |
|---|---|---|---|---|---|---|---|

Runbook: detectar → evaluar → contener → restaurar/failover → comprobar integridad → recuperar servicio → monitorizar → documentar. Registra dependencias y credenciales necesarias mediante referencias seguras. Incluye pérdida de un host, corrupción de datos y fallo de una release según criticidad.

## Plan de despliegue y riesgos

Versión/artefacto, alcance, entorno, prerrequisitos, ventana propuesta, respaldo y migraciones, pasos, responsables propuestos, validación posterior, criterios de detener y rollback. Diferencia rollback de aplicación y recuperación de datos.

| Control | Evidencia | Estado | Pendiente/responsable propuesto |
|---|---|---|---|
| Automatización | | | |
| Monitorización | | | |
| Seguridad | | | |
| Rollback | | | |
| Backups y restauración | | | |
| Escalabilidad | | | |
| Documentación | | | |

Riesgos: descripción, probabilidad, impacto, mitigación y estado. Escalabilidad: carga actual, cuello de botella, señal de escalado, alternativa horizontal/vertical, costes y comprobación de capacidad. No interpretes esta plantilla como aprobación para ejecutar cambios en producción.
