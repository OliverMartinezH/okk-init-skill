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

## Cómo usar este skill

1. Normaliza la orden (ver abajo).
2. Lee **solo** los archivos de la tabla que correspondan al comando. No leas los demás ni releas los que ya tienes en contexto.
3. Ejecuta. Los nombres de sección que un archivo menciona pueden estar en otro de `references/`.

Las rutas son relativas a la carpeta de este skill.

| Comando | Leer en `references/` |
|---|---|
| `init` (o no hay gobernanza) | `init.md` |
| `chat`, `plan` | `chat-plan.md`; `plan` además `planes.md` |
| `sigamos` | `sigamos.md`, `planes.md` |
| `actualiza bitacora` | `bitacora.md`, `planes.md`, `backlog.md` |
| `backlog` (o lenguaje natural) | `backlog.md` |
| `status` | `sync-status.md`, `planes.md` |
| `sync` | `sync-status.md`, `planes.md`, `backlog.md` |
| `commit`, `push` | `git.md` |
| `fin` | `fin.md`, `bitacora.md`, `planes.md`, `backlog.md`, `git.md` |
| `--help`, `-h`, `?` | `ayuda.md` |
| Formato de fechas, Obsidian, mensajes, validación | `convenciones.md` (al escribir archivos) |
| Sesión con el agente `orquestador` | `agentes.md` |

## Reglas que aplican siempre

* Los archivos solo se actualizan con aprobación del usuario. Excepción: al completar y verificar una tarea o fase, `progress.md` y `history.md` se actualizan sin preguntar.
* Requieren aprobación explícita: reglas y decisiones (`AGENTS.md`, `Proyecto *.md`), cambios de alcance (incluye promover, aplazar o quitar del Backlog, salvo orden directa ya confirmada), planes y commits.
* Los planes solo se escriben desde `okk actualiza bitacora`.
* El Backlog nunca se auto-ejecuta.
* Nunca usar `git add .` ni `git add -A`.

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
10. **Confirmaciones propias:** mantener las confirmaciones propias de cada orden (por ejemplo, qué commitear/mensaje en `push`), pero no pedir una confirmación adicional solo por venir encadenada.
