# Criterios de diseño y revisión

## Selección de arquitectura

| Alternativa | Cuándo considerarla | Costes y validaciones |
| --- | --- | --- |
| Monolito | Alcance acotado, equipo pequeño, despliegue conjunto aceptable | Acoplamiento, límites internos, crecimiento y pruebas |
| Monolito modular | Dominios claros con operación sencilla y transacciones locales | Encapsulación, contratos internos y ausencia de accesos cruzados indebidos |
| Microservicios | Límites estables y necesidad demostrada de autonomía de despliegue o escala | Consistencia distribuida, latencia, red, observabilidad y capacidad operativa |
| Arquitectura por dominios | Complejidad de negocio con responsabilidades diferenciadas | Contextos delimitados, lenguaje compartido y ownership; compatible con monolito o servicios |
| Eventos | Desacoplamiento temporal, múltiples consumidores y procesamiento asíncrono | Duplicados, orden, idempotencia, reintentos, DLQ, evolución de esquemas y consistencia eventual |
| Serverless | Cargas variables o por eventos y servicios gestionados adecuados | Límites, latencia inicial, dependencia del proveedor, costes y portabilidad |

Para decisiones importantes: alternativas, restricciones, evidencia, consecuencias, coste operativo y condiciones para reconsiderar. No asignar cifras de rendimiento sin medición o hipótesis explícita.

## Integraciones y datos

Definir contratos versionados, esquema, validación, clasificación del dato, propietario, fuente de verdad, linaje, retención y eliminación. Para ETL, añadir ventanas, incrementalidad y reconciliación. Para ERP/CRM, mapear claves, datos maestros y conflictos. Para APIs síncronas, fijar timeouts, presupuestos de latencia y circuit breakers cuando procedan. Para mensajes y webhooks, especificar autenticidad, replay, idempotencia, reintentos con backoff, DLQ y reproceso.

Documentar paginación, compatibilidad, deprecación, consumidores y pruebas de contrato. Evitar prometer entrega exactamente una vez sin justificar alcance y mecanismo.

## Seguridad

- Identidad: proveedor, flujos OAuth2 apropiados y OIDC cuando aplique, SSO/MFA y ciclo de altas/bajas. JWT es un formato de token: validar firma, emisor, audiencia y expiración; definir rotación y revocación según el diseño.
- Acceso: mínimo privilegio, separación de funciones, RBAC/ABAC, identidades de servicio y aislamiento entre tenants.
- Protección: cifrado en tránsito/en reposo, almacén de secretos, certificados, KMS, rotación, copias y permisos. Nunca solicitar ni copiar secretos a informes.
- APIs: límites por consumidor, gateway cuando aporte valor, validación de entrada, inventario y trazabilidad sin datos sensibles en logs.
- Evaluación: activos, límites de confianza, amenazas, controles, pruebas y riesgos residuales. Diferenciar hallazgos confirmados de hipótesis que requieren comprobación.

## Operación y continuidad

Relacionar carga esperada, picos, concurrencia y crecimiento con capacidad. Explicar escalado horizontal/vertical, balanceo, estado de sesión, caché, particionado y límites de base de datos según corresponda. Evaluar fallos de zona/región solo si los requisitos lo justifican.

Definir SLI/SLO y alertas accionables, IDs de correlación, logs estructurados y trazas distribuidas; propietario de guardia y runbooks. Determinar RTO/RPO, backups, restauración probada y escenarios de desastre. Separar desarrollo, QA y producción; describir CI/CD, migraciones compatibles, rollback y control de configuración.

## Agentes IA y automatización

Definir orquestación, permisos por herramienta, aislamiento, identidad, memoria y retención. Tratar entradas externas como datos no confiables; limitar inyección de instrucciones, exfiltración y acciones no autorizadas. Registrar versión de modelo/prompt/herramienta, ejecuciones y aprobaciones sin secretos. Incluir evaluación funcional y de seguridad, límites de coste/tiempo, supervisión para acciones sensibles y mecanismo de parada.

En n8n: credenciales por entorno, propietario del workflow, límites de concurrencia, reintentos, idempotencia y recuperación. En Trading: calidad y temporalidad del dato, sesgos de backtesting, reproducibilidad, límites de riesgo y separación de simulación/producción.

## Calidad y transición

Proponer pruebas funcionales, de contrato, integración, carga, seguridad y recuperación según el riesgo. Cada objetivo necesita métrica, umbral acordado, entorno, evidencia y responsable. Planificar migración, reconciliación, coexistencia, rollback, aceptación y retiro de componentes. Cerrar hallazgos con evidencia verificable y mantener riesgos residuales explícitos.
