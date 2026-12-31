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
