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

### Backlog Conventions

- Ubicación única: `progress.md`, sección `## Backlog` (sin número, después de `## 2. Implementation Checklist`).
- Comentario contador en la primera línea interior: `<!-- okk-next-backlog-id: N -->`.
- Formato de ítem: `- **B<n>.** <descripción>` (nunca `- [ ]`), con `(depende de: B…)`, `(bloqueada por: …)` y/o `(plan [[slug]])` opcionales.
- ID estable e irreutilizable; orden de la lista = prioridad. Mover entre Backlog y Checklist siempre elimina la línea de origen.
- Nunca entra en auto-avance (`okk sigamos` / Session Protocol), barra de progreso (`okk status`), tareas incompletas de `okk fin` ni auditoría de código faltante de `okk sync`.
- Comandos: `okk backlog` (ver), `okk backlog <tarea>` (agregar al final), `okk backlog primero <tarea>`, `okk backlog orden …`, `okk backlog tomar <B#>` (a checklist; ejecuta de inmediato solo si el usuario también lo pide), `okk backlog aplazar <X.Y>` (de checklist a backlog), `okk backlog quitar <B#>`. Alias `okk bl`.
- Frases naturales ("agrégalo al backlog en ese orden", "déjalo para algún día", "sigue con una tarea no bloqueada") se interpretan según las reglas de `## Backlog` sin saltarse confirmaciones de escritura de alcance cuando corresponda.
