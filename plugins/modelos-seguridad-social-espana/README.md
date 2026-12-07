# Incapacidad, jubilación y accidentes de trabajo (parte 1 de 2) · España

> Plugin `modelos-seguridad-social-espana` · **26 formularios** · parte 1 de 2 · requiere Jurisprudenciator

## Para qué sirve

Seguridad Social y accidentes de trabajo: 26 formularios revisados el 17-11-2026, cada uno convertido en una skill que lo rellena paso a paso (incapacidad permanente, accidente de trabajo, cese de actividad, jubilación, ingreso mínimo vital). Parte 1 de 2: cartas y comunicaciones a la plantilla, demandas, papeletas y reclamaciones previas. Requiere Jurisprudenciator conectado: sin él las skills no redactan ni verifican nada.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el escrito en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

Esta parte trae:

- **Cartas y comunicaciones a la plantilla** (3)
- **Demandas, papeletas y reclamaciones previas** (23)

## Las 2 partes de este plugin

«Incapacidad, jubilación y accidentes de trabajo · España» se ha dividido en 2 plugins para que cada uno cumpla el tamaño máximo del directorio de Claude. Instala la parte que necesites o todas:

- **Parte 1: [`modelos-seguridad-social-espana`](https://github.com/DerechoVirtual/modelos-juridicos-laboral-espana/tree/main/plugins/modelos-seguridad-social-espana)** · Cartas y comunicaciones a la plantilla, Demandas, papeletas y reclamaciones previas
- Parte 2: [`modelos-seguridad-social-espana-parte-2`](https://github.com/DerechoVirtual/modelos-seguridad-social-espana-parte-2) · Recursos, Escritos y solicitudes, Documentos, certificados y modelos oficiales, Otros

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del escrito (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el escrito con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/modelos-seguridad-social-espana:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de presentarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/modelos-juridicos-laboral-espana
/plugin install modelos-seguridad-social-espana@modelos-juridicos-laboral-espana
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/modelos-juridicos-laboral-espana`.

## Formularios

La lista completa de esta parte, con el número y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/modelos-seguridad-social-espana:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
