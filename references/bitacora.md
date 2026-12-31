## Trigger: "okk actualiza bitacora"

If the user types "okk actualiza bitacora" (with or without text):

### Flow

1. Verify governance files exist
2. If they do NOT exist → inform and suggest `okk init`
3. If they DO exist → proceed:

### Step 1: Parse input

**Caso A: `okk actualiza bitacora` (sin texto)**
- Scan the full conversation history looking for decisions: tech choices, architecture, coding rules, workflow changes, phase/scope changes, **tareas futuras / aplazadas ("algún día", "para después", "cuando X") para el Backlog** **and plans** (including a plan that exists only in the conversation).
- Compare against content already present in governance files (`AGENTS.md`, `Proyecto {{PROJECT_NAME}}.md`, `progress.md` —incluido `## Backlog`—, `docs/planes/*.md`).
- Show only decisions NOT yet registered:
  ```
  🔍 Decisiones detectadas en la conversación (no registradas aún):
  
  1. "Usaremos PostgreSQL en vez de SQL Server" → AGENTS.md (Stack)
  2. "El agente debe validar inputs antes de procesar" → AGENTS.md (Convenciones de código)
  3. "Agregar fase de deployment" → progress.md (Implementation Checklist)
  4. "Comprar dominio .cl cuando cerremos la fase 2" → progress.md (## Backlog, NO Implementation Checklist)
  
  ¿Cuáles quieres registrar?
  [Enter = todas, numbers = selectivas, "n" = ninguna]
  ```
  - Si aparecen varias tareas de Backlog que el usuario ordenó ("en ese orden"), listarlas en ese orden y guardarlas en ese mismo orden en `## Backlog`.
- If user selects "n" → skip decision registration, but still run **Step 1.5** if a plan was detected.
- If user selects numbers → filter only those
- If user presses Enter → all
- If a plan was detected in the conversation, run **Step 1.5** before Step 2.
- Proceed to Step 2 with the selected decisions

**Caso B: `okk actualiza bitacora: [texto]`**
- Parse the decision text directly.
- Also scan the conversation for a plan (same detection as Caso A), even when the text is only a decision.
- If the text is a plan, contains plan sections, or an unsaved/referenced plan exists, continue with **Step 1.5** before classifying decisions.
- Otherwise, proceed to Step 2 with this single decision.

### Step 1.5: Detect and persist the plan

Run this step when the conversation contains a plan, a plan is referenced in `progress.md` but has no file, or Caso B includes plan text. If there is no plan, skip to Step 2.

1. **Detect the candidate plan** from the conversation:
   - structured sections (objetivo, decisiones, cambios, orden, verificación, riesgos, DoD);
   - explicit approval (“plan aprobado”, “sigamos con el plan”);
   - Plan Mode output;
   - a link in `progress.md` to a missing plan file.
2. **Find an existing plan** in `docs/planes/*.md` by title, objective or slug.
3. **Determine the target**:
   - If it exists, update that file (do not create a duplicate).
   - If it does not exist, propose `docs/planes/<slug>.md` and ask for confirmation.
   - Set the initial state: `aprobado` if the user approved it; otherwise `borrador`.
4. **Extract and complete the template**:
   - use the standard template from “Planes de implementación”;
   - fill known sections and leave `(pendiente)` where information is missing;
   - do not invent decisions to fill gaps.
5. **Apply the conflict rule**:
   - the latest explicit decision wins;
   - replace the contradicted content in the plan;
   - record the superseded decision in `## 8. Registro de cambios`;
   - if scope, phase or next step changed, update `progress.md`;
   - if the plan is obsolete, set `descartado` and record the reason.
6. **Show a summary and confirm** before writing:
   - plan path and state;
   - changes to apply;
   - replaced decisions;
   - `progress.md` changes.
7. After confirmation:
   1. create/update the plan file;
   2. link it from `progress.md` según corresponda:
      - **Plan para trabajo activo:** en `Next Immediate Step` o en el ítem relevante de `Implementation Checklist`.
      - **Plan perteneciente a un ítem del Backlog** (o plan que el usuario deja aparcado "para después"): enlázalo **solo** en la línea del ítem dentro de `## Backlog` (`- **B<n>.** … (plan [[slug]])`) —creando el ítem en `## Backlog` si aún no existe— y usa estado `diferido` (salvo que el usuario pida otro estado, pero recordando que un plan enlazado solo desde `## Backlog` igual queda excluido de plan activo). **Nunca** lo pongas en `Next Immediate Step` ni en `Implementation Checklist`;
   3. apply the remaining decisions (Step 2);
   4. do **not** add it to `history.md` until the phase is closed.

> [!important] Plan persistence
> Plans are created and updated only here. Do not write plans from `okk sigamos`, `okk status`, `okk sync` or the end-of-session routine.

### Step 2: Classify automatically

Analyze each decision and determine where it belongs — **each decision goes to ONE file only.**

> [!important] Single source of truth
> La tabla canónica de clasificación vive en `AGENTS.md` (sección "Mapa de enrutamiento"). Esta tabla del skill es un resumen operativo; si divergen, manda la de `AGENTS.md`.

| Decision type | Target file | Section |
|---------------|-------------|---------|
| Tech choice (language, framework, DB, library) | `AGENTS.md` | Stack |
| Architecture pattern (folder structure, layers) | `AGENTS.md` | Principios arquitectónicos |
| UI/visual standard | `AGENTS.md` | Stack (UI) |
| Role/permission model | `Proyecto {{PROJECT_NAME}}.md` | Actores |
| Data model change (new entity, field) | `Proyecto {{PROJECT_NAME}}.md` | Entidades |
| Business rule (what the product must do) | `Proyecto {{PROJECT_NAME}}.md` | Reglas de negocio |
| Coding rule (naming, error handling, testing) | `AGENTS.md` | Convenciones de código |
| Testing rule (framework, naming convention) | `AGENTS.md` | Testing Guidelines |
| Workflow rule (commit, branch, review) | `AGENTS.md` | Git |
| Plan created/approved | `docs/planes/<slug>.md` | Whole document |
| Implementation step/detail of a plan | active plan | Corresponding section |
| Decision that contradicts the plan | active plan + `## 8. Registro de cambios` | Affected section |
| Phase/scope change (para ahora / fase activa) | `progress.md` + plan state | Implementation Checklist |
| Tarea futura / "algún día" / para después / aplazada | `progress.md` | `## Backlog` (formato `- **B<n>.**`, nunca `- [ ]`) |
| Tarea promovida del backlog a trabajo actual | `progress.md` | Mover de `## Backlog` a `Implementation Checklist` (borrar origen) |
| Tarea activa aplazada al backlog | `progress.md` | Mover de `Implementation Checklist` a `## Backlog` (borrar origen) |
| Plan aparcado de un ítem del backlog | `docs/planes/<slug>.md` + enlace | `docs/planes` (estado `diferido`) y enlace `(plan [[slug]])` solo en `## Backlog` |
| Technical detail (endpoints, env vars, SQL/RLS) | `docs/` | Documento correspondiente |

> [!important] Single file per decision
> Each decision is stored in exactly ONE file. Tech decisions go to `AGENTS.md`, business rules to `Proyecto {{PROJECT_NAME}}.md`, scope activo y **Backlog** van a `progress.md` (cada tarea en **una sola** de sus dos listas: `Implementation Checklist` **o** `## Backlog`, nunca en ambas ni duplicada en `Proyecto` → `Roadmap`), and plan details to `docs/planes/<slug>.md`. A link from `progress.md` to the plan is a reference, not a duplicate. Never duplicate a decision across multiple files.

### Step 3: Check for duplicates and conflicts (Tipo B)

Before showing the summary, verify if each decision line **already exists** in the target file:
- Read the target file (including `docs/planes/*.md` when the decision belongs to a plan).
- Compare the proposed line text against every line in the file.
- If an exact match exists → mark as "already registered" (skip it).
- If the decision **contradicts** the plan → do not treat it as a duplicate:
  - apply the latest decision;
  - replace the contradicted content;
  - record the superseded decision in `## 8. Registro de cambios`;
  - update `progress.md` if scope/phase changed.

### Step 4: Show summary and confirm

```
📝 Plan detectado: [plan title]
→ Guardaré en: docs/planes/[slug].md
→ Estado: borrador|aprobado|en ejecución|implementado|descartado|diferido
→ Cambios: [resumen]
→ Decisiones reemplazadas: [lista o "ninguna"]
→ progress.md: [enlace/ajuste]

📝 Decisión capturada: [decision text]
→ Guardaré en: [file].md (sección "[section name]")

📝 Decisión ya registrada: [decision text]
→ Ya existe en [file].md — se omite.

¿Correcto?
1. Sí, guardar
2. No, descartar
```

If all decisions are already registered → inform and end:
```
✅ Todas las decisiones detectadas ya están registradas en los archivos.
```

### Step 5: Update files (immediately after approval)

1. If a plan was confirmed:
   - create/update `docs/planes/<slug>.md` first;
   - preserve the standard template;
   - record replaced decisions in `## 8. Registro de cambios`;
   - link the plan from `progress.md` según la regla de Step 1.5 (activo → `Next Immediate Step`/checklist; de Backlog → solo `(plan [[slug]])` en la línea de `## Backlog`, nunca en `Next Immediate Step`).
2. For each confirmed decision, **edit the target file immediately**:
   - read the file to find the target section;
   - if target is `## Backlog` (o mover entre Backlog y Checklist): aplicar exactamente las reglas de `## Backlog` (sección `## Backlog` sin número, comentario `<!-- okk-next-backlog-id: N -->`, viñetas `- **B<n>.**` sin casillas, IDs estables, eliminar placeholder `*(vacío…)*`, mover = borrar de la sección origen en la misma edición, respetar el orden pedido por el usuario);
   - for other targets, add the new line as a markdown list item (`* [new decision]`) under the appropriate section header;
   - if the section doesn't exist, create it following the file's existing format (para `## Backlog`, insertarla después de `## 2. Implementation Checklist`).
3. Do not add the plan to `history.md` until its phase is closed.

Show what was added:
```
✅ docs/planes/bodega-modulo-s2.md: estado "en ejecución"
✅ progress.md: enlace al plan en "Next Immediate Step"
✅ AGENTS.md: * PostgreSQL como base de datos
✅ AGENTS.md: * Validar inputs antes de procesar
```

> [!tip] Immediate update
> Decision capture via `okk actualiza bitacora` updates the `.md` files immediately after confirmation.
> No need to wait until the end of the session — the changes are saved right away.

### Example Interaction

**Caso A — `okk actualiza bitacora` sin texto:**
```
USUARIO: okk actualiza bitacora

AI: 🔍 Decisiones detectadas en la conversación (no registradas aún):
    
    1. "usaremos PostgreSQL en vez de SQL Server" → AGENTS.md (Stack)
    2. "el agente debe validar inputs" → AGENTS.md (Convenciones de código)
    3. "agregar fase QA" → progress.md (Implementation Checklist)
    
    ¿Cuáles quieres registrar?
    [Enter = todas, numbers = selectivas, "n" = ninguna]

USUARIO: 1,2

AI: ✅ AGENTS.md: * PostgreSQL como base de datos
    ✅ AGENTS.md: * Validar inputs antes de procesar
```

**Caso B — `okk actualiza bitacora` con texto:**
```
USUARIO: okk actualiza bitacora: usaremos PostgreSQL en vez de SQL Server

AI: 📝 Decisión capturada: PostgreSQL como base de datos
    → Guardaré en: AGENTS.md (sección "Stack")
    
    ¿Correcto?
    1. Sí, guardar
    2. No, descartar

USUARIO: 1

AI: ✅ AGENTS.md: * PostgreSQL como base de datos

USUARIO: okk actualiza bitacora: el agente debe siempre validar inputs antes de procesar

AI: 📝 Decisión capturada: Validar inputs antes de procesar
    → Guardaré en: AGENTS.md (sección "Convenciones de código")
    
    ¿Correcto?
    1. Sí, guardar
    2. No, descartar

USUARIO: 1

AI: ✅ AGENTS.md: * Validar inputs antes de procesar
```

**Caso C — plan solo en la conversación:**
```
USUARIO: okk actualiza bitacora

AI: 📝 Plan detectado: "Bodega como módulo instalable"
    → No existe en docs/planes/.
    → Guardaré en: docs/planes/bodega-como-modulo-instalable.md
    → Estado: aprobado
    → Cambios: crear el plan, enlazarlo desde progress.md y registrar la decisión vigente.

    ¿Correcto?
    1. Sí, guardar
    2. No, descartar

USUARIO: 1

AI: ✅ docs/planes/bodega-como-modulo-instalable.md creado
    ✅ progress.md: plan enlazado en "Next Immediate Step"
```

**Caso D — decisión posterior que contradice el plan:**
```
USUARIO: okk actualiza bitacora: el plan usará E2E opt-in en vez de instalar Bodega por defecto

AI: 📝 Plan detectado: docs/planes/bodega-como-modulo-instalable.md
    → Decisión reemplazada: "instalar Bodega por defecto en E2E"
    → Nueva decisión: "E2E opt-in con -WithBodega"
    → Registro: se conservará en "Registro de cambios"
    → progress.md: se actualizará el siguiente paso

    ¿Correcto?
    1. Sí, guardar
    2. No, descartar
```
