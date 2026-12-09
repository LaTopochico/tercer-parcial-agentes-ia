# Resultados de las pruebas del Caso 2

Pruebas hechas en n8n el 9 de diciembre de 2026 con los 6 expedientes de `3-expedientes`. Cada fila es lo que regresó el nodo "Integra los resultados de ambos agentes".

| Expediente | Tipo | Error escondido | Resultado | Quién lo detectó |
|---|---|---|---|---|
| STB-2026-0201 | Correcto | Ninguno | correcto → se envía al personal responsable | — |
| STB-2026-0202 | Correcto | Ninguno | correcto → se envía al personal responsable (segunda prueba, ver nota) | — |
| STB-2026-0203 | Correcto | Ninguno | correcto → se envía al personal responsable | — |
| STB-2026-0204 | Con error | Meropenem cobrado sin antibiograma ni cultivo | requiere corrección | Agente Auditor de Cuenta y regla del antibiótico |
| STB-2026-0205 | Con error | CPT 47562 (colecistectomía) con diagnóstico de apendicitis K35.80 | requiere corrección | Regla CIE-10 contra CPT |
| STB-2026-0206 | Con error | Tomografía cobrada dos veces el mismo día | requiere corrección | Los dos agentes |

Nota sobre STB-2026-0202: en la primera prueba el Agente Auditor encontró que la nota de alta decía "Paracetamol 1 g" y el estado de cuenta cobraba "Paracetamol 500 mg tabletas". Era un error de nuestros documentos de prueba, no del agente, así que lo corregimos en el estado de cuenta. Al volver a correrlo salió correcto y se armó el borrador de la Carta Pase.

Lo que aprendimos en las pruebas:

- Al principio la póliza tenía renglones muy largos y el OCR los marcaba como ilegibles. Arreglamos el formato de las tablas.
- Gemini a veces manda su respuesta partida en varias partes. El nodo que integra los resultados ahora junta todas las partes antes de leer el JSON.
- El agente no detectó por sí solo que el CPT no correspondía al diagnóstico (expediente 0205). Por eso agregamos en el código una tabla pequeña de diagnósticos y códigos CPT válidos (pestaña "Catálogo CIE-10 y CPT" de la hoja).
