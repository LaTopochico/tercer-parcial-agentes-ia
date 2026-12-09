# Caso 3 – Financiera Impulso PyME

Dos agentes hechos en n8n con Gemini que revisan una solicitud de crédito. El Agente Extractor y Normalizador Financiero lee el estado de cuenta de seis meses y calcula el flujo de efectivo sin contar los traspasos entre cuentas propias. El Agente de Cumplimiento (KYC/PLD) revisa la Constancia de Situación Fiscal, el acta constitutiva, las facultades del representante legal y la lista 69-B. Con eso se arma el Credit Risk Memo: si no hay alertas va al Comité de Crédito y si hay alertas va a revisión del personal de riesgo y cumplimiento.

| Carpeta | Contenido |
|---|---|
| `1-analisis` | Análisis del caso (Módulos 1, 2, 4 y 5) en PDF |
| `2-prompts` | System prompts de los dos agentes |
| `3-expedientes` | 6 solicitudes de prueba (estado de cuenta, CSF y acta constitutiva): 3 correctas y 3 con errores |
| `4-n8n` | Flujo de n8n (se importa con *Import from File*) |
| `5-google-sheets` | Hoja con la lista 69-B simulada y los resultados |
| `6-evidencias` | Resultados de las pruebas |
