# Trabajo con agentes

Aplica cuando los agentes de `assets/agents/` están instalados y el agente activo es `orquestador`. Con cualquier otro agente, ignora este archivo.

## Quién hace qué

| Trabajo | Agente |
|---|---|
| Comandos okk, gobernanza (`progress.md`, `history.md`, planes), commit y push | `orquestador` |
| Código de una tarea | `implementador` |
| Verificación con tests | `tester` |
| Revisión de cambios grandes o delicados | `revisor` |

## En `okk sigamos`

1. El orquestador toma la siguiente tarea del checklist o del plan activo.
2. La delega con objetivo, criterios de aceptación y rutas. Los subagentes no leen la gobernanza completa.
3. Con la tarea verificada, el orquestador marca `[x]` y anota la verificación en `progress.md`.
4. Si tras 3 vueltas no pasa, detiene el auto-avance y consulta al usuario.

Los subagentes no editan archivos de gobernanza ni ejecutan comandos okk.
