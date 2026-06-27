# ADR-0004 · Motor de alertas con canal de notificación abstracto (email/WhatsApp), default email
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza
- **R-05** (funcional): "permitir configurar el canal de alerta por cliente (al
  menos: email o WhatsApp)".
- **US-02** y **US-03**: la notificación se entrega "por el canal configurado (email
  o WhatsApp; default email por R-05)".
- **US-03** declara que la alerta al cliente **reutiliza el motor de alertas** y el
  parámetro N de US-02: el mecanismo de envío es el mismo, cambia el destinatario.
- Riesgo 4 del `mvp-canvas.md`: no se sabe aún qué canal revisa realmente cada
  cliente; por eso debe ser configurable y validable en el piloto.

## Decisión
Un **único motor de alertas** compone la notificación (nombre del cliente, fecha
exacta de vencimiento, acción/acceso a la renovación) y la envía a través de una
**abstracción de canal**: una interfaz única detrás de la cual viven las
implementaciones de **email** y **WhatsApp**. El canal es **configurable por
cliente**, con **default email** (R-05). El motor sirve tanto a US-02 (destinatario:
Proveedor/Gestor) como a US-03 (destinatario: cliente) sin duplicarse; el motor **no
conoce el proveedor concreto** de cada canal.

## Alternativas consideradas
- **Acoplar el envío a un canal único (solo email)** — no: R-05 exige al menos email
  y WhatsApp configurables por cliente.
- **Dos motores separados** (uno para el Proveedor, otro para el cliente) — no:
  US-03 dice explícitamente que reutiliza el motor; duplicarlo es trabajo de más.
- **Elegir ya el proveedor concreto de WhatsApp/email** — no: no es necesario para
  fijar la forma del componente y ataría el MVP a un proveedor; queda como open
  question (`architecture.md`). La abstracción permite decidirlo después sin tocar el
  motor.

## Consecuencias
- Ganamos: un solo motor reutilizado por US-02 y US-03; añadir o cambiar un canal es
  una nueva implementación de la interfaz, sin tocar el motor ni el scheduler;
  default email reduce el alcance inicial.
- Costo aceptado: hay que definir y mantener el contrato de la interfaz de canal.
  Es el costo mínimo que R-05 impone y habilita validar en el piloto qué canal
  funciona mejor (riesgo 4 del canvas).
- La **elección del proveedor** de email y de la API de WhatsApp (y sus costos/SLA)
  se difiere como open question.
