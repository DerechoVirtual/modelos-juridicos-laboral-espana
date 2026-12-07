---
name: indice
description: "Índice de los 7 formularios (parte 1 de 6) de contratación laboral (contratos indefinidos, temporales y formativos, fijos discontinuos, información al trabajador, ETT, relaciones especiales). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Contratación laboral: índice de formularios (parte 1 de 6)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Convenio colectivo aplicable** (salario, jornada, categorías, faltas y sanciones) → `buscar_convenio` → `leer_convenio`; si sigue vigente o está denunciado, `vigencia_convenio`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-contratos-de-trabajo-espana:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 1 de 6** de «Contratos de trabajo: indefinidos, temporales y formativos · España». Aquí están: Contratos, cláusulas y anexos (parte). Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-contratos-de-trabajo-espana-parte-2` (Contratos, cláusulas y anexos (parte)); `modelos-contratos-de-trabajo-espana-parte-3` (Contratos, cláusulas y anexos (parte)); `modelos-contratos-de-trabajo-espana-parte-4` (Contratos, cláusulas y anexos (parte)); `modelos-contratos-de-trabajo-espana-parte-5` (Contratos, cláusulas y anexos (parte)); `modelos-contratos-de-trabajo-espana-parte-6` (Contratos, cláusulas y anexos (parte), Cartas y comunicaciones a la plantilla, Escritos y solicitudes, Documentos, certificados y modelos oficiales). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Contratos, cláusulas y anexos (7)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 46 | Novación de fijo discontinuo a indefinido ordinario: acuerdo | 2024 | `novacion-fijo-discontinuo-indefinido-ordinario-acuerdo-46` |
| 66 | Contrato indefinido del Plan de Recuperación (en valenciano) | 2023 | `contrato-indefinido-plan-recuperacion-valenciano-66` |
| 68 | Contrato de trabajo de pescadores (en inglés) | 2023 | `contrato-trabajo-pescadores-ingles-68` |
| 69 | Contrato de trabajo de pescadores (en euskera) | 2023 | `contrato-trabajo-pescadores-euskera-69` |
| 70 | Contrato de trabajo de pescadores (en catalán) | 2023 | `contrato-trabajo-pescadores-catalan-70` |
| 71 | Contrato de trabajo de pescadores (en gallego) | 2023 | `contrato-trabajo-pescadores-gallego-71` |
| 72 | Contrato de trabajo de pescadores (en valenciano) | 2023 | `contrato-trabajo-pescadores-valenciano-72` |
