# ADR-0002 · Parámetro N de anticipación único y compartido por alertas y estados
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza
Dos capacidades del MVP dependen de un umbral de "días antes del vencimiento":
- **US-02** (alerta al Proveedor) y **US-03** (alerta al cliente) disparan N días
  antes del vencimiento.
- **US-01 / R-04** clasifica un cliente como "por vencer" cuando entra en esa misma
  ventana.

El outcome del `mvp-canvas.md` exige renovar con **≥7 días de anticipación**, y
**R-03** pide "tiempo suficiente". El Developer ya fijó en `stories.md` un único
parámetro N: **configurable, default 15 días, mínimo 7 días**, y decidió que la
ventana de alerta y la frontera de estados del tablero comparten ese mismo N. La
arquitectura debe respetar esa coherencia y no introducir dos umbrales que puedan
divergir.

## Decisión
Existe **un único parámetro de negocio N**, configurable, con **default 15** y
**mínimo 7** (el mínimo protege el outcome de ≥7 días). El **mismo N** define:
1. la ventana en la que el scheduler dispara las alertas (US-02, US-03), y
2. la frontera "por vencer" del tablero (US-01: "por vencer" = ≤ N días y no
   vencida; "al día" = > N días; "vencida" = fecha pasada).

N es un valor de configuración del sistema, leído tanto por el scheduler como por
el cálculo de estado de la cartera (ADR-0001).

## Alternativas consideradas
- **Dos parámetros independientes** (uno para alertas, otro para el tablero) — no:
  pueden divergir y romper la coherencia que las historias exigen; el usuario vería
  "por vencer" sin haber recibido alerta, o viceversa.
- **Umbral fijo en código (hardcode)** — no: US-02 lo declara explícitamente
  configurable (negociable); fijarlo impediría ajustar el margen en el piloto.
- **Default distinto de 15** — no: 15 es la cifra ya razonada por el Developer (da
  margen real sobre el piso de 7 sin inventar un número ajeno al inbox).

## Consecuencias
- Ganamos: tablero y alertas siempre alineados por construcción; un solo punto de
  configuración; el margen se puede afinar en el piloto sin tocar código.
- Costo aceptado: N es global (no por cliente). Ninguna historia pide un N por
  cliente; si surgiera esa necesidad, sería una decisión futura, no de este MVP.
