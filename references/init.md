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
| **Adapt** | Keep the existing file(s) intact, add only the missing okk structure (wiki-links header, Git/auto-commit section, Mapa de enrutamiento, sección `## Backlog` en `progress.md` y regla de Backlog en `AGENTS.md` si faltan) and generate the missing files based on the existing rules/context |
| **Overwrite** | Replace everything with the skill templates (requires explicit user confirmation; state clearly what will be lost) |
| **Keep untouched** | Only create the missing governance files (`Proyecto *.md`, `progress.md`, `history.md`) from context/questions; do NOT modify the existing `AGENTS.md` |

**If "Adapt" or "Use context" applies:**

1. Read the existing `AGENTS.md` (and any other present file) to extract project decisions (name, stack, database, testing, UI, auth)
2. Show the captured-decisions summary (see "Use context" below) and ask: "Is this correct? Anything missing?"
3. Generate only the missing files
4. For the existing `AGENTS.md` / `progress.md`: add ONLY what okk needs that is absent — wiki-links header block, Git section (auto-commit), Mapa de enrutamiento section, sección `## Backlog` en `progress.md` y viñeta `Backlog` en la sección 8 de `AGENTS.md` — preserving every existing rule verbatim (nunca mover tareas existentes del checklist al Backlog sin pedirlo el usuario)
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
4. Read `progress.md` → current phase and next step (desde `## 2. Implementation Checklist`) + conteo informativo de `## Backlog` si existe (si no existe, ofrecer crearla vacía; nunca migrar casillas `- [ ]` al Backlog sin permiso)
5. Read `AGENTS.md` → rules and decisions + stack técnico
6. Read `docs/planes/*.md` (si existe) → plan activo, estado y siguiente paso (ignorando planes `diferido` o enlazados solo desde `## Backlog`)
7. Show summary of current state (incluye plan activo si hay y conteo del backlog como dato aparte)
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

## Entidades

*Entidades principales del dominio y sus campos relevantes.*

## Restricciones

*Límites funcionales (qué no se hace).*

## Módulos

*Secciones/áreas de la aplicación.*

## Roadmap

*Visión estratégica de largo plazo (hitos generales, una línea cada uno). No duplicar aquí las tareas del backlog: las tareas concretas de "algún día" viven en [[progress#Backlog]].*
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
* **Backlog:** las tareas que "algún día" se harán viven en `## Backlog` de [[progress]] (viñetas `- **B<n>.**`, nunca `- [ ]`). No se ejecutan con `okk sigamos`, no cuentan en el progreso ni bloquean `okk fin`. Solo pasan a `Implementation Checklist` cuando el usuario las pide (`okk backlog tomar` o pedido explícito).*

## 9. Mapa de enrutamiento

*Cada decisión se guarda en un solo archivo.*

| Tipo de decisión | Destino |
|---|---|
| Stack, arquitectura, código, testing, git | `AGENTS.md` (secciones 2 a 7) |
| Actores, entidades, reglas de negocio | [[Proyecto {{PROJECT_NAME}}]] |
| Alcance activo y backlog | [[progress]] |
| Detalle de implementación | `docs/planes/<slug>.md` |
| Detalle técnico (endpoints, variables, SQL) | `docs/` |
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

## Backlog

<!-- okk-next-backlog-id: 1 -->
> Tareas que algún día se van a hacer, en orden de prioridad (de arriba hacia abajo). No son parte de la fase activa: no se ejecutan con `okk sigamos`, no cuentan en la barra de progreso ni bloquean `okk fin`. Solo pasan a `Implementation Checklist` con `okk backlog tomar` (o pedido explícito del usuario).

*(vacío — formato de ítems: `- **B1.** descripción` con ID estable, opcional `(depende de: B…)` o `(bloqueada por: …)` y `(plan [[slug]])`)*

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

### Step 4: Agentes de OpenCode (opcional)

Preguntar si quiere instalar los agentes `orquestador`, `implementador`, `tester` y `revisor`. Si acepta, copiar `assets/agents/*.md` de este skill a `.opencode/agents/` sin sobrescribir archivos existentes, y avisar que debe reiniciar OpenCode.

---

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
