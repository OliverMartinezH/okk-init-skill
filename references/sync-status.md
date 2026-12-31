## Trigger: "okk sync"

If the user types "okk sync":

1. Verify governance files exist
2. If they do NOT exist → inform and suggest `okk init`
3. If they DO exist → proceed with sync audit:

### Sync Rules

| Situation | Action |
|-----------|--------|
| Code exists, MD doesn't document | ADD to MD |
| MD documents, code exists | ✅ Synced (no change) |
| MD documents, code DOESN'T exist | MARK as "Not built" (do NOT delete) |
| MD documents, code was DELETED | MARK as "Removed" (do NOT delete) |

### Plan Sync

- Include `docs/planes/*.md` in the audit (los planes con estado `diferido` o de ítems del Backlog se auditan como información futura: sus pasos aún no construidos se reportan en un grupo aparte `🗂️ Backlog / diferido (no construido aún, esperado)`, **no** como desfase pendiente del trabajo actual).
- If a plan step describes something that does not exist in code → report it as **Not built** (do not delete).
- If the code related to a plan was removed → report it as **Removed** (do not delete).
- `okk sync` never creates or updates plan files; it only reports. To persist a plan change, direct the user to `okk actualiza bitacora`.

### Backlog Sync (exclusiones y coherencia)

- **No auditar existencia de código para `## Backlog`:** los ítems de `## Backlog` son *"algún día"*; es normal y correcto que su código NO exista. Nunca los reportes como `Pending - Not built` ni propongas cambiarlos a `Not built`/`Removed` por falta de código.
- Sí verificar **integridad interna** del Backlog (solo reportar y proponer corrección con confirmación):
  - Si `progress.md` no tiene sección `## Backlog`: informar que falta (no es error; se crea solo si el usuario la quiere).
  - Ítems con formato `- [ ]` dentro de `## Backlog` → proponer convertirlos a `- **B<n>.**` con ID estable.
  - La **misma tarea** aparece en `## Backlog` **y** en `## 2. Implementation Checklist` (duplicado cruzado dentro de `progress.md`) → proponer quitarla de `## Backlog` si ya está activa en checklist (o moverla, según confirme el usuario).
  - Enlaces `(plan [[slug]])` en `## Backlog` cuyo `docs/planes/<slug>.md` no existe → reportar `⚠️ plan de backlog enlazado sin archivo` (sugerir `okk actualiza bitacora`; no detiene nada).

### Sync Exclusions

> [!warning] Security: Do NOT scan these paths
> Always exclude from sync scanning:
> - `.git/` — Version control internals
> - `node_modules/`, `bin/`, `obj/`, `dist/` — Build artifacts
> - `.env*`, `*.key`, `*.pem`, `*.p12`, `*.jks` — Secrets and certificates
> - `secrets/`, `credentials/` — Sensitive directories
> - `*.log`, `*.tmp` — Temporary files

### Duplicate Scan (before sync audit)

Before scanning code, validate each governance file for duplicate lines (Tipo B):

1. For each `.md` file, compare every markdown list item (`* ...`, `- [ ] ...`, `- [x] ...`, `- **B...** ...`) against all others in the same file (en `progress.md`, revisar duplicados también **entre** `## Backlog` y `## 2. Implementation Checklist` con el mismo criterio)
2. If duplicates found, show:
   ```
   ⚠️ Duplicados encontrados (Tipo B):
   
   AGENTS.md:
   - "* **Runtime:** .NET 10 + C# 14" (líneas 3, 17)
   
   ¿Quieres limpiarlos antes del sync?
   1. Sí, eliminar duplicados
   2. No, continuar sync
   ```
3. If yes → remove duplicates (keep first occurrence). **Excepción — duplicado cruzado entre `## Backlog` y `Implementation Checklist`:** no uses "primera ocurrencia" a ciegas; si la tarea está activa en checklist, quítala del `## Backlog` (y viceversa solo si el usuario confirma que debe posponerse, actualizando `Next Immediate Step` si apuntaba a ella).

### Sync Flow

1. Read all governance files and `docs/planes/*.md`
2. Scan actual code structure using **explicit glob patterns only** (e.g., `src/**/*.cs`, `tests/**/*.cs`)
3. **Exclude** paths listed in Sync Exclusions above
4. Compare using sync rules
5. Show report:

```
📊 Sync Report - {{PROJECT_NAME}}

✅ Synced (12):
- Phase 1: Core (complete)
- Entity: Client
- Endpoint: GET /api/clients

➕ New in code (3):
- src/Services/PaymentService.cs
- src/Controllers/WebhookController.cs

⏸️ Pending - Not built (2):
- progress.md: "3.2 Add validation" → code doesn't exist
- docs/planes/bodega-modulo-s2.md: "instalar por defecto" → no implementado

❌ Removed from code (1):
- AGENTS.md: "LegacyService" → removed
- docs/planes/bodega-modulo-s2.md: "E2E Bodega por defecto" → reemplazado por opt-in

🗂️ Backlog ("algún día" — no auditado como código faltante) (3):
- B1. Dominio propio (plan [[dominio]]) — plan OK
- B2. Mapa de calor — espera B1
```

6. Ask: "Do you want to update the MD files?"
7. If yes → update MD (keep entries, change status)
8. If no → show report only

> [!warning] Never delete entries
> When code doesn't exist, MARK as "Not built" instead of deleting from MD.
> The MD files (including `docs/planes/*.md`) represent the plan/vision, not just what's built.

---

## Trigger: "okk status"

If the user types "okk status":

1. Verify governance files exist
2. If they do NOT exist → inform and suggest `okk init`
3. If they DO exist → read all governance files (`AGENTS.md`, `Proyecto`, `progress.md`, `history.md`) and `docs/planes/*.md`, then show the dashboard:

### Dashboard Format

```
📊 {{PROJECT_NAME}} - Estado del Arte

Progreso (fase activa): ████████░░░░░░░░░░░░ 40% (10/25)
Fase actual: 2 - Business Logic
Última sesión: 16/07/2026 - Phase 1 completed
Próximo paso: 2.1 Create domain entities
Plan activo: Bodega como módulo instalable — en ejecución
Siguiente paso del plan: Crear db/install.sql
Backlog (algún día): 4 ítems (2 disponibles) — siguiente disponible: B2 Mapa de calor
```

### What to show

| Field | Source |
|-------|--------|
| Progress bar | `progress.md` — **solo** casillas `- [ ]` / `- [x]` dentro de `## 2. Implementation Checklist` (o la sección de checklist que use el proyecto). Excluir siempre `## Backlog` (si el checklist del proyecto se llama distinto o no está numerado `## 2.`, usar la sección de checklist de fases y nunca `## Backlog`) |
| Current phase | `progress.md` (current phase section) |
| Last session | `history.md` (most recent entry) |
| Next step | `progress.md` (first unchecked, non-blocked task in `Implementation Checklist` — **nunca** desde `## Backlog`; si la primera pendiente está bloqueada, indicarlo: `2.3 … (bloqueada: …)`) |
| Active plan | `docs/planes/*.md` (selection rules: excluye `diferido` y planes enlazados solo desde `## Backlog`; si solo hay planes en backlog, mostrar `Plan activo: ninguno (hay N planes en backlog)`) |
| Plan status | Plan state line or front matter |
| Next plan step | First unchecked step in the active plan |
| Backlog | `progress.md` → `## Backlog`: total de ítems, cuántos están `✅ disponibles` (sin dependencias en backlog pendientes ni bloqueo externo) y primer ítem disponible en orden de lista. Si la sección está vacía: `Backlog: vacío`. Si no existe: no mostrar la línea o `Backlog: sin sección` |

> [!warning] Plan sin archivo
> Si `Next Immediate Step` o un ítem de `Implementation Checklist` enlaza un plan que no existe en `docs/planes/`, mostrar `⚠️ plan referenciado sin archivo` y pedir `okk actualiza bitacora`. Si el enlace faltante está **solo en `## Backlog`**, mostrarlo como nota informativa al final de la línea `Backlog` (`⚠️ B… enlaza plan [[slug]] sin archivo`), sin alarmar sobre el plan activo.
