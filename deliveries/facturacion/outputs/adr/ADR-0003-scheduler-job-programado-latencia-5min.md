# ADR-0003 · Scheduler/job programado que evalúa vencimientos con latencia ≤ 5 min
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza
Las alertas deben dispararse solas, sin que el Proveedor/Gestor lo recuerde:
- **`mvp:funcionalidad-minima-2`**: "alertas automáticas al Proveedor y al cliente N
  días antes del vencimiento".
- **US-02**: "cuando se cumple ese plazo, entonces recibo una notificación".
- **R-08** (no funcional): la **latencia desde el trigger es ≤ 5 minutos**.
- Persona Proveedor/Gestor: hoy controla vencimientos "en Excel, WhatsApp o de
  memoria" y se entera "cuando el cliente ya está bloqueado". El sistema debe
  eliminar esa dependencia de la memoria humana.

El estado depende del paso del tiempo (ADR-0001): nadie hace una acción que dispare
la alerta; es la fecha la que entra en la ventana N. Hace falta un mecanismo que
revise la cartera periódicamente.

## Decisión
Un **scheduler / job programado** evalúa periódicamente las fechas de vencimiento de
la cartera contra el parámetro N (ADR-0002) y, cuando un cliente entra en la
ventana, **dispara el trigger** que el motor de alertas (ADR-0004) convierte en
notificación. La frecuencia de evaluación se fija de modo que, una vez generado el
trigger, la **entrega de la alerta ocurra con latencia ≤ 5 min** desde ese trigger
(R-08).

## Alternativas consideradas
- **Disparo solo ante una acción del usuario** (al abrir el tablero, al guardar) —
  no: violaría "sin depender de que el usuario lo recuerde" (R-02/R-03) y dejaría sin
  alerta a quien no abra la app.
- **Arquitectura de streaming / colas de eventos en tiempo real** — no: sobre-diseño.
  Ninguna fuerza pide tiempo real; R-08 acota la latencia desde el *trigger*, no
  exige eventos instantáneos. Para 10–100+ clientes un job programado basta.
- **Recordatorios manuales** — no: es justo el dolor `seguimiento-manual-firmas` que
  el MVP elimina.

## Consecuencias
- Ganamos: alertas automáticas y deterministas que cumplen R-08 con el mínimo de
  infraestructura; elimina la dependencia de la memoria del Proveedor/Gestor.
- Costo aceptado: hay una latencia acotada (no instantánea) entre que el cliente
  entra en la ventana N y la alerta sale; R-08 la admite mientras sea ≤ 5 min desde
  el trigger. El intervalo concreto del job y la idempotencia (no reenviar la misma
  alerta) son detalles de implementación a fijar en la construcción.
- La **plataforma concreta** del scheduler (cron, scheduler gestionado, etc.) queda
  como open question del stack (`architecture.md`); aquí se decide la *forma*, no la
  tecnología.
