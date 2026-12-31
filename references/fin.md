## Trigger: "okk fin"

If the user types "okk fin":

1. Verify governance files exist; if they do NOT exist → inform and suggest `okk init`.
2. Run the `okk actualiza bitacora` flow (Caso A) before closing:
   - detect unsaved plans and decisions;
   - persist plans in `docs/planes/<slug>.md`;
   - apply “la última decisión manda”;
   - link active plans from `progress.md` (`Next Immediate Step` / checklist) and backlog plans only from `## Backlog` (estado `diferido` si está aparcado).
   - También ofrecer guardar en `## Backlog` las **"Candidatas al backlog (aún no guardadas)"** acumuladas en `okk chat` que aún no se hayan persistido.
   - This is the only step that writes plans; do not write them separately.
3. If `progress.md` has incomplete tasks **in `## 2. Implementation Checklist` (or in the active non-backlog plan)**:
   - report how many remain;
   - do **not** mark them as completed;
   - ask for confirmation before closing anyway.
   - **Las tareas pendientes en `## Backlog` NUNCA cuentan aquí como incompletas ni requieren confirmación para cerrar.** Quedan guardadas intactas para otra sesión.
4. If the phase is complete:
   - add the closure entry to `history.md`;
   - the plan state (`implementado`/`descartado`) is updated by the flow in step 2.
5. Auto-commit check → read `AGENTS.md` section 7 (Git):
   - If `Auto-commit on session end` = **Yes** → ask: "¿Quieres ejecutar `okk push`?"
     - **Sí** → execute the `okk push` flow
     - **No** → end session
   - If `Auto-commit on session end` = **No** → end session without asking for push
6. Show final summary: plan path and state, progress, history entry, commit/push result, pending tasks (de checklist activo) y línea informativa `Backlog guardado (intacto): N ítems` si el backlog no está vacío.
7. `okk fin` is not triggered by closing the OpenCode window; the user must type the command.

> [!warning] Cierre explícito
> `okk fin` cierra la sesión de trabajo. Si se cierra la ventana sin ejecutarlo, no se persisten planes ni decisiones pendientes.

### Example Interaction

```
USUARIO: okk fin

AI: 📝 Plan detectado y persistido en docs/planes/bodega-como-modulo-instalable.md
    ✅ progress.md: plan enlazado
    ✅ Fase registrada en history.md

    ¿Quieres ejecutar okk push? (Auto-commit = Yes)
    1. Sí, ejecutar okk push
    2. No, cerrar sin commit

USUARIO: 1

AI: ✅ Commit y push realizados
    ✅ Sesión cerrada
```

---

### At the END (when all tasks are done or user stops):

> [!tip] Cierre explícito
> El usuario puede disparar este bloque con `okk fin`. Sin ese comando (o una frase equivalente de cierre), el agente no debe asumir que la sesión terminó.
0. **Auto-detect decisions** → Scan the conversation for decisions not yet registered:
   - Review the full conversation looking for: tech choices, architecture decisions, coding rules, workflow changes, plans
   - Compare against content **already present in governance files** (read `AGENTS.md`, `Proyecto {{PROJECT_NAME}}.md`, `progress.md`, `docs/planes/*.md`)
   - Classify each decision to **ONE file only** (same table as `okk actualiza bitacora`)
   - Check for duplicates (Tipo B) — skip lines that already exist
   - Show list of unregistered decisions found:

   ```
   🔍 Decisiones detectadas en la conversación (no registradas aún):
   
   1. "Usaremos PostgreSQL en vez de SQL Server" → AGENTS.md (Stack)
   2. "El agente siempre debe validar inputs" → AGENTS.md (Reglas obligatorias)
   
   ¿Cuáles quieres registrar?
   [Enter = todas, numbers = selectivos, "n" = ninguna]
   ```

   - After user confirms → **edit files immediately** (same as `okk actualiza bitacora` Step 5)
   - This catches decisions the user forgot to register with `okk actualiza bitacora` and is intentionally redundant with it (safety net)

0b. **Planes no persistidos** → If the conversation contains an approved plan that is not saved in `docs/planes/`:
   - **Do not write it here.** Plan persistence belongs only to `okk actualiza bitacora`.
   - Show a warning and request: “Ejecuta `okk actualiza bitacora` para guardar/actualizar el plan”.
   - If the user confirms immediately, run the `okk actualiza bitacora` flow with plan detection.

1. **`history.md`** → Move completed phase with date (DD/MM/YYYY HH:MM America/Santiago)
2. **Auto-commit check** → Read `AGENTS.md` section 7 (Git):
   - If `Auto-commit on session end` = **Yes** → Ask: "¿Quieres ejecutar `okk push`?"
     - **Sí** → Execute `okk push` flow
     - **No** → End session
   - If `Auto-commit on session end` = **No** → End session without asking
