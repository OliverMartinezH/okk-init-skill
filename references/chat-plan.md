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

## Trigger: "okk plan"

Si el usuario escribe "okk plan" (con o sin texto):

1. Verificar gobernanza; si no existe, sugerir `okk init`.
2. Tomar la lista de "Requerimientos en curso" o el alcance indicado (`okk plan: solo Bodega`). Si el alcance referencia un ítem del Backlog (`okk plan B2`, `okk plan para el ítem del backlog B2`), leer su descripción y plan enlazado (si lo tiene) desde `## Backlog` y generar el borrador para ese alcance, dejando indicado que viene del Backlog `B<n>`. Las "Candidatas al backlog (aún no guardadas)" de `okk chat` **no** entran en el plan salvo que el usuario las incluya explícitamente.
3. Generar el plan con el template estándar (objetivo, decisiones, cambios por área, orden, verificación, riesgos, DoD y registro de cambios).
4. Mostrarlo en la conversación y pedir confirmación (indicando que, si viene del Backlog, al guardarlo no se activará como plan en curso hasta que se tome el ítem del Backlog).
5. **No persistir**: no escribir en `docs/planes/`, no tocar `progress.md` ni `history.md`. La persistencia es exclusiva de `okk actualiza bitacora`.
6. Si el agente activo es el Plan de OpenCode, el borrador puede escribirse en la carpeta de planes propia de OpenCode; en implementación, se mantiene en la conversación hasta que `okk actualiza bitacora` lo guarde.
