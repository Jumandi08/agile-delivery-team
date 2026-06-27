# Sprint 1 — El usuario puede iniciar sesión y ver sus métricas principales desde el primer día
**Capacidad:** 20 pts · **Comprometido:** 8 pts

| Historia | Pts | Épica | Prioridad |
|----------|-----|-------|-----------|
| US-01    | 3   | E-01  | 1         |
| US-02    | 5   | E-01  | 2         |

## Notas del Scrum Master

**Gate DoR — resultado:** ambas historias pasaron la verificacion Definition of Ready. Campos `open_questions` vacios, estimaciones definidas, criterios de aceptacion en Gherkin con minimo un escenario por historia, dependencias apuntando a IDs existentes dentro del mismo sprint.

**Sprint Goal:** entregar el flujo minimo de acceso al producto: el usuario se autentica y aterriza en un dashboard con sus metricas visibles, sin navegacion adicional. Esto cierra la epica E-01 en su totalidad.

**Dependencias internas:**
- US-02 depende de US-01. La dependencia es valida porque ambas historias se desarrollan dentro del mismo sprint. El equipo debe completar y validar US-01 (autenticacion) antes de integrar US-02 (dashboard). Se recomienda que el equipo acuerde el orden de desarrollo al inicio del sprint para evitar bloqueos en integracion.

**Capacidad y margen:**
- Comprometido: 8 pts sobre 20 disponibles. Margen de 12 pts. El sprint esta sub-comprometido por decision deliberada: es el primer sprint del delivery, sin historias adicionales en estado DoR aprobado. No se inventa trabajo para llenar la capacidad. Si durante el sprint se refinan y aprueban nuevas historias, el equipo puede incorporarlas bajo acuerdo explicito en el Sprint Planning.

**Riesgos identificados:**
- US-01 tiene un criterio de bloqueo de cuenta (3 intentos fallidos / 5 minutos). Este comportamiento debe acordarse con el equipo tecnico antes del inicio del sprint para definir el mecanismo de bloqueo (lado servidor, token, etc.). No es una pregunta bloqueante para el planning porque no impide estimar ni disenar la historia, pero si debe resolverse en los primeros dias del sprint para no bloquear la demo.
- US-02 requiere diseno responsive verificable en dispositivo movil real o emulador. El equipo debe acordar el criterio de aceptacion de "legible sin zoom adicional" con un punto de referencia concreto (resolucion minima, navegador objetivo).

**Flujo sugerido:**
1. Dia 1-2: desarrollo y prueba unitaria de US-01 (autenticacion, bloqueo de cuenta).
2. Dia 3-4: integracion y prueba de US-02 (dashboard, metricas, responsive).
3. Dia 5: revision interna, correcciones y preparacion de la Sprint Review.
