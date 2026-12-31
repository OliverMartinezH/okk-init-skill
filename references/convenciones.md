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
- `okk init` en proyecto ya gobernado: advertir y preguntar si se quiere sobrescribir o adaptar.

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
