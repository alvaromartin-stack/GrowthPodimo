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
v1 — borrador inicial. Álvaro corrió el cruce completo en ES el 2026-07-14
(sheet "ES Ad Copy — últimos 15 días" + Kepler Snapshot Library) y propone
2 hallazgos nuevos no contemplados en la v1 (ver "Casos confirmados" más
abajo). Pendiente de recorrido con Juanma — el bump a v1.1 se decide tras
la revisión.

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
   - (c) campaña por debajo del umbral de 100 sesiones/semana,
   - (d) convención de `pc` totalmente distinta a la que usa Kepler, no un simple typo de
     (a) sino un sistema de naming paralelo (p.ej. `es_paid_2m19` — no contiene `-pc-` en
     ningún punto del string, así que el `LIKE '%-pc-%'` de Kepler nunca lo recoge, sin
     importar el volumen). Suele aparecer repetido en muchos ad groups de un mismo tipo de
     campaña (todo un funnel/mercado a la vez), no en un caso aislado — validar si conviene
     re-etiquetar o si Kepler necesita un segundo patrón de filtro.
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

## Casos confirmados (validado por Álvaro, 2026-07-14, mercado ES)
- **(a) en producción:** `ES_PERFORMANCE_SEARCH_BRAND_LO_EXACT` (ad group
  Podimo_exact-match, €2.183,56/15d, score de landing 8,5/10 en el audit) apunta a
  `cp=podcasts-offerpage-**cp**-2m1e` en vez de `-pc-`. Confirmado por comparación con DE,
  que sí tiene el equivalente bien nombrado — `podcasts-offerpage-**pc**-2m1e` — con
  58,25% s2p en el snapshot del 2026-07-13 (muy por encima del 0,72% del cp genérico de
  DE). La landing de Brand en ES no tiene ninguna entrada en Kepler; probablemente esconde
  volumen de subs comparable.
- **(d) en producción:** las ~15 filas restantes del mismo audit ES (todas las campañas
  `SEARCH_SHOW`) usan `pc=es_paid_2m19` — no matchea `%-pc-%`, es una convención distinta
  a la del resto del universo ES en Kepler (`podcasts-offer-pc-1m1e`, `podcasts-pc-60`).
  ~€717 de gasto/15d sin serie temporal en Kepler. Nota: la mayoría de estos ad groups
  tienen volumen bajo (impresiones 15d entre 75–2.796), así que aunque se corrija el
  naming varios seguirían por debajo del umbral de 100 sesiones/semana — el naming no es
  el único bloqueante aquí.

## Output — Slack
- Canal: **#unasimon** (privado, `C0BJ0QBUQCQ`, creado por Juanma el 2026-07-14).
- Formato: 🔴/🟠/🔵 con spend afectado y fix propuesto en una línea por hallazgo.
- Solo los 🔴 van al mensaje corto de arriba; 🟠 y 🔵 se referencian con el link al
  reporte completo (chat/Doc), no se listan enteros en Slack.

## Pendiente / para iterar con Álvaro
- Añadir el lado de copy: ejemplos de landings con mejor CR dentro de Podimo como
  referencia para las recomendaciones.
- Definir mercado piloto único (Álvaro ya usa DK por su cuenta; este v1 se probó y validó
  con datos reales en ES el 2026-07-14) o correr en paralelo por mercado.
- Decidir si Kepler necesita un segundo patrón de filtro para casos tipo (d), o si la
  corrección debe ir del lado de naming (unificar todo bajo `-pc-`).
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
