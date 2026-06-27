# Sprint 1 — Que el Proveedor/Gestor pase de reactivo a proactivo: registre su cartera con fecha de vencimiento y, N días antes, él y su cliente reciban alerta automática, con un tablero móvil de estados.

**Capacidad:** 20 pts · **Comprometido:** 16 pts

| Historia | Pts | Épica | Prioridad |
|----------|-----|-------|-----------|
| US-04    | 3   | E-02  | 2         |
| US-02    | 5   | E-01  | 1         |
| US-03    | 3   | E-01  | 1         |
| US-01    | 5   | E-03  | 3         |

**Secuencia / dependencias:** US-04 → US-02 → US-03 ; US-04 → US-01. US-04 es el habilitador de datos (registra cliente + fecha de vencimiento) y debe completarse primero porque US-02, US-03 y US-01 dependen de él. Dentro de E-01 se hace US-02 (alerta al Proveedor/Gestor) antes que US-03 (alerta al cliente), ya que US-03 depende de US-02. US-01 (tablero) puede avanzar en paralelo una vez completada US-04.

**Cabe en capacidad:** las cuatro historias suman 16 pts, por debajo de los 20 pts de capacidad; se comprometen todas (no se deja ninguna fuera) y se conserva el orden de prioridad y la cadena de dependencias completa dentro del mismo sprint, sin sobre-comprometer el foco. El Sprint Goal se ancla al outcome del `mvp-canvas.md` (pasar de reactivo a proactivo) sin introducir métricas nuevas.
