# Guion de la presentación

Duración aproximada: 10 a 12 minutos. Fer = María Fernanda, Meli = Andrea Melisa.

## Diapositiva 1. Portada
**Fer:** Buenos días, profe y compañeros. Somos María Fernanda Fuentes y Andrea Melisa García, del 5° G. Les vamos a presentar nuestro tercer parcial: cómo automatizar procesos del sector servicios con agentes de IA.

## Diapositiva 2. Tres empresas, un problema
**Meli:** Trabajamos con tres empresas diferentes: Logística Azteca, Salud Total del Bajío y Financiera Impulso PyME. Aunque son de giros muy distintos, las tres tienen el mismo problema: revisan documentos a mano. Eso las hace lentas y les cuesta dinero, como ven en los números de abajo.

## Diapositiva 3. Cómo lo hicimos
**Fer:** En los tres casos seguimos los mismos pasos. Primero usamos DMAIC para medir el problema y encontrar la causa raíz. Después armamos los agentes en n8n con Gemini. Al final hicimos seis pruebas por caso: tres expedientes correctos y tres con una trampa escondida, para ver si el agente la encontraba.

## Diapositiva 4. Caso 1, Logística Azteca
**Meli:** El primer caso es Logística Azteca. Mueven 18,000 envíos al día y cada uno tarda 22 minutos en revisarse. El 14 % de los envíos se rechaza por errores en la Carta Porte, y eso da 45,000 defectos por millón.

## Diapositiva 5. Causa raíz del Caso 1
**Meli:** Con los 5 porqués llegamos a que la causa es que todo se hace a mano: alguien compara la Carta Porte contra el ERP campo por campo. Hoy están en 3.20 Sigma y la meta es bajar los defectos a la mitad para llegar a 3.50.

## Diapositiva 6. El Auditor Documental
**Fer:** Por eso hicimos un solo agente, el Auditor Documental. Lee la Carta Porte y la remisión con OCR, las compara con los datos del ERP y revisa las reglas del SAT. Si todo coincide, la manda a timbrar; si no, la manda a revisión con el motivo.

## Diapositiva 7. Resultados del Caso 1
**Fer:** De las seis pruebas, el agente clasificó bien las seis. La inversión es de $63,000 y cuesta $18,000 al mes mantenerlo. El retorno es de 138 % y la inversión se recupera en menos de un mes.

## Diapositiva 8. Caso 2, Salud Total del Bajío
**Meli:** El segundo caso es una red de 4 hospitales con 480 ingresos al día. El problema es que el alta administrativa tarda 4.5 horas después del alta médica, y el 19 % de las cuentas tiene glosas con la aseguradora. Cada hora que la cama sigue ocupada les cuesta $1,350.

## Diapositiva 9. Causa raíz del Caso 2
**Meli:** Aquí la causa es que los sistemas no están integrados: el expediente clínico, la póliza y el estado de cuenta están en lugares distintos y alguien los tiene que juntar. Hoy están en 2.38 Sigma y la meta es 2.81.

## Diapositiva 10. Los dos agentes del Caso 2
**Fer:** Para este caso usamos dos agentes en cadena. El primero, el de triaje, revisa la nota de alta y la póliza para ver qué cubre la aseguradora. El segundo, el auditor de cuenta, revisa cargo por cargo el estado de cuenta. Si todo está bien, el sistema prepara el borrador de la Carta Pase para que una persona la autorice.

## Diapositiva 11. Resultados del Caso 2
**Fer:** Los agentes detectaron las tres trampas: un antibiótico de alto espectro sin cultivo, un procedimiento que no corresponde con el diagnóstico y un cargo duplicado. Con una inversión de $80,000, el retorno es de 637 % y se recupera en unos cinco días.

## Diapositiva 12. Caso 3, Financiera Impulso PyME
**Meli:** El tercer caso es una financiera que da créditos a negocios. Reciben 1,200 solicitudes al mes, pero tardan 6.5 días hábiles en responder aunque prometen 24 horas. Por eso el 58 % de los clientes abandona el trámite.

## Diapositiva 13. Causa raíz del Caso 3
**Meli:** La causa es que la revisión es manual: alguien captura los estados de cuenta en Excel y revisa las constancias y la lista 69-B del SAT. El 11 % de los expedientes tiene errores, o sea 110,000 por millón y 2.73 Sigma. La meta es bajarlo a la mitad, 3.10 Sigma.

## Diapositiva 14. Los dos agentes del Caso 3
**Fer:** Aquí también hay dos agentes. El extractor financiero lee los estados de cuenta y calcula ingresos y gastos. El agente de cumplimiento revisa la constancia fiscal, el acta constitutiva y si algún proveedor aparece en la lista 69-B del SAT.

## Diapositiva 15. Resultados del Caso 3
**Fer:** En las pruebas, el sistema detectó las tres trampas: un proveedor en la lista 69-B, una firma de alguien sin facultades en el acta y un RFC que no coincidía. Las tres se mandaron a revisión. La inversión es de $110,000 con $35,000 al mes de operación, el retorno es de 183 % y se recupera en poco más de medio mes.

## Diapositiva 16. El cambio
**Meli:** No basta con poner los agentes; la gente tiene que querer usarlos. Por eso usamos el modelo ADKAR: primero explicar por qué cambiamos, luego capacitar al personal y al final reforzar con métricas para que no se regrese a lo de antes.

## Diapositiva 17. Lo que aprendimos y gracias
**Fer:** Aprendimos que primero hay que medir y encontrar la causa antes de automatizar, que un prompt claro con formato JSON hace que el agente falle menos y que las reglas fijas ayudan a encontrar lo que el modelo se salta.
**Meli:** Y que la decisión final siempre la toma una persona. Muchas gracias por su atención, ¿tienen alguna pregunta?
