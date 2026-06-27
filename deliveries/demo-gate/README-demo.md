# Demo del gate DoR/INVEST — Objetivo 7

Este directorio contiene un escenario diseñado para demostrar el **gate automático de calidad**
(`dor-invest-gate.py`), primero provocando un **bloqueo** y luego mostrando la **resolución**.

---

## Paso 1 — Provocar el bloqueo

El archivo `outputs/backlog.json` contiene dos historias intencionalmente flojas:

| Historia | Problemas |
|---|---|
| US-01 | Términos vagos (`rápido`, `intuitivo`), sin criterios de aceptación, estimación = 0, tiene preguntas abiertas bloqueantes |
| US-02 | Falta `as_a` y `so_that`, estimación = 13 pts (supera el máximo de 8), depende de `US-99` que no existe |

**Comando para disparar el bloqueo:**

```
/delivery:generate-stories deliveries/demo-gate
```

El gate intercepta la escritura de `stories.md` y emite un error como este:

```
dor-invest-gate: BLOQUEADO — el backlog no está listo para el sprint.

  ✗ US-01: sin criterios de aceptación (no es testeable).
  ✗ US-01: sin estimación válida en puntos (no es estimable).
  ✗ US-01: tiene preguntas abiertas sin resolver (no está 'ready').
  ✗ US-01: usa un término vago ('que el sistema sea rápido e intuitivo') sin criterio medible.
  ✗ US-02: falta 'Como' (formato de historia incompleto).
  ✗ US-02: falta 'para' (formato de historia incompleto).
  ✗ US-02: 13 pts supera el máximo de 8 (no es pequeña; divídela).
  ✗ US-02: depende de 'US-99', que no existe en el backlog.
```

---

## Paso 2 — Corregir y demostrar la resolución

Reemplazar el backlog flojo con la versión corregida:

```bash
# En la terminal del proyecto:
copy "deliveries\demo-gate\outputs\backlog-fixed.json" "deliveries\demo-gate\outputs\backlog.json"
```

O en PowerShell:
```powershell
Copy-Item "deliveries\demo-gate\outputs\backlog-fixed.json" "deliveries\demo-gate\outputs\backlog.json" -Force
```

Luego volver a correr el comando:

```
/delivery:generate-stories deliveries/demo-gate
```

Esta vez el gate pasa (`exit 0`) y el Developer genera `stories.md` sin bloqueo.

---

## Qué demuestra este escenario

- El gate **opera de forma independiente** del modelo: no confía en que Claude diga "ya está listo".
- Verifica el dato estructurado (`backlog.json`) contra reglas objetivas (INVEST + DoR).
- Es **gobernanza ejecutable**: protege la calidad sin intervención manual.
