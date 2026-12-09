# Caso 1. Logística Azteca Express – Auditor Documental Autónomo

Agente que revisa la Carta Porte 3.1 y la remisión de cada embarque antes de que salga a ruta. Si todo está bien, aprueba el documento y avisa a facturación. Si encuentra un error o algo que no puede leer, lo manda a revisión humana con el diagnóstico.

## Flujo en n8n

El flujo sigue el diagrama del Módulo 2 de nuestro análisis:

```
Recibe documento PDF o imagen (formulario)
  → Extrae información con OCR (Gemini)
  → Gemini analiza los datos extraídos (system prompt del equipo)
  → Compara con registros del ERP (Google Sheets)
  → Verifica reglas SAT disponibles (código)
  → ¿Documento correcto?
       Sí → Aprueba el documento → Activa webhook simulado (facturación) ─┐
       No → Envía a revisión humana con diagnóstico ──────────────────────┤
                                                                          → Registra el resultado de la revisión
```

- **Modelo:** Gemini (`gemini-flash-lite-latest`) con la clave gratuita de Google AI Studio, temperatura 0. En nuestro documento se planteó Claude; usamos Gemini porque el examen acepta cualquiera de los dos y este no tiene costo.
- **ERP simulado:** una hoja de Google Sheets con tres pestañas: `ERP`, `Revisión humana` y `Resultados`. Los datos del ERP están en `datos/erp-simulado.csv`.
- **Webhook de facturación:** simulado con webhook.site.

## Reglas que revisa el paso "Verifica reglas SAT disponibles"

Además de lo que responde la IA, el flujo revisa con código:

1. Que el RFC tenga estructura válida (12 caracteres persona moral, 13 persona física; la homoclave termina en número o "A").
2. Que el RFC coincida con el del ERP.
3. Que el peso no difiera más de 3 % del peso registrado en el ERP.
4. Que las claves de producto estén registradas en el ERP para ese embarque.
5. Que el material peligroso esté declarado con su número ONU (diésel 1202, pintura 1263, solventes 1993).

La regla 5 la agregamos durante las pruebas: Gemini solo no detectó que el diésel estaba marcado como "No" peligroso (captura 08). Con la regla en código, el caso se va a revisión humana.

## Pruebas (6 expedientes)

Todos los documentos son simulados y llevan la marca "SIMULADO – USO ACADÉMICO".

| Expediente | Tipo | Error escondido | Resultado | Lo detectó |
|---|---|---|---|---|
| LAE-2026-00101 | Limpio | — | APROBADO + webhook | — |
| LAE-2026-00102 | Limpio | — (2 mercancías) | APROBADO + webhook | — |
| LAE-2026-00103 | Limpio | — (pintura peligrosa bien declarada) | APROBADO + webhook | — |
| LAE-2026-00104 | Trampa | RFC del receptor con homoclave inválida | REVISION_HUMANA | Regla de RFC + ERP |
| LAE-2026-00105 | Trampa | Carta Porte 4,200 kg vs remisión 4,000 kg (5 %) | REVISION_HUMANA | Gemini + ERP |
| LAE-2026-00106 | Trampa | Diésel marcado como "No" peligroso, sin número ONU | REVISION_HUMANA | Regla de material peligroso |

Cada expediente tarda entre 11 y 15 segundos en procesarse.

## Contenido de esta carpeta

| Carpeta | Qué tiene |
|---|---|
| `prompts/` | System prompt del agente (el mismo de nuestro documento) |
| `n8n/` | Flujo exportado. Se importa en n8n con **Workflows → Import from File** |
| `datos/` | Datos del ERP simulado |
| `pruebas/` | Los 6 expedientes (Carta Porte en PDF + foto de la remisión) y `respuestas-esperadas.json` |
| `evidencias/capturas/` | 17 capturas de las pruebas, numeradas en orden |

## Cómo correrlo

1. Importar `n8n/workflow-auditor-documental.json` en n8n.
2. Conectar una credencial de **Google Gemini (PaLM) API** en los dos nodos de Gemini.
3. Crear una hoja de Google con las pestañas `ERP`, `Revisión humana` y `Resultados`, pegar `datos/erp-simulado.csv` en `ERP` y conectar la credencial de **Google Sheets** en los tres nodos de la hoja.
4. Cambiar la URL del nodo "Activa webhook simulado (facturación)" por una propia de webhook.site.
5. Abrir el formulario de prueba y subir los documentos de `pruebas/`.
