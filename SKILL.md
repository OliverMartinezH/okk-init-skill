---
name: okk-init
description: Sistema de gobernanza para proyectos con Obsidian wiki-links y protocolo KISS. Usar cuando el usuario escriba "okk init", "okk chat", "okk plan", "okk sigamos" (o "seguimos", "go", "gogogo!"), "okk sync", "okk status", "okk commit", "okk push" o "okk fin". También persiste y actualiza planes de implementación en docs/planes/ desde "okk actualiza bitacora" (o "okk log"). Acepta cadenas con "+", por ejemplo "okk log + commit + gogogo!". En "okk chat", el texto que sigue a la orden (o "okk chat primero <idea>") agrega o mueve esa idea como primer requerimiento.
---

# Okk_Init — Project Governance Skill

**Triggers:** `okk init`, `okk chat`, `okk plan`, `okk sigamos` (`okk seguimos`, `okk go`, `okk gogogo!`), `okk actualiza bitacora` (`okk log`), `okk sync`, `okk status`, `okk commit`, `okk push`, `okk fin`
**Description:** Generates a governance system for any project with Obsidian wiki-links and a KISS workflow protocol.
**Planes:** se guardan y actualizan **solo** desde `okk actualiza bitacora`, en `docs/planes/<slug>.md`. `okk plan` solo genera el borrador en la conversación y no lo persiste.

---

### Parsing de comandos y normalización

Toda entrada `okk <comando>` se normaliza antes de ejecutar:

1. **Trim y colapsado de espacios:** se eliminan espacios iniciales/finales y se colapsan espacios múltiples.
2. **Case-insensitive:** los comandos y alias se comparan sin distinguir mayúsculas/minúsculas.
3. **Signos finales opcionales:** se ignoran signos como `!`, `.`, `?` al final del último tramo (ej. `gogogo!` → `gogogo`).
4. **Cadenas compuestas:** se aceptan varias órdenes separadas por `+`, `,`, `;`, `->`, `→`, `y`, `y después`, `después` o `luego`. Cada tramo puede repetir `okk` o omitirlo. Los espacios alrededor de `+` son opcionales.
   - Ejemplos válidos: `okk log + push`, `okk log+push`, `okk actualiza bitacora y después okk push`, `okk bitacora -> push`, `okk status + sync`.
5. **Alias normalizados:**
   - `log`, `reg`, `bit`, `bitacora`, `bitácora`, `actualiza bitacora`, `bitacora++` → `actualiza bitacora`
   - `seguimos`, `go`, `gogogo`, `gogogo!` → `sigamos`
   - `estado` → `status`
   - `sincronizar` → `sync`
   - El resto conserva su nombre: `init`, `chat`, `plan`, `commit`, `push`, `fin`.
6. **Ayuda integrada:** `okk --help`, `okk -h` o `okk ?` muestran la lista de comandos, alias y ejemplos de cadenas compuestas.
7. **Validación temprana:** si se escribe un comando desconocido (`okk foo`), responder con sugerencias: `"¿quisiste decir okk plan?"` o `"Comando no reconocido: foo"`.
8. **Resumen antes de ejecutar:** al activar una cadena, mostrar resumen compacto: `Cadena detectada: 1) actualiza bitacora 2) push`.
9. **Ejecución ordenada:** se ejecutan en orden. Si una falla o el usuario cancela una confirmación, se detiene la cadena y se reporta el estado; no se ejecutan las siguientes.

### Cadenas de órdenes y alias

Se aceptan varias órdenes okk en un mismo mensaje, separadas por `+`, `,`, `;`, `->`, `→`, `y`, `y después`, `después` o `luego`; cada tramo puede repetir `okk` o omitirlo. Los espacios alrededor de `+` son opcionales y se ignoran signos finales como `!`. Ejemplos válidos: `okk log + push`, `okk log + commit`, `okk log + commit + gogogo!`, `okk log+push`, `okk actualiza bitacora y después okk push`, `okk bitacora -> push`, `okk status + sync`.

* **Alias normalizados** (case-insensitive): `log` (recomendado), `reg`, `bit`, `bitacora`, `bitácora`, `actualiza bitacora` y `bitacora++` → `actualiza bitacora`; `seguimos`, `go` y `gogogo`/`gogogo!` → `sigamos`; `estado` → `status`; `sincronizar` → `sync`. El resto de órdenes conserva su nombre (`init`, `chat`, `plan`, `commit`, `push`, `fin`). Se recomienda `okk log + push` o `okk log + commit + gogogo!` por ser cortos y claros; `bitacora++` se acepta pero es más críptico.
* Al activar una cadena, mostrar un resumen compacto antes de ejecutar: `Cadena detectada: 1) actualiza bitacora 2) push`.
* Ejecutar las órdenes en orden. Si una orden falla o el usuario cancela una confirmación, detener la cadena y reportar el estado; no ejecutar las siguientes.
* Mantener las confirmaciones propias de cada orden (por ejemplo, qué commitear/mensaje en `push`), pero no pedir una confirmación adicional solo por venir encadenada.

---

## Instructions for the AI

When the user activates this skill, you must:

### Step 0: Detect if project already exists

Before asking questions, check if governance files exist in the current directory:

1. Search for `Proyecto *.md` in the current directory
2. Search for `AGENTS.md`, `progress.md`, `history.md`

#### If files do NOT exist → Ask:

> [!note] New project
> No governance files found in this directory.

| Option | Description |
|--------|-------------|
| **Ask all** | I'll ask the configuration questions (7 u 8 según el stack) |
| **Use context** | Generate files based on what we've discussed |

**If "Ask all":**
→ Go to Step 1 (preguntas de configuración; la pregunta 8 se formula solo si el stack es compatible con mutation testing)

**If "Use context":**

> [!warning] Privacy notice
> This mode reads the current conversation to extract project decisions only (project name, stack, database, testing, UI, auth). No sensitive data (API keys, passwords, tokens, personal information) should be extracted or stored. If the conversation contains sensitive information, ask the user to confirm before proceeding.

1. Read the current conversation **focusing only on project decisions**
2. Extract decisions made (project name, stack, database, testing, UI, auth)
3. Show summary to user:

> [!tip] Captured decisions
> Here's what I identified from our conversation:
> - **Project:** [name]
> - **Stack:** [technology]
> - **Database:** [database]
> - **Testing:** [framework]
> - **UI:** [framework]
> - **Auth:** [strategy]
> - **Mutation rule (no-regresión):** [yes/no — solo si el stack es compatible: JS/TS, .NET, Java]

4. Ask: "Is this correct? Anything missing?"
5. If data is missing → ask only those questions
6. Generate the governance files
7. Go to **Session Protocol**

#### If files PARTIALLY exist (e.g., an `AGENTS.md` with real project rules exists, but `progress.md` / `history.md` / `Proyecto *.md` do not) → Warn + Ask:

> [!warning] Partial governance detected
> Found an existing `AGENTS.md` (or some governance files) but not all of them. Regenerating would overwrite its current content.

| Option | Description |
|--------|-------------|
| **Adapt** | Keep the existing file(s) intact, add only the missing okk structure (wiki-links header, Git/auto-commit section, Mapa de enrutamiento) and generate the missing files based on the existing rules/context |
| **Overwrite** | Replace everything with the skill templates (requires explicit user confirmation; state clearly what will be lost) |
| **Keep untouched** | Only create the missing governance files (`Proyecto *.md`, `progress.md`, `history.md`) from context/questions; do NOT modify the existing `AGENTS.md` |

**If "Adapt" or "Use context" applies:**

1. Read the existing `AGENTS.md` (and any other present file) to extract project decisions (name, stack, database, testing, UI, auth)
2. Show the captured-decisions summary (see "Use context" below) and ask: "Is this correct? Anything missing?"
3. Generate only the missing files
4. For the existing `AGENTS.md`: add ONLY what okk needs that is absent — wiki-links header block, Git section (auto-commit), Mapa de enrutamiento section — preserving every existing rule verbatim
5. Go to **Session Protocol**

**Never overwrite an existing file without explicit user approval of that specific action.**

#### If files DO exist → Validate duplicates (Tipo B) + Continue:

1. Read each governance file (`AGENTS.md`, `Proyecto`, `progress.md`, `history.md`, `docs/planes/*.md`) and check for duplicate lines within the same file (Tipo B)
2. For each file, compare each line (markdown list items `* ...`, `- [ ] ...`) against all others
3. If duplicates found:
   ```
   ⚠️ Duplicados encontrados (Tipo B):
   
   AGENTS.md:
   - "* **Runtime:** .NET 10 + C# 14" (líneas 3, 17)
   
   Proyecto Meliterra.md:
   - (sin duplicados)
   
   ¿Quieres limpiarlos?
   1. Sí, eliminar duplicados
   2. No, dejarlos
   ```
   - If yes → remove duplicate lines (keep only the first occurrence of each)
4. Read `progress.md` → current phase and next step
5. Read `AGENTS.md` → rules and decisions + stack técnico
6. Read `docs/planes/*.md` (si existe) → plan activo, estado y siguiente paso
7. Show summary of current state (incluye plan activo si hay)
8. Ask: "What do you want to do now?"
9. Go to **Session Protocol**

> [!tip] Planes no persistidos
> Si `progress.md` referencia un plan que no existe en `docs/planes/`, avisar que debe persistirse con `okk actualiza bitacora` antes de continuar.

---

### Step 1: Collect data (preguntas de configuración)

Ask these questions **one by one** or **in groups** (max 3 per message to avoid overwhelm):

| # | Question | Variable | Default |
|---|----------|----------|---------|
| 1 | What's the project name? (Enter for folder name) | `{{PROJECT_NAME}}` | *(current folder name)* |
| 2 | What tech stack? (Enter for default) | `{{STACK}}` | .NET 10 + C# 14 |
| 3 | What database? (Enter for default) | `{{DATABASE}}` | SQL Server 2022 |
| 4 | What testing framework? (Enter for default) | `{{TEST_FRAMEWORK}}` | xUnit + Moq |
| 5 | What UI framework? (Enter for default) | `{{UI_FRAMEWORK}}` | Tailwind CDN |
| 6 | What auth strategy? (Enter for default) | `{{AUTH_STRATEGY}}` | Cookie Authentication |
| 7 | Auto-commit at end of session? (Enter for default) | `{{AUTO_COMMIT}}` | Yes |
| 8 | Add the Mutation Testing "no-regression" rule to `AGENTS.md` (Testing Guidelines)? **(solo se formula si el stack de la pregunta 2 es compatible con mutation testing: JavaScript/TypeScript, .NET, Java — ver nota de `{{MUTATION_RULE}}`)** | `{{MUTATION_RULE}}` | No |

If user presses Enter without typing, use the default value.

> [!tip] Pregunta 8 condicional al stack
> La pregunta 8 **no siempre se formula**. Solo se hace si el stack (pregunta 2) o el framework de testing (pregunta 4) indica un ecosistema con mutation testing maduro: **JavaScript/TypeScript** (StrykerJS), **.NET** (Stryker.NET, incluye el default del skill) o **Java** (PIT). En cualquier otro stack (Python, Ruby, PHP, Go, Rust, etc.) **no se pregunta** y se usa el valor por defecto (No → línea vacía).

> [!tip] Folder name default
> For question 1, if the user presses Enter, detect the current working directory name and use it as the project name. This avoids requiring manual input when the folder is already named correctly.

> [!tip] Session preferences
> Question 7 configures whether the agent will ask to commit changes at the end of each session (after updating governance files). This setting is stored in `AGENTS.md` and can be changed later.

---

### Step 2: Generate the governance files

Generate the following files in the current working directory:

---

#### File 1: `Proyecto {{PROJECT_NAME}}.md`

```markdown
# Proyecto {{PROJECT_NAME}}

> **Reglas de desarrollo:** Ver [[AGENTS]]
> **Estado actual:** Ver [[progress]]
> **Historial de decisiones:** Ver [[history]]

---

## Visión

*Resumen de una línea del producto.*

## Objetivo del producto

*Qué problema resuelve y para quién.*

## Actores

*Roles de usuario y qué puede hacer cada uno.*

## Reglas de negocio

*Reglas que definen el comportamiento del producto (qué debe hacer), no cómo se desarrolla.*

## Restricciones

*Límites funcionales (qué no se hace).*

## Módulos

*Secciones/áreas de la aplicación.*

## Roadmap

1. ...
```

---

#### File 2: `AGENTS.md`

```markdown
# AGENTS.md — Reglas para el agente en {{PROJECT_NAME}}

> **Contexto funcional:** Ver [[Proyecto {{PROJECT_NAME}}]]
> **Estado actual:** Ver [[progress]]
> **Historial de decisiones:** Ver [[history]]

---

## 1. Contexto del proyecto

*Qué es el proyecto y en qué carpetas vive cada parte. El detalle funcional está en [[Proyecto {{PROJECT_NAME}}]]; este archivo define cómo se trabaja el código.*

## 2. Principios arquitectónicos

* **Simplicity First (KISS):** Avoid over-engineering. Keep things simple and maintainable.
* **Error Handling:** Use a Result Pattern or similar (no exceptions for business validations).
* **Testing:** Every new feature MUST have unit tests before completion.

## 3. Stack

* **Runtime:** {{STACK}}
* **Database:** {{DATABASE}}
* **ORM/Data Access:** Code-First with migrations
* **Authentication:** {{AUTH_STRATEGY}}
* **Testing:** {{TEST_FRAMEWORK}}
* **UI:** {{UI_FRAMEWORK}}

## 4. Reglas obligatorias

*Reglas de desarrollo innegociables (seguridad, autorización, filtrado en backend).*

## 5. Testing Guidelines

* Framework: **{{TEST_FRAMEWORK}}**
* Method naming: `[Method]_[Scenario]_[ExpectedResult]`
* All new code MUST have unit tests before completion.
{{MUTATION_RULE}}

## 6. Convenciones de código

*Nombres, idioma, errores, estructura de capas.*

## 7. Git

| Setting | Value |
|---------|-------|
| Auto-commit on session end | {{AUTO_COMMIT}} |
| Pull before commit | Yes |

## 8. Reglas de modificación del proyecto

*Contexto funcional → [[Proyecto {{PROJECT_NAME}}]]; estado → [[progress]]; historial de decisiones → [[history]]. Los archivos de gobernanza solo se actualizan después de la aprobación del usuario.*

* **Planes:** el detalle de implementación vive en `docs/planes/<slug>.md`, se guarda/actualiza con `okk actualiza bitacora` y se enlaza desde [[progress]]. La última decisión explícita manda sobre el plan.*
```

> [!note] `{{MUTATION_RULE}}`
> La pregunta 8 (y por tanto la sustitución de `{{MUTATION_RULE}}`) **solo se aplica si el stack es compatible** con mutation testing: **JavaScript/TypeScript** (StrykerJS), **.NET** (Stryker.NET, incluye el default del skill) o **Java** (PIT). En otros stacks no se pregunta y el valor queda por defecto.
>
> Cuando la pregunta 8 = **Sí**, sustituir `{{MUTATION_RULE}}` por la siguiente línea en `## 5. Testing Guidelines`:
> `* **Regla de no-regresión de efectividad de tests (Mutation Testing):** el código nuevo no debe reducir deliberadamente la efectividad de los tests, especialmente en Game Engine, Learning Engine, Progression, Mastery, Validation y Persistence (fuente: insumo de Mutation Testing). Si una modificación reduce el mutation score: (1) revisar los mutantes nuevos, (2) determinar si revelan una debilidad real, (3) mejorar los tests cuando corresponda, (4) documentar excepciones justificadas. No se escriben tests artificiales para "matar" mutantes equivalentes.`
>
> Cuando la pregunta 8 = **No** (default, o stack no compatible), sustituir `{{MUTATION_RULE}}` por una línea vacía.

---

#### File 3: `progress.md`

```markdown
# {{PROJECT_NAME}} — Progress Log

> **History:** Ver [[history]]
> **Rules:** Ver [[AGENTS]]
> **Project map:** Ver [[Proyecto {{PROJECT_NAME}}]]

---

## 1. Project Status

* **Project:** {{PROJECT_NAME}} ({{STACK}})
* **Current Phase:** Pending start
* **Last milestone:** None

---

## 2. Implementation Checklist

### Phase 0: Testing Infrastructure
- [ ] **0.1.** Create test project with {{TEST_FRAMEWORK}}
- [ ] **0.2.** Unit tests for Result pattern
- [ ] **0.3.** Integration tests for data access

### Phase 1: Core
- [ ] **1.1.** Create Result pattern class
- [ ] **1.2.** Create base entities
- [ ] **1.3.** Set up project structure

### Phase 2: Data Access
- [ ] **2.1.** Create database context
- [ ] **2.2.** Configure entity mappings
- [ ] **2.3.** Implement repositories

### Phase 3: Business Logic
- [ ] **3.1.** Create use cases / services
- [ ] **3.2.** Implement business rules
- [ ] **3.3.** Add validation

### Phase 4: Presentation
- [ ] **4.1.** Create controllers/views
- [ ] **4.2.** Wire up dependency injection
- [ ] **4.3.** Add routing

### Phase 5: Testing & Deployment
- [ ] **5.1.** Write unit tests for all layers
- [ ] **5.2.** Ensure all tests pass
- [ ] **5.3.** Deploy

---

## 3. Recent Iterations

* Pending first iteration.

---

## 4. Next Immediate Step

> [!tip] First step
> Start with **Phase 0: Testing Infrastructure**.
> Create the test project and validate the Result pattern.
```

---

#### File 4: `history.md`

```markdown
# {{PROJECT_NAME}} — Completed Phases History

> **Current status:** Ver [[progress]]
> **Rules:** Ver [[AGENTS]]

---

> [!note] Accumulative file
> This file records all completed phases with date and time.
> It is automatically updated when a phase is completed in [[progress]].

---

*No phases completed yet.*
```

---

### Step 3: Confirm

Show summary of generated files:

```
{{PROJECT_NAME}}/
├── Proyecto {{PROJECT_NAME}}.md
├── AGENTS.md
├── progress.md
└── history.md
```

> [!note] README.md
> El `README.md` (documentación pública del repo: qué es, cómo levantarlo, cómo probarlo) no lo genera el skill; se mantiene/sincroniza manualmente como puerta de entrada del proyecto.

> [!note] Planes
> `docs/planes/` no es obligatorio en `okk init`. Se crea cuando el primer plan se guarda con `okk actualiza bitacora`.

> [!note] Optional: MCP configuration
> If you need MCP servers (e.g., for documentation or external tools), you can configure them manually in `opencode.json`. Example:
> ```json
> {
>   "$schema": "https://opencode.ai/config.json",
>   "mcp": {
>     "server-name": {
>       "type": "remote",
>       "url": "https://example.com/api/mcp",
>       "enabled": true
>     }
>   }
> }
> ```
> Never auto-create MCP configurations without explicit user request.

Ask if they want to open Obsidian to verify the links.

---

## Planes de implementación

Los planes son documentos de ejecución detallada. **No reemplazan** a `progress.md` ni a `history.md`.

### Ubicación y formato

- Ruta por defecto: `docs/planes/<slug>.md` (fallback: `planes/<slug>.md`).
- `slug`: título en minúsculas, sin acentos, con `-` en lugar de espacios/símbolos; se puede corregir antes de guardar.
- **Formato con frontmatter YAML:** cada plan debe comenzar con un bloque de metadatos:

```yaml
---
estado: borrador|aprobado|en ejecución|implementado|descartado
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

> **Estado:** borrador|aprobado|en ejecución|implementado|descartado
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

1. Plan enlazado en el “Next Immediate Step” de `progress.md`.
2. Plan con estado `aprobado` o `en ejecución`.
3. El plan modificado más recientemente que no esté `implementado` ni `descartado`.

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

## Session Protocol (KISS — Auto-advance)

The session protocol advances automatically through tasks. Only stop to ask the user when:
- A task is ambiguous (not defined in `AGENTS.md`, `Proyecto {{PROJECT_NAME}}.md`, `progress.md` or the active plan)
- All tasks in `progress.md` are completed
- The user interjects with a message

### At the START of each session:
1. Read `progress.md` → current phase and next step
2. Read `AGENTS.md` → rules, decisions and stack
3. Read `Proyecto {{PROJECT_NAME}}.md` → functional context
4. Read the active plan from `docs/planes/*.md` (see “Selección del plan activo”)
5. Use MCP Context7 if you need documentation

> [!tip] Plan activo
> Si hay plan activo, mostrarlo en el resumen junto con su estado y el siguiente paso incompleto. Si `progress.md` referencia un plan sin archivo, detenerse y pedir `okk actualiza bitacora`.

### Auto-advance loop:
For each incomplete task in `progress.md` (from current phase onward):
1. If there is an active plan, read it fully and follow its order/decisions before improvising.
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

> [!warning] Golden rule
> Files are **only updated AFTER user approval**.
> Never update files without explicit approval.
> **Excepción — cierre de fase al verificar:** al completar y verificar una tarea/fase, el `progress.md` y `history.md` se actualizan **automáticamente sin pedir confirmación** (registro de hechos verificados, aprobación implícita). La aprobación explícita es obligatoria solo para: modificar reglas/decisiones de gobernanza (AGENTS.md, Proyecto *.md), cambios de alcance (progress.md), **crear/actualizar planes** y commits. Los planes solo se escriben desde `okk actualiza bitacora`; `okk plan` solo genera el borrador.

---

## Trigger: "okk chat"

Si el usuario escribe "okk chat", entra en **modo requerimientos**:

1. Verificar que existen los archivos de gobernanza; si no, sugerir `okk init`.
2. **No** crear planes, escribir archivos, proponer implementación ni commits. **Excepción única:** si surge una duda que requiere decisión del cliente, agrégala o actualízala en `docs/dudas-cliente.md` (no tocar ningún otro archivo). Cada duda debe incluir pantalla/fecha/estado, duda concreta, comportamiento actual, **ayuda para decidir** (datos reales del sistema, opciones con ejemplos, impacto/ventajas/desventajas y recomendación técnica sugerida) y respuesta del cliente cuando exista; las resueltas no se borran.
3. Conversar y acumular requerimientos; mostrar en cada respuesta una lista numerada **"Requerimientos en curso"**.
4. Preguntar solo cuando haya ambigüedad y marcar supuestos.
5. No salir del modo hasta `okk plan`, `okk fin` u otra orden okk.
6. Cuando no queden dudas, sugerir: "¿Listo para `okk plan`?".
7. **Primer item:** si el usuario escribe `okk chat <idea>` (por ejemplo `okk chat agregar combo provincia`), agregar `<idea>` de inmediato como **primer item** de "Requerimientos en curso" y mostrar la lista actualizada; si la idea ya estaba en la lista, moverla al primer lugar. Si escribe `okk chat primero <idea>` o pide "mover <idea> al primer item", reordenar la lista colocando esa idea primera.

> [!note] Dudas del cliente
> Antes de cerrar cualquier respuesta de `okk chat`, `okk plan` o `okk actualiza bitacora`, revisa si apareció una duda para el cliente que no esté en `docs/dudas-cliente.md`; si corresponde, regístrala ahí con ayuda para decidir y no la pierdas. No dupliques dudas ya registradas: actualiza su estado o respuesta.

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
4. Load governance context: read `progress.md`, `AGENTS.md`, `Proyecto {{PROJECT_NAME}}.md` and the active plan (`docs/planes/*.md`).
5. Show summary of current state, including the active plan, its status and its next incomplete step.
6. If `progress.md` references a plan that does not exist in `docs/planes/`, **stop** and ask the user to run `okk actualiza bitacora` before continuing.
7. Identify the next incomplete task from the active plan; if there is no plan, use `progress.md`.
8. **Auto-advance**: Start working on that task immediately (follow the **Auto-advance loop** in Session Protocol)
   - Do NOT ask "What do you want to do now?"
   - Only stop for ambiguity, completion, or user interruption

---

## Trigger: "okk plan"

Si el usuario escribe "okk plan" (con o sin texto):

1. Verificar gobernanza; si no existe, sugerir `okk init`.
2. Tomar la lista de "Requerimientos en curso" o el alcance indicado (`okk plan: solo Bodega`).
3. Generar el plan con el template estándar (objetivo, decisiones, cambios por área, orden, verificación, riesgos, DoD y registro de cambios).
4. Mostrarlo en la conversación y pedir confirmación.
5. **No persistir**: no escribir en `docs/planes/`, no tocar `progress.md` ni `history.md`. La persistencia es exclusiva de `okk actualiza bitacora`.
6. Si el agente activo es el Plan de OpenCode, el borrador puede escribirse en `C:\Users\olive\.opencode\plan`; en implementación, se mantiene en la conversación hasta que `okk actualiza bitacora` lo guarde.

---

## Trigger: "okk actualiza bitacora"

If the user types "okk actualiza bitacora" (with or without text):

### Flow

1. Verify governance files exist
2. If they do NOT exist → inform and suggest `okk init`
3. If they DO exist → proceed:

### Step 1: Parse input

**Caso A: `okk actualiza bitacora` (sin texto)**
- Scan the full conversation history looking for decisions: tech choices, architecture, coding rules, workflow changes, phase/scope changes **and plans** (including a plan that exists only in the conversation).
- Compare against content already present in governance files (`AGENTS.md`, `Proyecto {{PROJECT_NAME}}.md`, `progress.md`, `docs/planes/*.md`).
- Show only decisions NOT yet registered:
  ```
  🔍 Decisiones detectadas en la conversación (no registradas aún):
  
  1. "Usaremos PostgreSQL en vez de SQL Server" → AGENTS.md (Stack)
  2. "El agente debe validar inputs antes de procesar" → AGENTS.md (Convenciones de código)
  3. "Agregar fase de deployment" → progress.md (Implementation Checklist)
  
  ¿Cuáles quieres registrar?
  [Enter = todas, numbers = selectivas, "n" = ninguna]
  ```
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
   2. link it from `progress.md` (“Next Immediate Step” or the relevant checklist item);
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
| Phase/scope change | `progress.md` + plan state | Implementation Checklist |
| Technical detail (endpoints, env vars, SQL/RLS) | `docs/` | Documento correspondiente |

> [!important] Single file per decision
> Each decision is stored in exactly ONE file. Tech decisions go to `AGENTS.md`, business rules to `Proyecto {{PROJECT_NAME}}.md`, scope goes to `progress.md`, and plan details to `docs/planes/<slug>.md`. A link from `progress.md` to the plan is a reference, not a duplicate. Never duplicate a decision across multiple files.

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
→ Estado: borrador|aprobado|en ejecución|implementado|descartado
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
   - link the plan from `progress.md` (“Next Immediate Step” or checklist).
2. For each confirmed decision, **edit the target file immediately**:
   - read the file to find the target section;
   - add the new line as a markdown list item (`* [new decision]`) under the appropriate section header;
   - if the section doesn't exist, create it following the file's existing format.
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

---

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

- Include `docs/planes/*.md` in the audit.
- If a plan step describes something that does not exist in code → report it as **Not built** (do not delete).
- If the code related to a plan was removed → report it as **Removed** (do not delete).
- `okk sync` never creates or updates plan files; it only reports. To persist a plan change, direct the user to `okk actualiza bitacora`.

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

1. For each `.md` file, compare every markdown list item (`* ...`, `- [ ] ...`, `- [x] ...`) against all others in the same file
2. If duplicates found, show:
   ```
   ⚠️ Duplicados encontrados (Tipo B):
   
   AGENTS.md:
   - "* **Runtime:** .NET 10 + C# 14" (líneas 3, 17)
   
   ¿Quieres limpiarlos antes del sync?
   1. Sí, eliminar duplicados
   2. No, continuar sync
   ```
3. If yes → remove duplicates (keep first occurrence)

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

Progreso: ████████░░░░░░░░░░░░ 40% (10/25)
Fase actual: 2 - Business Logic
Última sesión: 16/07/2026 - Phase 1 completed
Próximo paso: 2.1 Create domain entities
Plan activo: Bodega como módulo instalable — en ejecución
Siguiente paso del plan: Crear db/install.sql
```

### What to show

| Field | Source |
|-------|--------|
| Progress bar | `progress.md` (count checked/unchecked) |
| Current phase | `progress.md` (current phase section) |
| Last session | `history.md` (most recent entry) |
| Next step | `progress.md` (first unchecked task) |
| Active plan | `docs/planes/*.md` (selection rules) |
| Plan status | Plan state line or front matter |
| Next plan step | First unchecked step in the active plan |

> [!warning] Plan sin archivo
> Si `progress.md` enlaza un plan que no existe en `docs/planes/`, mostrar `⚠️ plan referenciado sin archivo` y pedir `okk actualiza bitacora`.

---

## Trigger: "okk commit"

Si el usuario escribe "okk commit":

1. Verificar gobernanza; si no existe, sugerir `okk init`.
2. `git status`, clasificar governance/código y revisar `.gitignore`.
3. Detección de secretos (mismas reglas que `okk push`).
4. Mostrar resumen y preguntar qué commitear: governance, código, ambos o no.
5. Pedir mensaje o sugerirlo.
6. `git add` solo archivos específicos; nunca `git add .`.
7. `git commit`.
8. **No** hacer `git fetch`, no verificar el remoto ni ejecutar `git push`; recordar que el push queda pendiente con `okk push`.

---

## Trigger: "okk push"

If the user types "okk push":

1. Verify governance files exist
2. If they do NOT exist → inform and suggest `okk init`
3. If they DO exist → proceed with commit flow:

### Commit Flow

1. **`git fetch origin`** (silently update remote refs)
2. **Check if behind remote:**
   - Run `git rev-list --count master..origin/master` to get behind count
   - If **behind > 0** → Show warning:
     ```
     ⚠️ Estás [N] commits behind origin/master
     ¿Quieres hacer pull antes de commitear?
     1. Sí, hacer pull
     2. No, continuar sin pull
     ```
     - If user selects **Sí** → Run `git pull`
       - If **conflict** → STOP and warn:
         ```
         ❌ Hay conflictos de merge.
         Resuélvelos manualmente con 'git pull' y luego vuelve a ejecutar 'okk push'.
         ```
       - If **success** → Continue to step 3
     - If user selects **No** → Continue to step 3
   - If **behind = 0** → Continue silently to step 3
3. Run `git status` and capture output
4. **Check `.gitignore` exists and review its contents**
5. Classify modified files:
   - **Governance:** `progress.md`, `AGENTS.md`, `history.md`, `Proyecto *.md`, `docs/planes/*.md`
   - **Code:** All other files (src/, tests/, etc.)
6. **Secret detection — scan for sensitive files:**

> [!warning] Security: Secret detection
> Before staging files, check if any match these patterns:
> - `.env*`, `.env.local`, `.env.production`
> - `*.key`, `*.pem`, `*.p12`, `*.jks`, `*.keystore`
> - `credentials.*`, `secrets.*`, `*secret*`
> - `appsettings.*.json` (if contains connection strings)
> - `docker-compose*.yml` (if contains passwords)
> - Any file matching: `password`, `token`, `api_key`, `secret`
>
> **If any match:** Show a WARNING to the user and ask for explicit confirmation before staging.

7. Show summary:

```
📝 Governance (3 archivos):
- progress.md (modificado)
- AGENTS.md (modificado)
- history.md (modificado)

💻 Código (5 archivos):
- src/Services/PaymentService.cs (nuevo)
- src/Controllers/WebhookController.cs (modificado)
- tests/PaymentTests.cs (nuevo)

⚠️ Sensitive files detected (0):
- (none)
```

8. Ask: **¿Qué quieres commitear?**

| Option | Description |
|--------|-------------|
| **1. Governance** | Only MD files |
| **2. Código** | Only source files |
| **3. Ambos** | Governance + code |
| **4. No** | Cancel |

9. If user selects 1, 2, or 3 → ask: **¿Mensaje de commit?**
   - Option A: User types custom message
   - Option B: Press Enter for auto-suggested message based on modified files

10. Execute **with specific files only**:
    - `git add <list-of-specific-files>`
    - `git commit -m "[message]"`

> [!danger] Never use `git add .`
> Always stage files explicitly by name. Never use `git add .` or `git add -A` to avoid committing secrets, build artifacts, or unintended files.

11. Show result: `✅ Commit realizado: [hash]`

### Push Flow

12. Check if remote `origin` is configured:
    - Run `git remote get-url origin`
    - **If remote does NOT exist** → Ask: "No hay remote configurado. ¿Quieres crear el repo en GitHub?"
      - **Sí** → Check if `gh` is installed (`gh --version`)
        - If `gh` installed → Execute: `gh repo create {{PROJECT_NAME}} --private --source=. --remote=origin --push`
        - If `gh` NOT installed → Warn: "Necesitas instalar GitHub CLI o configurar el remote manualmente:\n`git remote add origin <URL>`"
      - **No** → End (local commit saved)
    - **If remote EXISTS** → Ask: "¿Quieres push a origin?"
      - **Sí** → Execute `git push`
      - **No** → End

### Auto-Suggested Messages

| Scenario | Message |
|----------|---------|
| Only governance | `docs: update governance files` |
| Only code | `feat: [based on files modified]` |
| Both | `feat: [code summary] + docs: governance update` |
| Custom | User provides the message |

### Example Interaction

```
USUARIO: okk push

AI: 📝 Governance (2 archivos):
    - progress.md (modificado)
    - AGENTS.md (modificado)

    💻 Código (3 archivos):
    - src/Services/PaymentService.cs (nuevo)
    - src/Controllers/WebhookController.cs (modificado)
    - tests/PaymentTests.cs (nuevo)

    ¿Qué quieres commitear?
    1. Governance
    2. Código
    3. Ambos
    4. No

USUARIO: 3

AI: ¿Mensaje de commit? (o Enter para sugerencia automática)

USUARIO: [Enter]

AI: git add src/Services/PaymentService.cs src/Controllers/WebhookController.cs tests/PaymentTests.cs progress.md AGENTS.md history.md
    git commit -m "feat: payment service + governance update"
    ✅ Commit realizado: abc1234

    ¿Quieres push a origin?
    1. Sí, hacer push
    2. No, solo commit local

USUARIO: 1

AI: git push
    ✅ Push realizado a origin/master
```

---

## Trigger: "okk fin"

If the user types "okk fin":

1. Verify governance files exist; if they do NOT exist → inform and suggest `okk init`.
2. Run the `okk actualiza bitacora` flow (Caso A) before closing:
   - detect unsaved plans and decisions;
   - persist plans in `docs/planes/<slug>.md`;
   - apply “la última decisión manda”;
   - link the plan from `progress.md`.
   - This is the only step that writes plans; do not write them separately.
3. If `progress.md` has incomplete tasks:
   - report how many remain;
   - do **not** mark them as completed;
   - ask for confirmation before closing anyway.
4. If the phase is complete:
   - add the closure entry to `history.md`;
   - the plan state (`implementado`/`descartado`) is updated by the flow in step 2.
5. Auto-commit check → read `AGENTS.md` section 7 (Git):
   - If `Auto-commit on session end` = **Yes** → ask: "¿Quieres ejecutar `okk push`?"
     - **Sí** → execute the `okk push` flow
     - **No** → end session
   - If `Auto-commit on session end` = **No** → end session without asking for push
6. Show final summary: plan path and state, progress, history entry, commit/push result and pending tasks.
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

## Implementation Notes

### Dynamic Replacements

| Variable | Description | Example |
|----------|-------------|---------|
| `{{PROJECT_NAME}}` | Project name | NexusPlatform |
| `{{STACK}}` | Tech stack | .NET 10 + C# 14 |
| `{{DATABASE}}` | Database | SQL Server 2022 |
| `{{TEST_FRAMEWORK}}` | Testing framework | xUnit + Moq |
| `{{UI_FRAMEWORK}}` | UI framework | Tailwind CDN |
| `{{AUTH_STRATEGY}}` | Auth strategy | Cookie Authentication |
| `{{AUTO_COMMIT}}` | Auto-commit on session end | Yes |
| `{{MUTATION_RULE}}` | Mutation no-regression rule line (question 8; solo si stack compatible: JS/TS, .NET, Java) | *(empty)* — Sí => línea de regla |
| `{{TITULO}}` | Plan title (plans) | Bodega como módulo instalable |
| `{{RAMA}}` | Working branch (plans) | feature/modulos-instalables |

### Plan Conventions

- Default path: `docs/planes/<slug>.md` (fallback `planes/<slug>.md`).
- Slug: lowercase, no accents, non-alphanumeric characters replaced by `-`, trimmed. Allow correction before saving.
- Write state as `> **Estado:** borrador|aprobado|en ejecución|implementado|descartado`.
- Read state from that line or from front matter `estado:`.
- Precedence: latest explicit decision > saved plan > draft. Superseded decisions go to `## 8. Registro de cambios`.
- Plans are written only by `okk actualiza bitacora`; `okk plan` drafts them and never writes. Other triggers read or warn.
- Do not duplicate plan details in `progress.md`; link the plan instead.

### Date Format

Use format: `DD/MM/YYYY HH:MM` with timezone `America/Santiago`. Plan headers and the change log use `DD/MM/YYYY`.

### Obsidian Features

- **Wiki-links:** `[[file]]` between the governance files
- **Backlinks automáticos:** al crear o editar una nota, se registra el backlink en las notas relacionadas (ej. `progress.md` enlaza el plan activo y el plan enlaza de vuelta a `progress.md`).
- **Callouts:** `> [!note]`, `> [!tip]`, `> [!warning]`, `> [!important]`
- **Tags:** `#fase/0`, `#fase/1`
- **Graph view:** Generated automatically by wiki-links
- **Exportación para gráfico:** opcionalmente exportar JSON de nodos/aristas (`docs/planes/graph.json`) para visualizar en Obsidian Canvas o plugins de gráfico.

---

### UX y retroalimentación

#### Mensajes claros en español

Todos los mensajes de la skill se muestran en español con prefijos visuales consistentes:

| Prefijo | Significado | Ejemplo |
|---------|-------------|---------|
| `[OK]` | Éxito | `[OK] Plan guardado en docs/planes/bodega.md` |
| `[!]` | Advertencia | `[!] Plan referenciado sin archivo` |
| `[✗]` | Error | `[✗] No se encontraron archivos de gobernanza` |
| `🔍` | Detección | `🔍 Decisiones detectadas en la conversación` |
| `📝` | Acción pendiente | `📝 Decisión capturada: PostgreSQL como base de datos` |
| `✅` | Confirmado | `✅ AGENTS.md: * PostgreSQL como base de datos` |

#### Progreso en comandos lentos

Para comandos que tardan (`sync`, `push`, `fin`), mostrar paso a paso qué se está haciendo:

```
[1/3] Leyendo archivos de gobernanza...
[2/3] Escaneando estructura de código...
[3/3] Generando reporte de sincronización...
```

#### Confirmaciones destructivas

Antes de acciones destructivas o irreversibles, pedir confirmación explícita:

- `okk fin` con tareas incompletas: preguntar antes de cerrar.
- `okk push` con cambios sin commitear: preguntar si se quiere hacer push a origin.
- `okk init` en proyecto ya gobernado: advertir y preguntar si se quiere sobresoportar o adaptar.

#### Modo verbose

`--verbose` o `-v` opcional en cualquier comando para mostrar detalles internos de depuración sin ensuciar la salida normal.

#### Resumen compacto antes de ejecutar cadenas

Al activar una cadena `okk A + B + C`, mostrar resumen antes de ejecutar:

```
Cadena detectada: 1) actualiza bitacora 2) sigamos
¿Continuar?
1. Sí, ejecutar
2. No, cancelar
```

### Validation

Before confirming creation:
1. Verify no files with the same name exist (ask if overwriting)
2. Validate that paths are accessible
3. Confirm Obsidian can read the files (UTF-8 format)
4. For plans: verify the target is `docs/planes/<slug>.md`, the state is valid, the plan is linked from `progress.md`, and no decision is duplicated between plan and `progress.md`
5. For plan conflicts: verify the superseded decision is preserved in `## 8. Registro de cambios` and that the latest decision won
