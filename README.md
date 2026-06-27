# Agile Delivery Team — Tarea 2



---

## Objetivo general

Construir un **Agile Delivery Team funcional** en Claude Code que, a partir del descubrimiento de un caso propio, coordine cuatro roles para producir un plan de entrega ágil (épicas, backlog, historias INVEST, arquitectura con ADRs y Sprint Plan) y lo someta a un control de calidad automatizado (gate de Definition of Ready / INVEST).

---

## Mapa de objetivos específicos → artefactos

| # | Objetivo específico | Archivos que lo cumplen |
|---|---|---|
| 1 | Preparar el **inbox** del equipo con salidas del Discovery Agent (Unidad 1) | `deliveries/facturacion/inbox/` — `mvp-canvas.md`, `user-stories.md`, `requisitos.md`, `personas.md`, `evidence-map.json` |
| 2 | **Configurar el equipo de agentes**: constitución, skill, subagentes, comandos y hooks | `CLAUDE.md`, `.claude/skills/delivery/SKILL.md`, `.claude/agents/` (4 agentes), `.claude/commands/delivery/` (5 comandos), `.claude/hooks/dor-invest-gate.py`, `.claude/settings.json` |
| 3 | **Descomponer el valor** en un backlog priorizado — épicas orientadas a resultado | `deliveries/facturacion/outputs/epics.md`, `deliveries/facturacion/outputs/backlog.json` |
| 4 | **Generar historias INVEST** con criterios de aceptación claros y Definition of Ready | `deliveries/facturacion/outputs/stories.md` |
| 5 | **Registrar decisiones de arquitectura** en ADRs trazables | `deliveries/facturacion/outputs/architecture.md`, `deliveries/facturacion/outputs/adr/` (ADR-0001 a ADR-0005) |
| 6 | **Planificar un sprint realista** respetando la capacidad del equipo (16/20 pts) | `deliveries/facturacion/outputs/sprint-plan.md`, `deliveries/facturacion/outputs/sprint-plan.json` |
| 7 | **Implementar y demostrar el gate DoR/INVEST** — bloqueo y resolución | `.claude/hooks/dor-invest-gate.py`, `deliveries/demo-gate/` (escenario de demo) |
| 8 | **Comunicar el plan** mediante el reporte visual del equipo | `deliveries/facturacion/outputs/report.html` |

---

## Flujo de trabajo

```
inbox/ (Discovery Agent Unidad 1)
   ↓
/delivery:generate-epics  facturacion   →  epics.md + backlog.json        (Product Owner)
/delivery:generate-stories facturacion  →  stories.md        ← GATED      (Developer)
/delivery:architecture    facturacion   →  architecture.md + ADRs         (Architect)
/delivery:sprint-plan     facturacion   →  sprint-plan.md    ← GATED      (Scrum Master)
/delivery:report          facturacion   →  report.html                    (script Python)
```

Los pasos marcados **GATED** son bloqueados automáticamente por el hook `dor-invest-gate.py` si el backlog no cumple INVEST + Definition of Ready.

---

## Gates automáticos — `dor-invest-gate.py`

El hook se ejecuta como `PreToolUse` en cada operación `Write` o `Edit`. Cuando el archivo destino es `stories.md` o `sprint-plan.md`, lee el `backlog.json` del mismo delivery y verifica:

| Check | Criterio INVEST / DoR |
|---|---|
| Formato `Como / Quiero / Para` completo | Estructura mínima de historia |
| `acceptance_criteria` con al menos 1 ítem | **T**esteable |
| `estimate` entero > 0 | **E**stimable |
| `estimate` ≤ 8 pts | **S**mall (pequeña) |
| `dependencies` apuntan a IDs existentes | **I**ndependiente / trazabilidad |
| `open_questions` vacío | **Definition of Ready** |
| Sin términos vagos sin criterio medible (`rápido`, `intuitivo`, etc.) | **T**esteable (anti-vaguedad) |

**Salida:** `exit 0` → pasa libre · `exit 2` → **BLOQUEA** con motivo detallado en stderr.

---

## Evidencia visual

### Reporte HTML del equipo (Objetivo 8)

![Reporte HTML](docs/images/reporte-html.png)

---

### Gate bloqueando una historia floja (Objetivo 7 — parte 1)

El hook `dor-invest-gate.py` detecta 10 fallos en el backlog del `demo-gate` (términos vagos, sin criterios de aceptación, estimación 0, dependencia inexistente) y bloquea la escritura de `stories.md`:

![Gate bloqueando](docs/images/gate-bloqueando.png)

---

### Gate pasando después de corregir la historia (Objetivo 7 — parte 2)

Tras reemplazar el `backlog.json` con la versión corregida (`backlog-fixed.json`), el gate pasa y el Sprint Plan se genera exitosamente con 8 pts comprometidos de 20 disponibles:

![Gate pasando](docs/images/gate-pasando.png)

---

<details>
<summary><strong>Estructura del repositorio</strong></summary>

```
agile-delivery-team/
├── CLAUDE.md                              ← Constitución del equipo (reglas, roles, flujo)
├── .claude/
│   ├── settings.json                      ← Hook PreToolUse registrado
│   ├── skills/delivery/SKILL.md           ← Estándares de formato para todos los artefactos
│   ├── agents/
│   │   ├── product-owner.md               ← Subagente PO
│   │   ├── developer.md                   ← Subagente Developer
│   │   ├── scrum-master.md                ← Subagente Scrum Master
│   │   └── architect.md                   ← Subagente Architect
│   ├── commands/delivery/
│   │   ├── generate-epics.md              ← Skill /delivery:generate-epics
│   │   ├── generate-stories.md            ← Skill /delivery:generate-stories
│   │   ├── architecture.md                ← Skill /delivery:architecture
│   │   ├── sprint-plan.md                 ← Skill /delivery:sprint-plan
│   │   └── report.md                      ← Skill /delivery:report
│   ├── hooks/
│   │   └── dor-invest-gate.py             ← Gate DoR/INVEST (PreToolUse)
│   └── scripts/
│       └── build-report.py                ← Genera report.html desde los JSON
└── deliveries/
    ├── facturacion/                        ← Caso real (sistema de renovación de firmas)
    │   ├── inbox/                          ← Salidas del Discovery Agent (Unidad 1)
    │   │   ├── mvp-canvas.md
    │   │   ├── user-stories.md
    │   │   ├── requisitos.md
    │   │   ├── personas.md
    │   │   └── evidence-map.json
    │   └── outputs/                        ← Artefactos generados por el equipo
    │       ├── epics.md
    │       ├── backlog.json
    │       ├── stories.md
    │       ├── architecture.md
    │       ├── adr/
    │       │   ├── ADR-0001-cartera-unica-fuente-de-verdad-estado-calculado.md
    │       │   ├── ADR-0002-parametro-N-unico-compartido.md
    │       │   ├── ADR-0003-scheduler-job-programado-latencia-5min.md
    │       │   ├── ADR-0004-canal-notificacion-abstracto-default-email.md
    │       │   └── ADR-0005-tablero-web-responsive-sin-instalacion.md
    │       ├── sprint-plan.md
    │       ├── sprint-plan.json
    │       └── report.html
    └── demo-gate/                          ← Escenario de demo del gate (Objetivo 7)
        ├── inbox/
        │   └── mvp-canvas.md
        └── outputs/
            └── backlog.json               ← Historia floja para provocar el bloqueo
```

</details>

<details>
<summary><strong>Artefactos generados — caso `facturacion`</strong></summary>

**Épicas (Product Owner)** — 3 épicas priorizadas por valor:

| ID | Épica | Prioridad |
|---|---|---|
| E-01 | Renovación proactiva por alertas automáticas | 1 |
| E-02 | Cartera con dato de vencimiento confiable (habilitador) | 2 |
| E-03 | Visibilidad del estado de la cartera | 3 |

**Historias refinadas INVEST (Developer)** — 4 historias, todas con DoR cumplida:

| ID | Historia | Pts | Épica |
|---|---|---|---|
| US-04 | Registrar fecha de vencimiento de firma de cliente nuevo | 3 | E-02 |
| US-02 | Alerta automática al Proveedor N días antes del vencimiento | 5 | E-01 |
| US-03 | Alerta directa al cliente sobre vencimiento de su firma | 3 | E-01 |
| US-01 | Tablero móvil con estado de vencimiento de la cartera | 5 | E-03 |

**ADRs (Architect)** — 5 decisiones de arquitectura registradas:

| ADR | Decisión |
|---|---|
| ADR-0001 | Cartera única como fuente de verdad, estado calculado |
| ADR-0002 | Parámetro N único y compartido entre alertas y tablero |
| ADR-0003 | Scheduler/job programado con latencia máxima 5 min |
| ADR-0004 | Canal de notificación abstracto con default email |
| ADR-0005 | Tablero web responsive sin instalación (móvil-first) |

**Sprint Plan (Scrum Master)** — Sprint 1:

- **Sprint Goal:** Que el Proveedor/Gestor pase de reactivo a proactivo: registre su cartera con fecha de vencimiento y, N días antes, él y su cliente reciban alerta automática, con un tablero móvil de estados.
- **Capacidad:** 20 pts · **Comprometido:** 16 pts (US-04 + US-02 + US-03 + US-01)
- **Ratio compromiso/capacidad:** 80 % (sin sobrecomprometer)

</details>

<details>
<summary><strong>Roles del equipo</strong></summary>

| Rol | Subagente | Pregunta clave | Artefactos |
|---|---|---|---|
| **Product Owner** | `product-owner` | ¿Estamos construyendo lo correcto? | `epics.md`, `backlog.json` |
| **Developer** | `developer` | ¿Cómo lo construimos bien? | `stories.md` |
| **Scrum Master** | `scrum-master` | ¿Qué frena al equipo? | `sprint-plan.md`, `sprint-plan.json` |
| **Architect** | `architect` | ¿Qué estructura sostiene esto en el tiempo? | `architecture.md`, `adr/` |

Cada rol es un subagente Claude Code en `.claude/agents/`. Los comandos `/delivery:*` los invocan mediante la herramienta Task para mantener sus perspectivas separadas.

</details>

<details>
<summary><strong>Uso rápido — reproducir el delivery</strong></summary>

```bash
# 1. Clonar el repo
git clone https://github.com/Jumandi08/agile-delivery-team.git
cd agile-delivery-team

# 2. Abrir en Claude Code
# (requiere Claude Code CLI instalado)

# 3. Ejecutar el flujo completo sobre el caso facturacion
/delivery:generate-epics   facturacion
/delivery:generate-stories facturacion
/delivery:architecture     facturacion
/delivery:sprint-plan      facturacion
/delivery:report           facturacion

# 4. Demo del gate DoR/INVEST (Objetivo 7)
# 4a. El backlog en demo-gate tiene una historia floja — el gate BLOQUEA:
/delivery:generate-stories deliveries/demo-gate

# 4b. Ver el backlog corregido en demo-gate/outputs/backlog-fixed.json
#     y reemplazar backlog.json para que el gate PASE.
```

**Requisitos:** Claude Code CLI · Python 3.x (para el hook y el reporte).

</details>

---

## Reglas no negociables del equipo

1. **Cero invención** — todo debe trazar al `inbox/` (Discovery Agent Unidad 1).
2. **Trazabilidad** — épicas citan ítems del MVP; historias citan requisitos de origen; ADRs citan la fuerza que los motiva.
3. **INVEST + DoR es ley** — el gate lo verifica automáticamente; no se puede esquivar.
4. **Valor antes que solución** — prioridad por valor (output → outcome → impact).
5. **Aislamiento** — cada delivery en su carpeta; nunca se mezclan datos entre deliveries.
