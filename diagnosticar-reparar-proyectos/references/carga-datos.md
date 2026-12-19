# Diagnóstico de carga de documentos y datos

Seleccionar las comprobaciones aplicables al formato y al flujo real. No incorporar formatos nuevos sin que el alcance lo requiera.

## Entrada y procesamiento

- Confirmar que existe la función de carga en el punto de entrada ejecutado. Distinguir carga, formulario manual, descarga e importación mediante CLI. Si la capacidad falta, explicarlo y determinar si implementarla está dentro del objetivo solicitado.
- Reproducir con archivos sintéticos pequeños y después con un ejemplo representativo anonimizado cuando sea necesario. Verificar archivo vacío, formato no admitido, archivo malformado y límites de tamaño pertinentes.
- Contrastar extensión, tipo declarado y estructura real. Revisar codificación, delimitadores, hojas de cálculo, columnas requeridas, fechas, separadores decimales y valores ausentes según el contrato del proyecto.
- Comprobar posición del cursor en streams, lecturas repetidas, cierres prematuros y reutilización de buffers. Conservar el archivo original; evitar reemplazos silenciosos y nombres que permitan escapar del directorio de destino.
- Revisar dependencias de parsers y manejo de excepciones. Distinguir documentos con texto de imágenes escaneadas; no afirmar extracción u OCR si no se ejecutaron.

## Streamlit

- Revisar st.file_uploader, claves de widgets, formularios y momento del envío; verificar límites de subida, configuración efectiva y límites del proxy si existen.
- Seguir los reruns: comprobar que el archivo y los resultados se mantienen o invalidan correctamente en session_state. No conservar datos de otro proyecto u organización al cambiar el contexto.
- Revisar cache_data y cache_resource según su función y versión. Comprobar que las claves y el alcance de caché no reutilicen resultados incompatibles o datos privados entre sesiones.
- Evitar procesamiento o escrituras duplicadas en cada rerun. Comprobar idempotencia, reintentos y mensajes que reflejen el estado real de la operación.
- Preferir AppTest para comportamientos que soporte la versión instalada; comprobar flujos de carga en navegador si no puede reproducirlos. No sustituir esa verificación por pruebas de presencia de tokens.

## Servicios y persistencia

- Verificar esquemas, conversiones y contratos entre UI y servicios. Seguir identificadores de proyecto, organización y ejecución de extremo a extremo.
- Revisar rutas relativas al directorio de trabajo, permisos, archivos temporales, transacciones, bloqueos SQLite y conexiones cuando intervengan en el fallo.
- Comprobar qué ocurre ante duplicados, fallo a mitad de proceso, reintento y cambio de sesión. Evitar registros parciales o asociación con un proyecto incorrecto.
- Para procesamiento por modelos o APIs, comprobar timeouts, tamaño de entrada, respuesta y errores del proveedor sin exponer credenciales. Usar dobles de prueba identificados cuando el acceso real no esté disponible.

## Criterio de cierre

El flujo debe aceptar una entrada válida, conservar su asociación correcta, producir el resultado esperado y mostrar errores útiles ante entradas inválidas. Registrar exactamente qué formatos, recorridos y entornos se verificaron; dejar el resto como pendiente.
