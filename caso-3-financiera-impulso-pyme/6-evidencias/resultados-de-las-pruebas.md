# Resultados de las pruebas del Caso 3

Pruebas hechas en n8n el 9 de diciembre de 2026 con las 6 solicitudes de `3-expedientes`. Cada fila es lo que regresó el nodo "Integra resultados y arma el Credit Risk Memo".

| Solicitud | Tipo | Error escondido | Resultado | Quién lo detectó |
|---|---|---|---|---|
| FIP-2026-0301 | Correcta | Ninguno | sin alertas → Credit Risk Memo al Comité de Crédito | — |
| FIP-2026-0302 | Correcta | Ninguno | sin alertas → Credit Risk Memo al Comité de Crédito | — |
| FIP-2026-0303 | Correcta | Ninguno | sin alertas → Credit Risk Memo al Comité de Crédito | — |
| FIP-2026-0304 | Con error | Pagos a un proveedor que está en la lista 69-B | requiere revisión, recomendación "rechazar" | Agente de Cumplimiento y consulta de la lista 69-B |
| FIP-2026-0305 | Con error | Quien firma no tiene facultades en el acta | requiere revisión, recomendación "aprobar con condiciones" | Agente de Cumplimiento y regla de facultades |
| FIP-2026-0306 | Con error | El RFC de la CSF no coincide con el del acta | requiere revisión, recomendación "aprobar con condiciones" | Los dos agentes y regla del RFC |

Las tres solicitudes con error se mandaron a revisión del personal de riesgo y cumplimiento, que es lo que pide el flujo.

Lo que aprendimos en las pruebas:

- En la primera prueba los dos agentes marcaron como "movimiento inusual" los traspasos entre cuentas propias de la empresa. Según su propio prompt esos traspasos solo se deben excluir del flujo, no son una alerta, así que el código ya no los cuenta como alerta.
- La lista 69-B que usamos es simulada (pestaña "Lista 69-B (simulada)" de la hoja), con empresas inventadas, porque el prompt pide consultarla solo si hay una fuente disponible.
