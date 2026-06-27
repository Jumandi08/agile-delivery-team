# Arquitectura del MVP — Gestor de vencimientos de firmas digitales

Delivery: `facturacion` · Generado por: Architect · Fecha: 2026-06-20

Esta arquitectura describe **lo más simple que sostiene el outcome** del
`mvp-canvas.md`: que el Proveedor/Gestor renueve el 80%+ de las firmas con ≥7 días
de anticipación y que ningún cliente quede bloqueado por un vencimiento no
anticipado. Maximiza el trabajo no hecho: solo aparece lo que una historia, un
requisito o una épica ya existente **obliga** a construir. Todo lo demás se
declara explícitamente como decidido NO hacer todavía (sección final).

Cada decisión técnica relevante vive en su propio ADR bajo `adr/`. Aquí se
muestran los componentes y su trazabilidad; el porqué de cada uno se detalla en
el ADR que se cita.

---

## Componentes del MVP

| Componente | Qué hace | Fuerza que lo obliga | ADR |
|---|---|---|---|
| **Registro de clientes** | Alta de cliente con nombre, fecha de vencimiento y canal de alerta. Valida que la fecha no esté vacía. | US-04 · `mvp:funcionalidad-minima-1` · R-05 | ADR-0001 |
| **Cartera (almacenamiento)** | Única fuente de verdad: `Cliente{nombre, fecha_vencimiento, canal}`. El estado (al día / por vencer / vencida) se calcula on-the-fly desde la fecha y el parámetro N; no se persiste. | US-04, US-01 · R-04 | ADR-0001 |
| **Parámetro N (negocio)** | Días de anticipación, único y compartido. Default 15, mínimo 7. Define a la vez la ventana de alerta y la frontera de estados del tablero. | US-02, US-01, US-03 · outcome del canvas (≥7 días) · R-03 | ADR-0002 |
| **Scheduler / job programado** | Evalúa periódicamente las fechas de vencimiento de la cartera contra N y dispara el trigger de alerta. Garantiza latencia desde el trigger ≤ 5 min. | US-02 · `mvp:funcionalidad-minima-2` · R-08 | ADR-0003 |
| **Motor de alertas** | Recibe el trigger, compone la notificación (nombre del cliente, fecha exacta, acción de renovación) y la envía a través del canal configurado. Reutilizado por la alerta al Proveedor (US-02) y al cliente (US-03). | US-02, US-03 · `mvp:funcionalidad-minima-2` | ADR-0004 |
| **Abstracción de canal de notificación** | Interfaz única detrás de la cual viven los canales email y WhatsApp. Configurable por cliente, **default email**. El motor no conoce el proveedor concreto. | R-05 · US-02, US-03 | ADR-0004 |
| **Tablero de cartera (web responsive)** | Lee la cartera, calcula el estado de cada cliente con N y lo muestra con días restantes; "vencida" destacada en rojo. Web accesible desde móvil **sin instalar software**. | US-01 · R-04, R-09 · `mvp:funcionalidad-minima-3` | ADR-0005 |

Destinatarios de la notificación (fuera del límite del sistema): el
**Proveedor/Gestor** (US-02) y el **cliente final** (US-03), cada uno por su canal
configurado.

---

## Diagrama de componentes

```mermaid
flowchart TB
  classDef comp   fill:#0F766E,color:#fff,stroke:#0B4F4A;
  classDef param  fill:#6D28D9,color:#fff,stroke:#4C1D95;
  classDef actor  fill:#E2EAF3,stroke:#0F766E,color:#0E1A26;
  classDef out    fill:#FBE7E7,stroke:#B91C1C,color:#0E1A26,stroke-dasharray:5 3;

  PG["Proveedor / Gestor\n(usuario primario)"]:::actor
  CL["Cliente final\n(destinatario de alerta)"]:::actor

  subgraph MVP["MVP — dentro de alcance"]
    REG["Registro de clientes\n(US-04 · R-05)"]:::comp
    DB["Cartera\nCliente{nombre, fecha_venc, canal}\nfuente de verdad · estado calculado\n(US-04 · US-01 · R-04)"]:::comp
    N["Parámetro N\ndefault 15 · mínimo 7\n(US-02 · US-01)"]:::param
    SCH["Scheduler / job\nevalúa vencimientos vs N\nlatencia trigger ≤ 5 min\n(US-02 · R-08)"]:::comp
    ENG["Motor de alertas\ncompone y envía\n(US-02 · US-03)"]:::comp
    CH["Abstracción de canal\nemail | WhatsApp · default email\n(R-05)"]:::comp
    DASH["Tablero web responsive\nestados al día/por vencer/vencida\nmóvil sin instalar (US-01 · R-09)"]:::comp
  end

  PG -->|"registra cliente + fecha + canal"| REG
  REG -->|"persiste"| DB
  N -.->|"configura ventana"| SCH
  N -.->|"configura frontera de estados"| DASH
  DB -->|"fechas de la cartera"| SCH
  SCH -->|"trigger N días antes"| ENG
  ENG -->|"a través de"| CH
  CH -->|"alerta al Proveedor (US-02)"| PG
  CH -->|"alerta al cliente (US-03)"| CL
  PG -->|"consulta desde el móvil"| DASH
  DB -->|"lee cartera"| DASH

  subgraph OUT["Fuera del MVP — decidido NO hacer todavía"]
    direction LR
    TRIB["Integración con\nente tributario\n(fechas automáticas)"]:::out
    ONB["Onboarding\nautomatizado de clientes\n(R-06)"]:::out
    GEST["Estado 'en gestión' /\nrespuesta del cliente\n(descope US-03)"]:::out
    SUP["Soporte / base de\nconocimiento (R-07, R-10)\ntraducción de errores (R-01)"]:::out
  end
```

> Paleta (skill §7): teal (`#0F766E`) = componentes/base · morado (`#6D28D9`) =
> parámetro de negocio transversal · azul claro = actores externos · rojo punteado
> = fuera del MVP (decidido NO hacer todavía).

---

## Justificación de valor y simplicidad

- **El flujo crítico es uno solo:** dato confiable (US-04) → evaluación contra N
  (scheduler) → alerta a tiempo (motor + canal). Es exactamente la cadena que mueve
  la métrica de éxito del canvas (% de renovaciones antes del vencimiento, meta
  ≥80%). Todo componente fuera de esa cadena tendría que justificarse por una
  fuerza del inbox; no la hay, así que no se construye.
- **Una sola fuente de verdad (la cartera).** El estado al día / por vencer /
  vencida **no se almacena**: se calcula desde `fecha_vencimiento` y N cada vez que
  se necesita (tablero y scheduler). Esto evita estado duplicado que se
  desincronice, y es lo que ya asumieron las historias (US-01 calcula el estado, no
  lo guarda). Ver ADR-0001.
- **Un parámetro N, no dos.** El Developer ya decidió en `stories.md` que la
  ventana de alerta (US-02) y la frontera de estados del tablero (US-01) comparten
  el mismo N. La arquitectura respeta esa coherencia: un único parámetro de negocio
  configurable. Ver ADR-0002.
- **El motor de alertas se construye una vez** y sirve a US-02 y US-03 (la propia
  US-03 declara que "reutiliza el motor de alertas"). El canal queda detrás de una
  interfaz para no acoplar el motor a un proveedor concreto (R-05). Ver ADR-0004.
- **El scheduler es lo mínimo que cumple R-08.** Un job programado que corre con
  frecuencia suficiente para que, una vez que un cliente entra en la ventana N, la
  alerta se entregue con latencia ≤ 5 min desde el trigger. No se diseña streaming
  ni colas avanzadas: no hay fuerza que lo pida. Ver ADR-0003.
- **Tablero web responsive, no app nativa.** R-09 exige acceso desde móvil **sin
  instalar software**; una web responsive lo cumple con el menor costo. Ver
  ADR-0005.

---

## Decididos NO hacer todavía (open questions)

Lo siguiente **no** se decide en esta arquitectura. O el descubrimiento no lo
respalda, o la decisión todavía no es necesaria para sostener el outcome del MVP.
Se registra explícitamente para no sobre-diseñar; **no** son ADRs aceptados.

1. **Stack / framework concreto** (lenguaje, framework web, runtime). Ninguna
   fuerza del inbox lo determina. Se decide cuando el equipo arranque la
   construcción, según sus capacidades. Por ahora la arquitectura es agnóstica.
2. **Motor de base de datos específico.** La cartera del segmento es de 10–100+
   clientes (`mvp-canvas.md`); cualquier almacenamiento persistente razonable
   sirve. Elegir el producto concreto no es necesario todavía y no cambia la forma
   de los componentes.
3. **Proveedor concreto de email y de WhatsApp.** R-05 obliga a *abstraer* el canal
   (ADR-0004), no a casarse con un proveedor. La elección del proveedor (y los
   costos/SLA de la API de WhatsApp) se difiere; la abstracción permite decidirlo
   más tarde sin tocar el motor.
4. **Modelo multi-tenant.** El segmento del canvas es "un Proveedor/Gestor con su
   cartera". Soportar múltiples proveedores aislados en una sola instalación no está
   pedido por ninguna historia ni requisito. No se decide hasta que el negocio lo
   pida.
5. **Mecanismo de respuesta del cliente a la alerta y estado "en gestión".** Está
   **fuera de alcance del MVP** por decisión del Developer (descope de US-03 en
   `stories.md`): el inbox no especifica cómo responde el cliente ni define el
   estado "en gestión" (R-04 solo define al día / por vencer / vencida). No se
   diseña su flujo.
6. **Integración automática con el ente tributario** para obtener fechas de
   vencimiento. El `mvp-canvas.md` la declara fuera de alcance; el dato se ingresa
   manualmente en US-04. No se diseña la integración.
7. **Onboarding automatizado de clientes (R-06)**, **base de conocimiento /
   autoservicio de soporte (R-07, R-10)** y **traducción de errores técnicos
   (R-01)**. El canvas y el `epics.md` los dejan fuera del MVP (atienden dolores del
   comerciante o de soporte, no el outcome de renovación proactiva). No tienen
   componente en esta arquitectura.
8. **Autenticación / gestión de usuarios y de permisos.** Ninguna historia del MVP
   especifica login, roles ni control de acceso. Se reconoce como necesidad probable
   antes de producción, pero como **open question** a resolver cuando exista una
   fuerza (p. ej. el piloto con datos reales), no como ADR aceptado.

> Cuando alguna de estas open questions reciba una fuerza real (un requisito nuevo,
> un hallazgo del piloto, una decisión del PO), se promoverá a ADR con su
> trazabilidad. Hasta entonces, la regla es: lo más simple que funcione.
