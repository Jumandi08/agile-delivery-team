# ADR-0005 · Tablero como web responsive accesible desde móvil sin instalación
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza
- **R-09** (no funcional): "el tablero debe ser accesible desde dispositivo móvil
  **sin instalación de software adicional**".
- **US-01**: el Proveedor/Gestor abre el tablero "desde un dispositivo móvil" y debe
  cargarlo "sin instalar software adicional".
- Persona Proveedor/Gestor: "gestiona hoy desde WhatsApp/móvil" (`requisitos.md`
  R-09), opera con Excel y WhatsApp. El acceso natural es el navegador del móvil.
- **R-04**: el tablero muestra al día / por vencer / vencida con días restantes.

## Decisión
El tablero se construye como una **aplicación web responsive**, accesible desde el
navegador del móvil **sin instalar nada**. Lee la cartera (ADR-0001), calcula el
estado de cada cliente con N (ADR-0002) y los muestra con días restantes; "vencida"
se destaca en rojo (US-01 / R-04).

## Alternativas consideradas
- **App móvil nativa (iOS/Android)** — no: contradice R-09 ("sin instalación");
  obligaría a descargar e instalar, y duplicaría esfuerzo por plataforma.
- **Reporte enviado por email/WhatsApp en vez de tablero** — no: R-04/US-01 piden un
  tablero consultable a demanda con el estado de toda la cartera, no un envío
  estático.

## Consecuencias
- Ganamos: un solo frontend que funciona en móvil y escritorio sin instalación,
  alineado con cómo ya trabaja el Proveedor/Gestor; cumple R-09 al menor costo.
- Costo aceptado: el diseño debe ser responsive y usable en pantalla de móvil; es
  exactamente lo que R-09 exige. Capacidades nativas (offline, push del SO) no se
  contemplan porque ninguna historia las pide; las alertas viajan por el motor de
  notificaciones (ADR-0004), no por el tablero.
- El **framework/stack web concreto** queda como open question (`architecture.md`):
  esta decisión fija la *forma* (web responsive, sin instalación), no la tecnología.
