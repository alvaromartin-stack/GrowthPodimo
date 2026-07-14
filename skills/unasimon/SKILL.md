---
name: unasimon
description: >
  Cruza el análisis de copy de anuncios (Google Ads Search / Meta) con los snapshots de
  landing de Kepler para encontrar errores de coherencia, riesgos de tracking/naming y
  oportunidades de CR, priorizados por urgencia. Skill en evolución conjunta con Álvaro
  (paid search) — es "la base del reporte" acordada en el proyecto de copy↔landing.
  Envía el resumen priorizado al canal de Slack #unasimon (privado, C0BJ0QBUQCQ) solo
  con confirmación explícita del usuario. Úsalo cuando el usuario pida cruzar un reporte
  de ad copy con el estado de la landing, o mencione "unasimon".
---

# Skill: unasimon

Cruce crítico entre auditorías de ad copy (GAds Search / Meta) y el Snapshot Library de
Kepler. Nace el 2026-07-14 cruzando el sheet "ES Ad Copy — últimos 15 días" con Kepler.
Es la base del reporte que Juanma se comprometió a aportar en el proyecto conjunto con
Álvaro ([[project_alvaro_landing_copy_skill]], acordado en 1:1 07/07/2026). Álvaro aporta
su parte desde el lado de copy (su propio Kepler/Claude); el plan es comparar y combinar
ambas versiones, no partir de un template genérico — así que este skill debe seguir
evolucionando con feedback real, no congelarse en la v1.

## Estado
v1 — borrador inicial, sin recorrido con Álvaro todavía.

## Inputs
1. Reporte/sheet de ad copy: Campaign, Ad Group, Headlines, Descriptions, Final URL,
   Impressions, Spend, dimensiones cualitativas de landing (message match, CTA, tracking,
   velocidad, fugas), Score.
2. Doc de Kepler Snapshot Library (`1o8NvCTqHftX3eL1dYRW88iZZVkK_8pZ6muE4QX-wkQM`) —
   sesiones/subs/s2p por `cp`/`pc`, y copy/tracking cuando el scrape no está bloqueado.

## Método
1. Leer ambas fuentes completas (no solo snippets/resúmenes).
2. Mapear cada Final URL del ad copy al `cp`/`pc` equivalente en Kepler por convención de
   naming (Kepler filtra `cp LIKE '%-pc-%'`).
3. Señalar cualquier `cp`/`pc` con spend activo que NO aparezca en Kepler. Sospechar de:
   - (a) naming inconsistente (p.ej. `-cp-` en vez de `-pc-` — pasa desapercibido y saca
     la landing entera de cualquier reporting automatizado que filtre por ese patrón),
   - (b) path distinto al que Kepler crawlea (p.ej. `/es/offer` vs `/es` raíz),
   - (c) campaña por debajo del umbral de 100 sesiones/semana.
4. Priorizar hallazgos en 3 niveles:
   - 🔴 **Extrema urgencia**: oferta anunciada ≠ oferta mostrada, mismatch de show,
     tracking/URL rota (parámetros que no parsean) — spend activo, fix barato, riesgo
     legal/CR inmediato.
   - 🟠 **Alto no urgente**: blind spots de reporting/naming que dañan la confianza del
     dato pero no bloquean conversión hoy (p.ej. la landing de mayor gasto sin ninguna
     serie temporal de CR).
   - 🔵 **Estructural**: patrones que requieren cambio de página/plantilla, no un fix puntual
     (páginas de show usadas como landing con nav/redes sin filtrar, sin captura de email...).
5. Redactar el resumen priorizado para Slack, pero **nunca enviarlo sin confirmación
   explícita del usuario en esa sesión** — confirmar destino y contenido cada vez.

## Output — Slack
- Canal: **#unasimon** (privado, `C0BJ0QBUQCQ`, creado por Juanma el 2026-07-14).
- Formato: 🔴/🟠/🔵 con spend afectado y fix propuesto en una línea por hallazgo.
- Solo los 🔴 van al mensaje corto de arriba; 🟠 y 🔵 se referencian con el link al
  reporte completo (chat/Doc), no se listan enteros en Slack.

## Pendiente / para iterar con Álvaro
- Añadir el lado de copy: ejemplos de landings con mejor CR dentro de Podimo como
  referencia para las recomendaciones.
- Definir mercado piloto único (Álvaro ya usa DK por su cuenta; este v1 se probó en ES)
  o correr en paralelo por mercado.
- Decidir dónde vive la versión combinada a largo plazo (este skill / memoria / repo
  compartido GitHub-GitLab, aún sin resolver — ver [[project_alvaro_landing_copy_skill]]).
- Graduar a agente recurrente con script + cron (al estilo [[project_alanding]] /
  [[project_el_inspector]]) solo cuando los insights se estabilicen entre los dos.

## Relación con otros agentes/memorias
- [[project_alanding]]: fuente de la lógica de auditoría cualitativa de landing
  (dimensiones, severidad).
- [[project_snapshot_library]]: fuente de los datos cuantitativos de Kepler.
- [[project_alvaro_landing_copy_skill]]: encargo y acuerdo de colaboración que originó
  este skill.
- [[reference_market_acquisition_slack_channels]]: canales `#{market}_acquisition` para
  cuando el hallazgo sea específico de un mercado, además de (no en vez de) #unasimon.
