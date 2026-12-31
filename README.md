# okk-init-skill

Sistema de gobernanza para proyectos con **Obsidian wiki-links** y protocolo **KISS** (Keep It Simple, Stupid).

## Comandos

- `okk init` — inicializa (o adapta sin sobrescribir) la gobernanza en el proyecto actual
- `okk chat` — registra una conversación / idea (lo que sea "para el backlog" no entra a Requerimientos en curso)
- `okk plan` — crea o muestra el plan actual (borrador, no persiste)
- `okk sigamos` / `okk seguimos` / `okk go` / `okk gogogo!` — avanza el checklist activo y el plan activo (**nunca** el backlog por auto-avance)
- `okk actualiza bitacora` / `okk log` — persiste planes y decisiones, clasifica tareas de "algún día" al Backlog
- `okk backlog` — gestiona el backlog de tareas de "algún día" (ver subórdenes abajo; alias `okk bl`)
- `okk sync` — sincroniza notas y enlaces (no marca ítems del backlog como código faltante)
- `okk status` — muestra el estado de la gobernanza (progreso del checklist activo + resumen del backlog)
- `okk commit` — guarda cambios en git local
- `okk push` — commitea y publica a remoto previa confirmación
- `okk fin` — cierra el ciclo de gobernanza (el backlog no cuenta como tarea incompleta)

## Backlog ("tareas que algún día se van a hacer")

El Backlog vive **solo** en `progress.md`, en una sección `## Backlog` separada del `Implementation Checklist`.
Usa viñetas `- **B1.** descripción` (nunca `- [ ]`), con **ID estable** que no cambia al reordenar ni se reutiliza al borrar (`<!-- okk-next-backlog-id: N -->`). La **posición en la lista es la prioridad**.

### Subórdenes

- `okk backlog` — lista ordenada mostrando qué ítems están `✅ disponibles` y cuáles `⏸ bloqueados` (y por qué).
- `okk backlog <tarea>` — agrega al final (`okk backlog primero <tarea>` para insertarlo al inicio).
- `okk backlog orden B3 B1 B2` — reordena conservando los IDs (también en lenguaje natural: *"pon B2 antes que B1"*).
- `okk backlog tomar <B#>` — **mueve** el ítem del Backlog a `Implementation Checklist` (no lo duplica). Solo empieza a ejecutarlo de inmediato si también se lo pides (*"toma B2 y hazla"*).
- `okk backlog aplazar <X.Y>` — pasa una tarea pendiente del checklist activo de vuelta al Backlog.
- `okk backlog quitar <B#>` — elimina un ítem del Backlog previa confirmación.

### Dependencias y planes del backlog

En una línea de Backlog puedes incluir:
- `(depende de: B1)` — depende de otro ítem del backlog.
- `(bloqueada por: compra del dominio)` — bloqueo externo hasta que confirmes que se cumplió.
- `(plan [[slug]])` — plan detallado en `docs/planes/<slug>.md`. Si el plan queda aparcado puede usar estado `diferido` (nuevo valor admitido). Un plan enlazado solo desde `## Backlog` (o con estado `diferido`) **nunca** se elige como plan activo.

### Lenguaje natural soportado

También funciona sin la palabra exacta del comando, siempre con confirmación previa a escribir alcance:

- *"Agrégalo al backlog en ese orden: A, B, C"* → guarda A, B, C en ese orden dentro de `## Backlog`.
- *"Déjalo para algún día / cuando compremos el dominio"* → lo guarda como `B…` con `(bloqueada por: …)`, sin ensuciar el checklist.
- *"Cuando compre el dominio te aviso; por mientras sigue con una tarea no bloqueada"* → toma una tarea disponible del checklist activo (o, si no hay, el primer ítem disponible del backlog previa promoción a checklist).

## Cadenas compuestas

Acepta varias órdenes en un mismo mensaje separadas por `+`:

```
okk log + commit + gogogo!
okk status + sync
okk backlog comprar dominio + backlog activar analytics
```

## Mejoras incluidas

- **Backlog de primer nivel:** aislado del checklist activo, con IDs estables, orden de prioridad, dependencias, promoción/aplazamiento sin duplicados y soporte de lenguaje natural
- **Parsing robusto:** normalización de entrada, alias case-insensitive, `--help`, validación temprana con sugerencias
- **Persistencia con frontmatter:** planes en `docs/planes/` con YAML frontmatter y estado `diferido` para planes aparcados en el backlog
- **Idempotencia:** `okk init` y `okk actualiza bitacora` no duplican si la gobernanza ya existe
- **Integración Obsidian:** wiki-links `[[Nota]]`, backlinks automáticos, exportación JSON para gráfico
- **UX en español:** prefijos visuales `[OK]`, `[!]`, `[✗]`, progreso paso a paso, confirmaciones destructivas, modo `--verbose`

## Estructura

- `AGENTS.md` — reglas del proyecto y mapa de enrutamiento
- `Proyecto <Nombre>.md` — visión y contexto funcional (`Roadmap` solo estratégico, sin duplicar backlog)
- `progress.md` — `Implementation Checklist` (trabajo actual), `## Backlog` ("algún día") y `Next Immediate Step`
- `history.md` — solo cierres de fase completos
- `docs/planes/<slug>.md` — planes detallados con frontmatter

## Estructura del skill

- `SKILL.md`: triggers, normalización, reglas globales y qué leer por comando
- `references/`: detalle de cada comando, se lee solo cuando se usa
- `assets/agents/`: agentes de OpenCode (copiar a `.opencode/agents/`)
