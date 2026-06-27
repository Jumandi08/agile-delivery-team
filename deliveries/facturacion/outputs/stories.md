# Historias refinadas — Delivery `facturacion`

MVP: seguimiento proactivo de vencimientos de firmas digitales para el Proveedor/Gestor.
Todas las historias trazan al `inbox/` (descubrimiento). Cero invención: las decisiones
de refinamiento se anclan a un ítem del inbox; los riesgos del canvas se documentan para
validarse en el piloto, no se inventan respuestas.

Parámetro transversal **N** (días de anticipación de la alerta): configurable, **valor por
defecto 15 días**, **mínimo 7 días** (ancla al outcome del `mvp-canvas.md`: renovar con
≥7 días de anticipación, y a R-03 "tiempo suficiente"). El mismo N define la frontera de
estados del tablero (US-01), para que alertas y tablero sean coherentes.

---

### US-04 · Registrar fecha de vencimiento de un cliente nuevo · épica E-02 · 3 pts
**Como** Proveedor/Gestor, **quiero** registrar la fecha de vencimiento de la firma de un
cliente nuevo, **para** que el sistema lo incluya en el seguimiento automático desde el
primer día.

Criterios de aceptación (Gherkin):
- Dado que doy de alta un cliente, cuando ingreso su nombre y su fecha de vencimiento de firma, entonces el sistema lo agrega al tablero y programa sus alertas según el parámetro N (US-02).
- Dado un campo de fecha de vencimiento vacío, cuando intento guardar, entonces el sistema me lo indica y no guarda hasta completarlo.
- Dado un cliente recién registrado, cuando consulto el tablero, entonces aparece con su estado calculado a partir de la fecha de vencimiento ingresada (al día / por vencer / vencida).

Origen: `user-stories.md` US-04 · `mvp-canvas.md` funcionalidad-mínima-1 (registro de clientes con fecha de vencimiento) · fuente `entrevista-03-onboarding.md`.

**Riesgos/supuestos (validar en piloto):**
- Riesgo 1 del canvas: el proveedor conoce o puede obtener la fecha de vencimiento de cada firma (`entrevista-02-renovaciones.md`). No bloquea el build: la historia es construible y testeable; se valida cuando el proveedor cargue datos reales en el piloto.
- Riesgo 2 del canvas: el proveedor adopta la herramienta para registrar ese dato. Es un supuesto de adopción, no un hueco de especificación; se mide en el piloto (carga efectiva de la cartera).

---

### US-02 · Alerta automática al Proveedor/Gestor N días antes del vencimiento · épica E-01 · 5 pts
**Como** Proveedor/Gestor, **quiero** recibir una alerta automática cuando la firma de un
cliente esté a N días de vencer, **para** renovarla con anticipación y evitar el recargo por
renovación de último minuto.

Criterios de aceptación (Gherkin):
- Dado un parámetro N de días de anticipación configurable, cuando reviso su configuración, entonces el valor por defecto es 15 días y el sistema no admite un valor menor a 7 días (mínimo que asegura el outcome de ≥7 días de anticipación).
- Dado un cliente cuya firma vence en N días, cuando se cumple ese plazo, entonces el Proveedor/Gestor recibe una notificación por el canal configurado (email o WhatsApp; default email por R-05).
- Dado que el Proveedor/Gestor recibió la alerta, cuando la abre, entonces ve el nombre del cliente, la fecha exacta de vencimiento y un acceso directo al proceso de renovación.
- Dado que se dispara el trigger de la alerta, cuando el sistema la entrega, entonces la latencia desde el trigger no supera los 5 minutos (R-08).

Origen: `user-stories.md` US-02 · `mvp-canvas.md` funcionalidad-mínima-2 (alertas automáticas N días antes) · R-03 (alerta al proveedor con tiempo suficiente) · R-05 (canal configurable) · R-08 (latencia ≤ 5 min).

Dependencias: US-04 (sin la fecha registrada no hay trigger de alerta).

**Decisiones de refinamiento:**
- Valor por defecto de N: se fija **default 15 días, mínimo 7 días**. El inbox no daba un número exacto, pero el outcome del `mvp-canvas.md` exige renovar con ≥7 días de anticipación y R-03 pide "tiempo suficiente"; 15 días da margen real sobre ese piso de 7 sin inventar una cifra ajena al descubrimiento. N queda configurable (negociable).

**Riesgos/supuestos (validar en piloto):**
- Riesgo 4 del canvas: el canal elegido (email/WhatsApp) es el que el proveedor revisa realmente. No bloquea el build (el canal es configurable por R-05, default email); se valida observando la tasa de apertura/reacción en el piloto.

---

### US-03 · Alerta directa al cliente N días antes del vencimiento · épica E-01 · 3 pts
**Como** Proveedor/Gestor, **quiero** que mis clientes reciban una alerta directa de
vencimiento de su firma, **para** que colaboren en la renovación sin que yo tenga que
perseguirlos.

Criterios de aceptación (Gherkin):
- Dado un cliente con alerta habilitada y un canal configurado (email o WhatsApp; default email por R-05), cuando su firma esté a N días de vencer (mismo parámetro N de US-02, default 15), entonces el cliente recibe una notificación por ese canal.
- Dado que se entrega la alerta al cliente, cuando ésta llega, entonces incluye el nombre del cliente, la fecha exacta de vencimiento y una indicación de que debe renovar su firma.
- Dado que se dispara el trigger de la alerta al cliente, cuando el sistema la entrega, entonces la latencia desde el trigger no supera los 5 minutos (R-08).

Origen: `user-stories.md` US-03 · `mvp-canvas.md` funcionalidad-mínima-2 ("alertas automáticas al Proveedor y al cliente") · R-02 (alertar al comerciante con anticipación) · R-05 (canal configurable).

Dependencias: US-04 (cliente registrado) y US-02 (reutiliza el motor de alertas y el parámetro N).

**Decisiones de refinamiento (descope):**
- El estado **"en gestión"** y el flujo de "el cliente responde o toma acción" **se sacan del MVP**. Ese estado no existe en el modelo de estados del descubrimiento —R-04 define solo al día / por vencer / vencida— y `mvp-canvas.md` funcionalidad-mínima-2 solo pide "alertas automáticas al proveedor y al cliente". El mecanismo de respuesta del cliente (canal de respuesta, confirmación) no está especificado en el inbox; en vez de inventarlo, la historia MVP queda como "el cliente recibe la alerta por el canal configurado N días antes". El seguimiento del estado "en gestión" / confirmación de respuesta del cliente queda **fuera de alcance del MVP** para una iteración posterior. Esto reduce su tamaño a 3 pts.

**Riesgos/supuestos (validar en piloto):**
- Riesgo 3 del canvas: el cliente actúa sobre la alerta con tiempo suficiente (`entrevista-02-renovaciones.md`). No bloquea el build; es justo lo que mide la métrica de éxito del piloto.
- Riesgo 4 del canvas: el canal elegido (email/WhatsApp) es el que el cliente revisa. Canal configurable por R-05 (default email); se valida en el piloto por la reacción real del cliente.

---

### US-01 · Tablero de estado de la cartera (móvil) · épica E-03 · 5 pts
**Como** Proveedor/Gestor, **quiero** ver el estado de vencimiento de todas las firmas de mi
cartera en un solo tablero accesible desde el móvil, **para** identificar de un vistazo quién
necesita renovación antes de que se bloquee.

Criterios de aceptación (Gherkin):
- Dado un cliente cuya fecha de vencimiento es futura y faltan más de N días (parámetro de US-02, default 15), cuando abro el tablero, entonces su estado es "al día".
- Dado un cliente cuya firma vence dentro de la ventana de alerta (≤ N días, default 15) y aún no ha vencido, cuando abro el tablero, entonces su estado es "por vencer".
- Dado un cliente cuya fecha de vencimiento ya pasó, cuando abro el tablero, entonces su estado es "vencida" y aparece destacado con estado rojo.
- Dado que tengo clientes registrados, cuando abro el tablero, entonces veo cada cliente con su estado y los días restantes hasta el vencimiento.
- Dado que abro el tablero desde un dispositivo móvil, cuando lo cargo, entonces es accesible sin instalar software adicional (R-09).

Origen: `user-stories.md` US-01 · `mvp-canvas.md` funcionalidad-mínima-3 (tablero con estados al día / por vencer / vencida) · R-04 (tablero con estados) · R-09 (accesible desde móvil sin instalación).

Dependencias: US-04 (sin clientes registrados con fecha no hay nada que mostrar ni estado que calcular).

**Decisiones de refinamiento:**
- Umbral "al día" vs "por vencer": **se deriva del mismo N de la ventana de alerta de US-02** ("por vencer" = ≤ N días, default 15; "vencida" = fecha pasada; "al día" = > N días). El inbox no daba un número independiente; reutilizar el parámetro ya decidido mantiene tablero y alertas coherentes (un solo parámetro de negocio) y traza a R-04 sin inventar un valor nuevo.
