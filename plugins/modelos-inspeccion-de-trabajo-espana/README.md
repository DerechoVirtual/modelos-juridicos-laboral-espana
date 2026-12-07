# Alegaciones y recursos ante la Inspección de Trabajo (parte 1 de 3) · España

> Plugin `modelos-inspeccion-de-trabajo-espana` · **16 formularios** · parte 1 de 3 · requiere Jurisprudenciator

## Para qué sirve

Inspección de Trabajo y sanciones: 16 formularios revisados el 17-11-2026, cada uno convertido en una skill que lo rellena paso a paso (actas de infracción, alegaciones, recurso de alzada, requerimientos, LISOS, RD 928/1998). Parte 1 de 3: demandas, papeletas y reclamaciones previas, recursos (parte). Requiere Jurisprudenciator conectado: sin él las skills no redactan ni verifican nada.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el escrito en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

Esta parte trae:

- **Demandas, papeletas y reclamaciones previas** (1)
- **Recursos** (15)

## Las 3 partes de este plugin

«Alegaciones y recursos ante la Inspección de Trabajo · España» se ha dividido en 3 plugins para que cada uno cumpla el tamaño máximo del directorio de Claude. Instala la parte que necesites o todas:

- **Parte 1: [`modelos-inspeccion-de-trabajo-espana`](https://github.com/DerechoVirtual/modelos-juridicos-laboral-espana/tree/main/plugins/modelos-inspeccion-de-trabajo-espana)** · Demandas, papeletas y reclamaciones previas, Recursos (parte)
- Parte 2: [`modelos-inspeccion-de-trabajo-espana-parte-2`](https://github.com/DerechoVirtual/modelos-inspeccion-de-trabajo-espana-parte-2) · Recursos (parte), Escritos y solicitudes (parte)
- Parte 3: [`modelos-inspeccion-de-trabajo-espana-parte-3`](https://github.com/DerechoVirtual/modelos-inspeccion-de-trabajo-espana-parte-3) · Escritos y solicitudes (parte), Documentos, certificados y modelos oficiales

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del escrito (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el escrito con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/modelos-inspeccion-de-trabajo-espana:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de presentarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/modelos-juridicos-laboral-espana
/plugin install modelos-inspeccion-de-trabajo-espana@modelos-juridicos-laboral-espana
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/modelos-juridicos-laboral-espana`.

## Formularios

La lista completa de esta parte, con el número y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/modelos-inspeccion-de-trabajo-espana:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
