## Planes de implementación

Los planes son documentos de ejecución detallada. **No reemplazan** a `progress.md` ni a `history.md`.

### Ubicación y formato

- Ruta por defecto: `docs/planes/<slug>.md` (fallback: `planes/<slug>.md`).
- `slug`: título en minúsculas, sin acentos, con `-` en lugar de espacios/símbolos; se puede corregir antes de guardar.
- **Formato con frontmatter YAML:** cada plan debe comenzar con un bloque de metadatos:

```yaml
---
estado: borrador|aprobado|en ejecución|implementado|descartado|diferido
fecha: DD/MM/YYYY
rama: {{RAMA}}
contexto: [[AGENTS]] · [[Proyecto {{PROJECT_NAME}}]] · [[progress]]
tags:
  - plan
---
```

- El estado también se lee desde una línea `> **Estado:** ...` si no hay frontmatter; al escribir, usar la línea de blockquote.
- Al leer, tomar el primer token del estado y normalizarlo (case-insensitive); se permite texto adicional (ej. “Implementado el 14/11/2026”).
- **Idempotencia:** `okk init` y `okk actualiza bitacora` no deben fallar ni duplicar si la gobernanza ya existe. Si `docs/planes/<slug>.md` ya existe, se actualiza en lugar de crear uno nuevo.
- **Versionado leve:** el frontmatter incluye el campo `version: 1` para futuras migraciones de formato.

Template estándar:

```markdown
# Plan — {{TITULO}}

> **Estado:** borrador|aprobado|en ejecución|implementado|descartado|diferido
> **Fecha:** DD/MM/YYYY
> **Rama:** {{RAMA}}
> **Contexto:** [[AGENTS]] · [[Proyecto {{PROJECT_NAME}}]] · [[progress]]

## 1. Objetivo

## 2. Decisiones

## 3. Cambios por área

## 4. Orden de implementación

## 5. Verificación

## 6. Riesgos

## 7. Definition of Done

## 8. Registro de cambios
```

### Jerarquía

| Archivo | Responsabilidad |
|---|---|
| `docs/planes/<slug>.md` | Detalle de implementación: decisiones, orden, verificación y riesgos |
| `progress.md` | Estado actual, fase, siguiente paso y enlace al plan activo |
| `history.md` | Solo cierres de fase |
| `AGENTS.md` / `Proyecto` | Reglas y contexto; no duplicar el plan |

### Selección del plan activo

1. Plan enlazado en el “Next Immediate Step” de `progress.md` (siempre que no sea un ítem que vive solo en `## Backlog`).
2. Plan con estado `aprobado` o `en ejecución` que no esté enlazado únicamente desde `## Backlog`.
3. El plan modificado más recientemente que no esté `implementado`, `descartado` ni `diferido` y no esté enlazado únicamente desde `## Backlog`.

**Exclusión por backlog:** un plan es **de backlog** (y por tanto **nunca** es plan activo) si su estado normalizado es `diferido` **o** si su enlace aparece solo en ítems de `## Backlog` (y no en `Next Immediate Step` ni en tareas del `Implementation Checklist`). Esto se evalúa por vínculo y estado, no solo por el texto completo de `> **Estado:**` (así, `aprobado (en backlog…)` con primer token `aprobado` también queda excluido si solo se enlaza desde `## Backlog`).

Si hay más de un candidato, preguntar cuál continuar.

### Regla de persistencia

- Los planes se crean y actualizan **solo** desde `okk actualiza bitacora`; `okk plan` genera el borrador y no lo persiste.
- Un plan puede existir solo en la conversación; `okk actualiza bitacora` debe detectarlo y ofrecer guardarlo.
- Si el plan no fue aprobado explícitamente, guardarlo como `borrador`; si el usuario lo aprobó, `aprobado`.
- `okk sigamos`, `okk status`, `okk sync` y el cierre de sesión solo leen, muestran o advierten; no escriben planes.

### Conflictos: la última decisión manda

- Precedencia: decisión explícita más reciente > plan guardado > borrador/propuesta.
- Si una decisión posterior contradice el plan:
  1. actualizar el plan con la decisión nueva;
  2. conservar la anterior en `## 8. Registro de cambios`:
     ```markdown
     - DD/MM/YYYY: "<decisión anterior>" → reemplazada por "<decisión nueva>".
     ```
  3. si cambia alcance, fase o siguiente paso, actualizar `progress.md`.
- Si el plan completo queda obsoleto: estado `descartado` y motivo en el registro.
- Si solo cambia un paso: marcarlo como reemplazado sin borrar el contexto.

---

### Plan Conventions

- Default path: `docs/planes/<slug>.md` (fallback `planes/<slug>.md`).
- Slug: lowercase, no accents, non-alphanumeric characters replaced by `-`, trimmed. Allow correction before saving.
- Write state as `> **Estado:** borrador|aprobado|en ejecución|implementado|descartado|diferido`.
- Read state from that line or from front matter `estado:` (normalize first token to lowercase; e.g. `diferido (en backlog)` → `diferido`).
- `diferido` = plan aparcado para un ítem del Backlog: nunca se elige como plan activo. Tampoco se elige un plan enlazado únicamente desde `## Backlog`, aunque su estado sea `aprobado`.
- Precedence: latest explicit decision > saved plan > draft. Superseded decisions go to `## 8. Registro de cambios`.
- Plans are written only by `okk actualiza bitacora`; `okk plan` drafts them and never writes. Other triggers read or warn (incluido `okk backlog tomar`, que no edita el `.md` del plan).
- Do not duplicate plan details in `progress.md`; link the plan instead.
