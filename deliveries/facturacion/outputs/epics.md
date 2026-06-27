# Épicas y backlog — Gestor de vencimientos de firmas digitales

Delivery: `facturacion` · Generado por: Product Owner

Las épicas están orientadas a **outcome** (qué comportamiento cambia para qué
persona), no a módulos técnicos. El orden de prioridad obedece al **valor de
negocio** definido en el `mvp-canvas.md`: pasar al Proveedor/Gestor de reactivo a
proactivo y renovar el 80%+ de firmas con ≥7 días de anticipación, sin clientes
bloqueados.

---

## E-01 · Renovación proactiva por alertas automáticas
**Valor (outcome):** El Proveedor/Gestor deja de enterarse del vencimiento cuando el
cliente ya está bloqueado y pasa a actuar con anticipación. Es la épica que mueve
directamente la métrica de éxito (% de renovaciones completadas antes del
vencimiento, meta ≥80%) y elimina los recargos por renovación de último minuto.
**Origen:** `mvp:funcionalidad-minima-2` (alertas automáticas al Proveedor y al
cliente N días antes), R-02, R-03, R-05, R-08, US-02, US-03.
**Prioridad:** 1 (más alta)
**Historias:** US-02, US-03

---

## E-02 · Cartera con dato de vencimiento confiable (habilitador)
**Valor (outcome):** El Proveedor/Gestor incorpora cada cliente y su fecha de
vencimiento al sistema, sustituyendo el seguimiento manual en Excel/WhatsApp/memoria.
Es un **habilitador**: sin este dato no existen alertas ni tablero. Su prioridad es
de prerequisito de datos, no de valor de negocio por sí mismo, pero desbloquea todo
el outcome del MVP.
**Origen:** `mvp:funcionalidad-minima-1` (registro de clientes con fecha de
vencimiento), US-04. Supuesto del canvas: el proveedor conoce o puede obtener la
fecha de vencimiento y adopta la herramienta para registrarla.
**Prioridad:** 2
**Historias:** US-04

---

## E-03 · Visibilidad del estado de la cartera
**Valor (outcome):** El Proveedor/Gestor identifica de un vistazo quién necesita
renovación (al día / por vencer / vencida) y prioriza su gestión, reforzando la
confianza de que "cero clientes se bloquean sin aviso". Complementa a las alertas
dando control sobre la cartera completa.
**Origen:** `mvp:funcionalidad-minima-3` (tablero de cartera con estados), R-04,
R-09, US-01.
**Prioridad:** 3
**Historias:** US-01

---

## Justificación del orden (valor primero)

- **E-01 (prioridad 1):** es lo más valioso y lo más riesgoso. Mueve la métrica de
  éxito del canvas y materializa el cambio de reactivo a proactivo; el resto del MVP
  existe para sostenerla.
- **E-02 (prioridad 2):** habilitador imprescindible (prerequisito de datos de E-01 y
  E-03), pero su valor es instrumental, no de negocio; por eso va después en
  prioridad de valor aunque deba construirse temprano.
- **E-03 (prioridad 3):** aporta control y confianza sobre la cartera, pero el número
  que define el éxito lo mueve la alerta, no la visualización; por eso va de tercera.

---

## Diagrama del backlog

```mermaid
flowchart LR
  classDef epic  fill:#0F766E,color:#fff,stroke:#0B4F4A;
  classDef story fill:#6D28D9,color:#fff,stroke:#4C1D95;

  E1["E-01 · Renovación proactiva\npor alertas automáticas\n(prioridad 1)"]:::epic
  E2["E-02 · Cartera con dato de\nvencimiento confiable\n(habilitador · prioridad 2)"]:::epic
  E3["E-03 · Visibilidad del estado\nde la cartera\n(prioridad 3)"]:::epic

  US02["US-02 · Alerta automática\nal Proveedor/Gestor"]:::story
  US03["US-03 · Alerta directa\nal cliente"]:::story
  US04["US-04 · Registro de cliente\ncon fecha de vencimiento"]:::story
  US01["US-01 · Tablero de estados\nde la cartera"]:::story

  E1 --> US02
  E1 --> US03
  E2 --> US04
  E3 --> US01

  US04 -. habilita .-> US02
  US04 -. habilita .-> US03
  US04 -. habilita .-> US01
```

> Paleta: teal (`#0F766E`) = épicas/prioridad base · morado (`#6D28D9`) = historias
> candidatas que aún necesitan refinamiento (las refinará el Developer en el gate
> DoR/INVEST).

---

## Fuera de alcance del MVP (backlog futuro)

El canvas marca explícitamente estas capacidades como fuera de alcance "por ahora".
Se conservan aquí con su trazabilidad, pero **no** se comprometen como épicas de este
MVP. El equipo decidirá si entran en un delivery posterior.

- **R-01 — Traducción de errores técnicos a lenguaje comprensible.** Origen:
  `entrevista-01-comerciante.md`. El canvas lo declara fuera de alcance. Es un dolor
  del comerciante, no del Proveedor/Gestor (segmento del MVP).
- **R-06 — Onboarding automatizado / guiado del alta de cliente.** Origen:
  `entrevista-03-onboarding.md`. El canvas lo declara fuera de alcance; el MVP solo
  cubre el **registro** del dato de vencimiento (E-02), no la automatización del alta.
- **R-07 — Base de conocimiento / asistente de autoservicio de soporte.** Origen:
  `entrevista-03-onboarding.md`. Atiende el dolor de soporte repetitivo, no el
  outcome de renovación proactiva.
- **R-10 — Canal de soporte con tiempo de primera respuesta acotado para el
  comerciante.** Origen: `entrevista-01-comerciante.md`. Soporte al comerciante,
  fuera del alcance del MVP.
- **Integración automática con el ente tributario** para obtener fechas de
  vencimiento. Origen: `mvp-canvas.md` (riesgos/fuera de alcance). Por ahora el dato
  se ingresa manualmente (E-02).
