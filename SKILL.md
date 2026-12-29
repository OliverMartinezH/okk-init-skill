---
name: okk-init
description: Sistema de gobernanza para proyectos con Obsidian wiki-links y protocolo KISS. Usar cuando el usuario escriba "okk init", "okk chat", "okk plan", "okk sigamos" (o "seguimos", "go", "gogogo!"), "okk sync", "okk status", "okk commit", "okk push", "okk backlog" o "okk fin". También persiste y actualiza planes de implementación en docs/planes/ desde "okk actualiza bitacora" (o "okk log"). Gestiona el backlog de tareas de "algún día" con "okk backlog" y frases como "agrégalo al backlog" o "déjalo para más adelante". Acepta cadenas con "+", por ejemplo "okk log + commit + gogogo!". En "okk chat", el texto que sigue a la orden (o "okk chat primero <idea>") agrega o mueve esa idea como primer requerimiento.
---

# Okk_Init — Project Governance Skill

**Triggers:** `okk init`, `okk chat`, `okk plan`, `okk sigamos` (`okk seguimos`, `okk go`, `okk gogogo!`), `okk actualiza bitacora` (`okk log`), `okk sync`, `okk status`, `okk commit`, `okk push`, `okk backlog`, `okk fin`
**Description:** Generates a governance system for any project with Obsidian wiki-links and a KISS workflow protocol.
**Planes:** se guardan y actualizan **solo** desde `okk actualiza bitacora`, en `docs/planes/<slug>.md`. `okk plan` solo genera el borrador en la conversación y no lo persiste.
**Backlog:** las tareas de "algún día" viven **solo** en la sección `## Backlog` de `progress.md` (viñetas `- **B1.**`, nunca `- [ ]`). No entran en `Implementation Checklist`, no se ejecutan con `okk sigamos`, no cuentan en la barra de progreso ni bloquean `okk fin`. Solo pasan a una fase cuando el usuario las pide.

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
   - `bl` → `backlog`
   - Subórdenes de `backlog`: `poner`, `añadir` → `agregar` (implícita cuando hay texto libre); `traer`, `promover`, `pasar` → `tomar`; `sacar`, `eliminar`, `borrar` → `quitar`; `postergar`, `aplazar` (desde checklist) → `aplazar`.
   - El resto conserva su nombre: `init`, `chat`, `plan`, `commit`, `push`, `fin`, `backlog`.
   - **Texto libre:** en `chat` y en `backlog` con texto, las comas o el "y" internos de la descripción de una tarea no cortan la orden salvo que formen un separador explícito de cadena (`+`, `->`, `→`, o `y okk <comando>`). Para encadenar varios `backlog`, usar `+`: `okk backlog comprar dominio + backlog activar analytics`.
6. **Ayuda integrada:** `okk --help`, `okk -h` o `okk ?` muestran la lista de comandos, alias y ejemplos de cadenas compuestas (incluyendo `okk backlog`).
7. **Validación temprana:** si se escribe un comando desconocido (`okk foo`), responder con sugerencias: `"¿quisiste decir okk plan?"` o `"Comando no reconocido: foo"`.
8. **Resumen antes de ejecutar:** al activar una cadena, mostrar resumen compacto: `Cadena detectada: 1) actualiza bitacora 2) push`.
9. **Ejecución ordenada:** se ejecutan en orden. Si una falla o el usuario cancela una confirmación, se detiene la cadena y se reporta el estado; no se ejecutan las siguientes.

### Cadenas de órdenes y alias

Se aceptan varias órdenes okk en un mismo mensaje, separadas por `+`, `,`, `;`, `->`, `→`, `y`, `y después`, `después` o `luego`; cada tramo puede repetir `okk` o omitirlo. Los espacios alrededor de `+` son opcionales y se ignoran signos finales como `!`. Ejemplos válidos: `okk log + push`, `okk log + commit`, `okk log + commit + gogogo!`, `okk log+push`, `okk actualiza bitacora y después okk push`, `okk bitacora -> push`, `okk status + sync`.

* **Alias normalizados** (case-insensitive): `log` (recomendado), `reg`, `bit`, `bitacora`, `bitácora`, `actualiza bitacora` y `bitacora++` → `actualiza bitacora`; `seguimos`, `go` y `gogogo`/`gogogo!` → `sigamos`; `estado` → `status`; `sincronizar` → `sync`; `bl` → `backlog`. El resto de órdenes conserva su nombre (`init`, `chat`, `plan`, `commit`, `push`, `fin`, `backlog`). Se recomienda `okk log + push` o `okk log + commit + gogogo!` por ser cortos y claros; `bitacora++` se acepta pero es más críptico.

### Salida de `okk --help` (referencia)

```
Comandos okk (alias entre paréntesis):
  okk init                       Crea/adapta la gobernanza del proyecto
  okk chat [idea]                Modo requerimientos ("okk chat primero X" la pone primera)
  okk plan [alcance|B#]          Genera borrador de plan en conversación (no persiste)
  okk sigamos (go, seguimos)     Avanza tareas del checklist/plan activo (NUNCA del backlog)
  okk actualiza bitacora (log)   Clasifica decisiones, guarda planes y actualiza Backlog
  okk backlog [texto]            Sin texto: lista el backlog. Con texto: agrega al final
  okk backlog primero <tarea>    Agrega al inicio del backlog
  okk backlog orden <B#...>      Reordena conservando IDs estables
  okk backlog tomar <B#>         Mueve del backlog a Implementation Checklist
  okk backlog aplazar <X.Y>      Mueve una tarea del checklist activo al backlog
  okk backlog quitar <B#>        Quita del backlog (previa confirmación)
  okk sync                       Audita código vs gobernanza (ignora backlog como faltante)
  okk status (estado)            Dashboard: progreso del checklist activo + resumen de backlog
  okk commit                     Commit local (sin push)
  okk push                       Commit + push previa confirmación
  okk fin                        Cierra sesión (el backlog NO cuenta como tarea incompleta)

Cadenas con +: okk log + commit + gogogo!
  okk backlog comprar dominio + backlog activar analytics
```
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

---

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

## Backlog (tareas de "algún día")

El **Backlog** guarda tareas que **algún día se van a hacer, pero no ahora**: ideas pospuestas, mejoras futuras, cosas que dependen de un hito o de una compra/decisión externa. No son parte de la fase activa.

### Reglas de oro del Backlog

1. **Una sola fuente de verdad:** el Backlog vive **solo** en `progress.md`, en una sección de nivel 2 llamada exactamente `## Backlog` (sin número, para no alterar la numeración `## 1`–`## 4`). Si no existe al usar un comando de backlog, se crea después de `## 2. Implementation Checklist` (con confirmación al guardar). No duplicar sus ítems en `Implementation Checklist`, en `Next Immediate Step` ni en `Proyecto {{PROJECT_NAME}}.md` (`## Roadmap` guarda solo visión estratégica general y puede enlazar `[[progress#Backlog]]`).
2. **Formato sin casillas:** cada ítem es una viñeta `- **B<n>.** <descripción>`, **nunca** `- [ ]` ni `- [x]`. Así los conteos de progreso basados en checkboxes no lo mezclan con trabajo activo.
3. **ID estable, posición = prioridad:**
   - Cada ítem recibe un ID `B1`, `B2`, … estable. **El número no cambia al reordenar y nunca se reutiliza** al quitar o promover un ítem.
   - Para saber el próximo ID: mantener en la primera línea interior de `## Backlog` el comentario invisible `<!-- okk-next-backlog-id: N -->` (no se ve en Obsidian), cuyo valor es el próximo `B<n>` a entregar; al asignar un ID se incrementa en 1. Si una sección existente no tiene ese comentario, calcularlo como `1 + mayor B<n>` presente en `## Backlog` (o `1` si está vacía o solo tiene el placeholder) y agregar el comentario al guardar.
   - **La posición en la lista define el orden/prioridad** (arriba = antes). Reordenar mueve las líneas completas conservando su ID y sin tocar el comentario salvo que se agreguen ítems.
   - Al escribir el primer ítem real, eliminar el placeholder `*(vacío…)*`.
4. **Dependencias y bloqueos (opcionales, en la misma línea):**
   - `(depende de: B1, B3)` — depende de otros ítems del Backlog. Está **bloqueado** mientras alguno de esos IDs siga en el Backlog (aún no promovido y terminado).
   - `(bloqueada por: compra del dominio)` (o `bloqueado por`) — condición externa en texto libre. Está **bloqueado** hasta que el usuario confirme que la condición se cumplió (entonces se retira esa cláusula previa confirmación de edición). Al promover a checklist una tarea aún bloqueada externamente, advertirlo.
   - `(plan [[slug]])` — enlace opcional al plan detallado en `docs/planes/<slug>.md`. Esos planes **no** se enlazan en `Next Immediate Step` ni en `Plan en curso`.
5. **Aislamiento del trabajo activo:**
   - `okk sigamos` y el *Auto-advance loop* del Session Protocol **solo** avanzan sobre `## 2. Implementation Checklist` y el plan activo (nunca sobre `## Backlog`).
   - La barra de progreso de `okk status` cuenta **solo** `- [ ]` / `- [x]` dentro de `## 2. Implementation Checklist`.
   - `okk fin` **no** considera tareas incompletas las que están en `## Backlog`.
   - `okk sync` **no** marca ítems del Backlog como *"Not built"* (se espera que aún no existan en el código).
   - Tareas ya existentes en `Implementation Checklist` **no** se migran automáticamente al Backlog: solo si el usuario lo pide (`okk backlog aplazar <X.Y>` o frase equivalente).

### Ciclo de vida (mover = quitar del origen + poner en destino, nunca copiar)

```
Conversación / okk chat → progress.md ## Backlog → progress.md ## Implementation Checklist → [x] (+ history.md solo al cerrar fase)
```

Todo ítem que pasa de un lado a otro **desaparece de su sección de origen** en la misma escritura. Así nunca hay duplicados Tipo B ni una tarea simultáneamente "activa" y "algún día".

### Trigger: "okk backlog" (y lenguaje natural de backlog)

Acepta tanto la orden explícita `okk backlog …` (alias `okk bl …`) como **lenguaje natural inequívoco** cuando el usuario menciona el backlog o posponer algo:
- "agrégalo al backlog", "ponlo en el backlog", "déjalo en el backlog" → agregar.
- "agregalo al backlog en ese orden" / "en este orden: A, B, C" → agregar **varios ítems respetando exactamente ese orden** (cada uno con su ID correlativo).
- "déjalo para algún día / para más adelante / cuando tengamos X" → agregar al Backlog (si menciona condición, guardar `(bloqueada por: X)` o `(depende de: …)` según corresponda; marcar supuesto si es ambiguo). **Nunca** agregarlo al `Implementation Checklist`.
- "pasa X al backlog" → si `X` está en el checklist activo, equivale a `aplazar`; si está en la conversación sin estar en checklist, agregar al Backlog.

**Confirmación de escritura:** antes de modificar `progress.md` (o cualquier archivo), mostrar un resumen compacto (`Archivo: progress.md → sección "…"` + líneas a agregar/quitar/mover) y pedir confirmación (`1. Sí 2. No`), salvo que ya exista confirmación explícita de esa acción concreta en la misma orden del usuario. Al confirmar, escribir de inmediato y responder con `✅` mostrando lo agregado/movido.

#### Operaciones

1. **Listar — `okk backlog` (sin texto):**
   - Leer `## Backlog` de `progress.md` (si no existe, informar que está vacío y ofrecer crearla).
   - Mostrar en orden de lista (prioridad), indicando para cada uno su ID, descripción, plan enlazado si tiene, y estado calculado:
     - `✅ disponible` — sin dependencias pendientes ni bloqueo externo.
     - `⏸ bloqueada` — indicando causa (`depende de B1`, o texto de `bloqueada por: …`).
   - Cerrar con: total de ítems, cuántos están disponibles, y sugerencia de comandos (`okk backlog tomar B<n>`, `okk backlog orden …`).
   - **Solo lectura:** listar no modifica archivos.

2. **Agregar — `okk backlog <tarea>` / `okk backlog agregar <tarea>` / `okk backlog primero <tarea>`:**
   - `<tarea>`: descripción limpia (sin repetir "al backlog"). Puede incluir `(depende de: …)`, `(bloqueada por: …)` o `[[slug]]` de plan si el usuario los menciona; no inventar dependencias.
   - Por defecto se inserta **al final** de la lista; con `primero` se inserta **al inicio**.
   - Asignar ID estable nuevo (`max existente + 1`), aunque se inserte primero en la lista.
   - Si una descripción equivalente ya existe en `## Backlog` (o ya está como `- [ ]` en `Implementation Checklist`), no duplicar: informar que ya está en la sección correspondiente (y ofrecer moverla al principio si pidió `primero`).

3. **Reordenar — `okk backlog orden B3 B1 B2` (o lenguaje natural: "pon B2 antes que B1", "mueve B3 al último", "en ese orden"):**
   - Reordenar las líneas según lo pedido; los IDs **no** se reasignan.
   - Si el usuario pide un orden parcial (`orden B3 B1`), dejar los no mencionados en su posición relativa después de los ordenados explícitamente (salvo que pida explícitamente "solo estos, los demás al final" u otra cosa); explicar en una línea cómo quedó.
   - Aviso suave (no bloquea): si el nuevo orden deja un ítem **antes** que otro del cual declara `(depende de: …)`, avisar `"Nota: B2 quedó antes que B1, del que depende"`.

4. **Tomar / promover — `okk backlog tomar <B# | texto>` (alias: `traer`, `promover`, `pasar`):**
   - Resolver `<B# | texto>` por ID exacto (`B2`, case-insensitive) o coincidencia clara de texto. Si hay ambigüedad, preguntar cuál.
   - Si está `⏸ bloqueada`, avisar el motivo y preguntar si aun así se toma (o cuál condición se cumplió para limpiar el bloqueo).
   - Determinar **destino** en `## 2. Implementation Checklist`:
     - Fase indicada por el usuario, o la fase actual (`Current Phase`) si calza; si pertenece claramente a una fase nueva o existente distinta (ej. Fase 4 diferida que se activa), proponer esa fase (creándola con el siguiente número de fase si no existe, o reutilizando una fase pendiente existente que corresponda).
     - Numeración de tarea: siguiente correlativo libre de esa fase (`**4.3.**`, etc.), formato `- [ ] **X.Y.** <descripción>`.
     - En la línea promovida se limpian los `(depende de: B…)` internos ya resueltos y el sufijo `(plan [[slug]])` pasa como referencia limpia `— plan [[slug]]` solo si aporta; si aún tiene `(bloqueada por: …)` vigente, conservar la nota de bloqueo junto a la tarea.
   - **Mover, no copiar:** quitar la línea del `## Backlog` en la misma edición.
   - Efecto en `progress.md` / planes:
     - No pisar un `Next Immediate Step` o plan en curso que ya tenga trabajo activo, salvo que el usuario pida trabajar en esto ahora (en cuyo caso actualizar `Next Immediate Step` para apuntar a la tarea recién promovida).
     - **No** editar archivos de `docs/planes/` desde este comando (la escritura de planes es exclusiva de `okk actualiza bitacora`). Si el plan enlazado tiene estado `diferido` o solo se enlazaba desde el Backlog, indicar: `"Para que este plan pueda elegirse como activo, registra su cambio con okk actualiza bitacora"` (y al quedar enlazado desde el `Implementation Checklist` —no solo desde Backlog— y sin estado `diferido`, la regla de selección ya puede considerarlo; recordar también quitar `diferido` vía `okk actualiza bitacora`).
   - **¿Empieza a ejecutarla?**
     - `okk backlog tomar B2` solo mueve y deja lista la tarea; preguntar/informar que ya está en el checklist y si la ejecuta con `okk sigamos`.
     - Si el usuario lo pide junto con la orden ("toma B2 y hazla", "empieza con B2", "sigue con una tarea no bloqueada del backlog"), moverla al checklist y **comenzar a ejecutarla enseguida** siguiendo el *Auto-advance loop*.

5. **Aplazar desde el checklist — `okk backlog aplazar <X.Y | texto>` (también lenguaje natural "pasa la 4.2 al backlog", "esto déjalo para después"):**
   - Buscar la tarea `- [ ] **X.Y.**` (o por texto) en `## 2. Implementation Checklist`. Solo tareas **no** completadas (`[ ]`); si ya está `[x]`, informar y no tocarla.
   - Moverla a `## Backlog` con ID `B` nuevo (conservando su descripción sin el prefijo `**X.Y.**`, más nota opcional de origen `(aplazada desde 4.2)` si ayuda al contexto), y eliminar su línea del `Implementation Checklist`. Si su sub-fase `### Phase …` queda sin tareas, conservar el encabezado de fase salvo que el usuario pida quitarla.
   - Si esa tarea era la referenciada en `Next Immediate Step`, actualizar `Next Immediate Step` para que apunte a la primera tarea pendiente real del `Implementation Checklist` (o indicar que no quedan tareas activas pendientes y mostrar opciones del Backlog). No borrar `Current Phase` ni tocar `history.md`.

6. **Quitar — `okk backlog quitar <B# | texto>` (alias: `sacar`, `eliminar`, `borrar`):**
   - Mostrar la línea exacta a eliminar de `## Backlog` y pedir confirmación (acción destructiva sobre una nota).
   - Al confirmar, eliminar solo esa línea. Los IDs de los demás ítems **no** cambian y el comentario `<!-- okk-next-backlog-id: N -->` **no** retrocede (así el ID eliminado nunca se reutiliza).

#### Ejemplo de `## Backlog` bien formado

```markdown
## Backlog

<!-- okk-next-backlog-id: 6 -->
> Tareas que algún día se van a hacer, en orden de prioridad. Fuera del checklist activo.

- **B4.** Recomendación por IAs / GEO (llms.txt, robots.txt IA, JSON-LD consistente) (depende de: B1)
- **B1.** Dominio `factorialabs.cl` en NIC Chile + migración a Cloudflare Workers (plan [[publicacion-dominio-cloudflare]])
- **B2.** Mapa de calor en el sitio (depende de: B1)
- **B3.** Google Analytics 4 (depende de: B1, bloqueada por: cuenta GA4 del usuario)
- **B5.** Internacionalización a inglés (bloqueada por: validar demanda en inglés)
```

En el ejemplo anterior (posición = prioridad, IDs estables conservados tras un reorden): `B4` está primero pero ⏸ bloqueada por `B1`; el primer ítem `✅ disponible` (que no depende de nada en backlog ni de condiciones externas) sería `B1`.

---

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
> **Excepción — cierre de fase al verificar:** al completar y verificar una tarea/fase, el `progress.md` y `history.md` se actualizan **automáticamente sin pedir confirmación** (registro de hechos verificados, aprobación implícita). La aprobación explícita es obligatoria solo para: modificar reglas/decisiones de gobernanza (AGENTS.md, Proyecto *.md), cambios de alcance (progress.md, incluyendo promover/aplazar/quitar ítems del Backlog salvo orden directa ya confirmada del usuario), **crear/actualizar planes** y commits. Los planes solo se escriben desde `okk actualiza bitacora`; `okk plan` solo genera el borrador.

---

## Trigger: "okk chat"

Si el usuario escribe "okk chat", entra en **modo requerimientos**:

1. Verificar que existen los archivos de gobernanza; si no, sugerir `okk init`.
2. **No** crear planes, escribir archivos, proponer implementación ni commits. **Excepción única:** si surge una duda que requiere decisión del cliente, agrégala o actualízala en `docs/dudas-cliente.md` (no tocar ningún otro archivo). Cada duda debe incluir pantalla/fecha/estado, duda concreta, comportamiento actual, **ayuda para decidir** (datos reales del sistema, opciones con ejemplos, impacto/ventajas/desventajas y recomendación técnica sugerida) y respuesta del cliente cuando exista; las resueltas no se borran.
3. Conversar y acumular requerimientos; mostrar en cada respuesta una lista numerada **"Requerimientos en curso"**.
4. Preguntar solo cuando haya ambigüedad y marcar supuestos.
5. No salir del modo hasta `okk plan`, `okk fin` u otra orden okk (incluyendo `okk backlog …`, que ejecuta su propio flujo).
6. Cuando no queden dudas, sugerir: "¿Listo para `okk plan`?" (y si hay candidatas al backlog pendientes de guardar, ofrecer guardarlas en `## Backlog` de `progress.md` con confirmación).
7. **Primer item:** si el usuario escribe `okk chat <idea>` (por ejemplo `okk chat agregar combo provincia`), agregar `<idea>` de inmediato como **primer item** de "Requerimientos en curso" y mostrar la lista actualizada; si la idea ya estaba en la lista, moverla al primer lugar. Si escribe `okk chat primero <idea>` o pide "mover <idea> al primer item", reordenar la lista colocando esa idea primera.
8. **Ideas de "algún día" durante el chat:** si el usuario dice que una idea va **al backlog** ("agrégala al backlog", "esto para más adelante", "para algún día", "cuando tengamos X"), **no** la agregues a *"Requerimientos en curso"* (para que `okk plan` no la planifique ni la implemente ahora). Acumúlala aparte en memoria como **"Candidatas al backlog (aún no guardadas)"**, mostrándola en una lista separada debajo de la principal. Respetar la regla 2 (no escribir archivos en `okk chat` salvo `docs/dudas-cliente.md`): solo se escriben en `progress.md` → `## Backlog` cuando el usuario lo pide explícitamente o al confirmar antes de `okk plan` / `okk actualiza bitacora` / `okk fin`, conservando su orden y dependencias (`(depende de: …)`, `(bloqueada por: …)`). Las candidatas guardadas desaparecen de la lista temporal.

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

---

## Trigger: "okk plan"

Si el usuario escribe "okk plan" (con o sin texto):

1. Verificar gobernanza; si no existe, sugerir `okk init`.
2. Tomar la lista de "Requerimientos en curso" o el alcance indicado (`okk plan: solo Bodega`). Si el alcance referencia un ítem del Backlog (`okk plan B2`, `okk plan para el ítem del backlog B2`), leer su descripción y plan enlazado (si lo tiene) desde `## Backlog` y generar el borrador para ese alcance, dejando indicado que viene del Backlog `B<n>`. Las "Candidatas al backlog (aún no guardadas)" de `okk chat` **no** entran en el plan salvo que el usuario las incluya explícitamente.
3. Generar el plan con el template estándar (objetivo, decisiones, cambios por área, orden, verificación, riesgos, DoD y registro de cambios).
4. Mostrarlo en la conversación y pedir confirmación (indicando que, si viene del Backlog, al guardarlo no se activará como plan en curso hasta que se tome el ítem del Backlog).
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
- Write state as `> **Estado:** borrador|aprobado|en ejecución|implementado|descartado|diferido`.
- Read state from that line or from front matter `estado:` (normalize first token to lowercase; e.g. `diferido (en backlog)` → `diferido`).
- `diferido` = plan aparcado para un ítem del Backlog: nunca se elige como plan activo. Tampoco se elige un plan enlazado únicamente desde `## Backlog`, aunque su estado sea `aprobado`.
- Precedence: latest explicit decision > saved plan > draft. Superseded decisions go to `## 8. Registro de cambios`.
- Plans are written only by `okk actualiza bitacora`; `okk plan` drafts them and never writes. Other triggers read or warn (incluido `okk backlog tomar`, que no edita el `.md` del plan).
- Do not duplicate plan details in `progress.md`; link the plan instead.

### Backlog Conventions

- Ubicación única: `progress.md`, sección `## Backlog` (sin número, después de `## 2. Implementation Checklist`).
- Comentario contador en la primera línea interior: `<!-- okk-next-backlog-id: N -->`.
- Formato de ítem: `- **B<n>.** <descripción>` (nunca `- [ ]`), con `(depende de: B…)`, `(bloqueada por: …)` y/o `(plan [[slug]])` opcionales.
- ID estable e irreutilizable; orden de la lista = prioridad. Mover entre Backlog y Checklist siempre elimina la línea de origen.
- Nunca entra en auto-avance (`okk sigamos` / Session Protocol), barra de progreso (`okk status`), tareas incompletas de `okk fin` ni auditoría de código faltante de `okk sync`.
- Comandos: `okk backlog` (ver), `okk backlog <tarea>` (agregar al final), `okk backlog primero <tarea>`, `okk backlog orden …`, `okk backlog tomar <B#>` (a checklist; ejecuta de inmediato solo si el usuario también lo pide), `okk backlog aplazar <X.Y>` (de checklist a backlog), `okk backlog quitar <B#>`. Alias `okk bl`.
- Frases naturales ("agrégalo al backlog en ese orden", "déjalo para algún día", "sigue con una tarea no bloqueada") se interpretan según las reglas de `## Backlog` sin saltarse confirmaciones de escritura de alcance cuando corresponda.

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
6. For Backlog: verify que cada ítem vive en **una sola** lista de `progress.md` (`## Backlog` con `- **B<n>.**` **o** `Implementation Checklist` con `- [ ]`), que nunca hay `- [ ]` en `## Backlog`, que el comentario `okk-next-backlog-id` solo crece, y que ningún ítem de `## Backlog` ni plan `diferido`/de-backlog quedó como `Next Immediate Step`, plan activo o parte de la barra de progreso
