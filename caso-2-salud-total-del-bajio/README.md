# Caso 2 – Salud Total del Bajío

Dos agentes hechos en n8n con Gemini que revisan el expediente de un paciente antes de mandarlo a la aseguradora. El Agente de Triaje Clínico-Administrativo revisa el diagnóstico CIE-10, los procedimientos CPT y la póliza, y prepara el borrador de la Carta Pase. El Agente Auditor de Cuenta revisa los cargos del estado de cuenta. Si todo está bien, el expediente pasa al personal responsable para que lo autorice; si hay errores, se manda al personal administrativo.

| Carpeta | Contenido |
|---|---|
| `1-analisis` | Análisis del caso (Módulos 1, 2, 4 y 5) en PDF |
| `2-prompts` | System prompts de los dos agentes |
| `3-expedientes` | 6 expedientes de prueba (nota de alta, póliza y estado de cuenta): 3 correctos y 3 con errores |
| `4-n8n` | Flujo de n8n (se importa con *Import from File*) |
| `5-google-sheets` | Hoja con los resultados y el catálogo de códigos |
| `6-evidencias` | Captura del flujo y resultados de las pruebas |
