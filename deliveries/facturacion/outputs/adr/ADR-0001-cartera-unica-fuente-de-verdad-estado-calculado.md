# ADR-0001 · Cartera como única fuente de verdad, con estado calculado on-the-fly
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza
El MVP necesita un lugar donde viva el dato que dispara todo: la fecha de
vencimiento de la firma de cada cliente. Las fuerzas:
- **US-04** (`mvp:funcionalidad-minima-1`): el Proveedor/Gestor registra el cliente
  y su fecha de vencimiento, y el sistema debe usar ese dato para el seguimiento
  automático.
- **R-04 / US-01**: el tablero clasifica cada cliente en al día / por vencer /
  vencida.
- **R-05 / US-02 / US-03**: cada cliente tiene un canal de alerta configurable.

Tanto el scheduler (US-02) como el tablero (US-01) consumen el mismo estado. Si ese
estado se persistiera, habría que recalcularlo y reescribirlo cada día para cada
cliente (el estado cambia con el paso del tiempo, no por una acción del usuario),
con riesgo de desincronización entre lo que muestra el tablero y lo que evalúa el
scheduler.

## Decisión
La **cartera** es la única fuente de verdad. El modelo mínimo es
`Cliente{nombre, fecha_vencimiento, canal}`. El **estado** (al día / por vencer /
vencida) **no se almacena**: se **calcula on-the-fly** a partir de
`fecha_vencimiento` y del parámetro N (ADR-0002) cada vez que se necesita —al
pintar el tablero y al evaluar vencimientos en el scheduler—.

## Alternativas consideradas
- **Persistir un campo `estado` en cada cliente** — no: el estado depende del
  tiempo, no de una acción; requeriría un proceso que lo reescriba a diario y abre
  la puerta a que tablero y alertas discrepen. Estado duplicado sin valor.
- **Almacenamiento separado para alertas y para el tablero** — no: duplica la verdad
  y contradice la coherencia que las historias ya exigen (mismo N, mismos estados).

## Consecuencias
- Ganamos: una sola verdad, sin proceso de "actualización de estados", tablero y
  scheduler siempre coherentes por construcción. Modelo de datos mínimo y fácil de
  cargar en el piloto.
- Costo aceptado: el estado se computa en cada lectura (cálculo trivial: comparar
  fechas contra N) en vez de leerse precalculado; irrelevante para una cartera de
  10–100+ clientes (`mvp-canvas.md`).
- El **producto de base de datos concreto** queda como open question
  (`architecture.md`): esta decisión define la *forma* del dato, no la tecnología.
