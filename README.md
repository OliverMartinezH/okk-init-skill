# okk-init-skill

Sistema de gobernanza para proyectos con **Obsidian wiki-links** y protocolo **KISS** (Keep It Simple, Stupid).

## Comandos

- okk init — inicializa gobernanza en el proyecto actual
- okk chat — registra una conversación/idea
- okk plan — crea o muestra el plan actual (borrador, no persiste)
- okk sigamos / okk seguimos / okk go / okk gogogo! — avanza el plan
- okk actualiza bitacora / okk log — persiste planes y decisiones en docs/planes/
- okk sync — sincroniza notas y enlaces
- okk status — muestra el estado de la gobernanza
- okk commit — guarda cambios en git
- okk push — publica los planes a remoto
- okk fin — cierra el ciclo de gobernanza

## Cadenas compuestas

Acepta varias órdenes en un mismo mensaje separadas por +:

`
okk log + commit + gogogo!
okk status + sync
okk log + push
`

## Mejoras incluidas

- **Parsing robusto:** normalización de entrada, alias case-insensitive, --help, validación temprana con sugerencias
- **Persistencia con frontmatter:** planes en docs/planes/<slug>.md con YAML frontmatter (estado, fecha, rama, contexto, tags)
- **Idempotencia:** okk init y okk actualiza bitacora no duplican si la gobernanza ya existe
- **Integración Obsidian:** wiki-links [[Nota]], backlinks automáticos, exportación JSON para gráfico
- **UX en español:** prefijos visuales [OK], [!], [✗], progreso paso a paso, confirmaciones destructivas, modo --verbose

## Estructura

Los planes se persisten en docs/planes/ con frontmatter y enlaces wiki [[Nota]] para integrarse con Obsidian.

## Estado

✅ Versión instalada migrada al repositorio con las 4 mejoras de mayor valor aplicadas.

