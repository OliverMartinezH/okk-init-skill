## Session Protocol (KISS — Auto-advance)

The session protocol advances automatically through tasks. Only stop to ask the user when:
- A task is ambiguous (not defined in `AGENTS.md`, `Proyecto {{PROJECT_NAME}}.md`, `progress.md` or the active plan)
- All tasks in `progress.md` (`## 2. Implementation Checklist` and active non-backlog plan) are completed — **o las restantes están bloqueadas**
- The next candidate would come only from `## Backlog` (**nunca** se entra al Backlog por auto-avance)
- The user interjects with a message

### At the START of each session:
1. Read `progress.md` → current phase and next step
2. Read `AGENTS.md` → rules, decisions and stack
3. Read `Proyecto {{PROJECT_NAME}}.md` → functional context
4. Read the active plan from `docs/planes/*.md` (see “Selección del plan activo”)
5. Use MCP Context7 if you need documentation

> [!tip] Plan activo
> Si hay plan activo, mostrarlo en el resumen junto con su estado y el siguiente paso incompleto. Si `progress.md` referencia un plan sin archivo, detenerse y pedir `okk actualiza bitacora`.

> [!warning] El Backlog nunca se auto-ejecuta
> El bucle siguiente recorre **únicamente** `## 2. Implementation Checklist` y el plan activo. Las viñetas `- **B<n>.**` de `## Backlog` **no** son tareas pendientes de la fase.
> Si se acaban (o están bloqueadas) las tareas del checklist/plan activo: detenerse, informar qué quedó bloqueado y mostrar cuáles ítems del `## Backlog` están `✅ disponibles` (sin bloqueos) para que el usuario elija. Nunca empezar un ítem del Backlog sin pedido explícito del usuario, y cuando lo pida promoverlo primero (moverlo de `## Backlog` a `Implementation Checklist`).

### Auto-advance loop:
For each incomplete task in `progress.md` inside `## 2. Implementation Checklist` (from current phase onward; never in `## Backlog`):
1. If there is an active plan (not `diferido` nor backlog-only), read it fully and follow its order/decisions before improvising.
2. Generate code for the task.
3. **Verify it** (typecheck + tests verdes + build/smoke cuando aplique)
4. **Update governance al avanzar cada sub-fase**:
   - `progress.md`: **tachar la casilla** del checklist de la sub-tarea (`[x]`) y añadir una **frase breve de verificación** en "Recent Iterations" (registro de hechos verificados, sin redacción extensa — KISS).
   - Plan activo: **no escribir el plan aquí**. Si cambió un paso o su estado, dejarlo anotado para que `okk actualiza bitacora` lo persista.
   - **No** registrar la sub-fase en `history.md`: ese archivo guarda **solo cierres de fase** completos.
5. If it completes a phase → add full entry to `history.md` (cierre de fase) and remind the user to run `okk actualiza bitacora` to mark the plan as `implementado`/`descartado`; do not write the plan here.
6. If the next task is defined (no ambiguity) → continue to next task
7. If ambiguous → ask the user before proceeding

> [!tip] Auto-advance
> Do NOT ask "what do you want to do now?" after completing a task.
> Continue to the next incomplete task automatically.
> Only stop for ambiguity, completion, or user interruption.

> [!tip] Gobernanza por sub-fase
> La bitácora se actualiza **al avanzar cada sub-tarea**, no solo al cerrar la fase:
> cada sub-fase completada y verificada → casilla tachada + frase breve en `progress.md`
> (Recent Iterations). `history.md` queda reservado a cierres de **fase** completos.

> [!tip] Cierre de fase al verificar
> Al completar y **verificar** una tarea/fase (typecheck + tests verdes + build/smoke OK), el agente cierra el ciclo **sin parar y sin pedir confirmación**: actualiza `progress.md` y registra la entrada en `history.md` en el mismo cierre (registro de hechos verificados, aprobación implícita). La aprobación explícita queda reservada únicamente para: modificar reglas/decisiones de gobernanza, cambios de alcance y commits. Tras el cierre, el agente consulta al usuario con qué seguir.

---

## Trigger: "okk sigamos"

If the user types "okk sigamos":

1. Verify governance files exist
2. If they do NOT exist → inform and suggest `okk init`
3. If they DO exist → **pull antes de comenzar** (alineado con "Pull before commit: Yes", **solo si el proyecto usa git**):
   - Comprobar si el proyecto usa git: existe el directorio `.git/` en la raíz.
   - Si **NO** hay git → omitir este paso y continuar (gobernanza sin versionar).
   - Si **SÍ** hay git:
     - Run `git fetch origin` (silenciosamente actualiza refs del remoto)
     - Check if behind remote: `git rev-list --count HEAD..origin/<branch>` (la rama activa; si hay múltiples remotos o ramas, usar la rama tracked actual)
     - If **behind > 0** → preguntar:
       ```
       ⚠️ Estás [N] commits behind origin/<branch>. 
       ¿Quieres hacer pull antes de empezar a trabajar?
         1. Sí, hacer pull
         2. No, continuar sin pull
       ```
       - **Sí** → `git pull`; si hay **conflictos** → STOP: "❌ Hay conflictos de merge. Resuélvelos manualmente y vuelve a ejecutar 'okk sigamos'."
       - **No** → continuar (advertencia: trabajarás sobre una base desactualizada)
     - If **behind = 0** → continuar en silencio
4. Load governance context: read `progress.md`, `AGENTS.md`, `Proyecto {{PROJECT_NAME}}.md` and the active plan (`docs/planes/*.md`, según “Selección del plan activo”: nunca `diferido` ni enlazado solo desde `## Backlog`).
5. Show summary of current state, including the active plan, its status and its next incomplete step.
6. If `progress.md` references a plan in `Next Immediate Step` that does not exist in `docs/planes/`, **stop** and ask the user to run `okk actualiza bitacora` before continuing (una referencia `(plan [[slug]])` dentro de `## Backlog` que apunte a un archivo inexistente **no** detiene `okk sigamos`: solo se informa como advertencia menor y se sigue con el checklist).
7. Identify the next incomplete and non-blocked task **from the active plan's current steps or `progress.md` → `## 2. Implementation Checklist`**. **Never** take tasks from `## Backlog` here, ni siquiera si están `✅ disponibles`.
   - Si no quedan tareas pendientes sin bloqueo en `Implementation Checklist` / plan activo (o todas las restantes dicen estar bloqueadas por cliente/tercero):
     - No entrar en auto-avance.
     - Mostrar: tareas bloqueadas restantes (con motivo), y **Backlog disponible** (lista breve de IDs y descripciones marcados `✅ disponible`, indicando cuántos más hay bloqueados en backlog).
     - Preguntar qué hacer (tomar un `B<n>` concreto, hacer `okk plan`/`okk chat`, o esperar). **Excepción:** si en la propia frase el usuario ya pidió seguir con trabajo no bloqueado (ej. `okk sigamos: sigue con una tarea no bloqueada`), tomar **primero** la primera tarea pendiente no bloqueada del `Implementation Checklist` y, solo si no hay ninguna, tomar el **primer ítem `✅ disponible` del `## Backlog`**, promoviéndolo primero (mover de `## Backlog` a `Implementation Checklist` según la operación `tomar`, informando el movimiento en una línea como parte de la ejecución pedida) y empezar a trabajar en él de inmediato.
8. **Auto-advance**: Start working on that task immediately (follow the **Auto-advance loop** in Session Protocol)
   - Do NOT ask "What do you want to do now?"
   - Only stop for ambiguity, completion, or user interruption
