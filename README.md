# okk-init-skill

Sistema de gobernanza para proyectos con **Obsidian wiki-links** y protocolo **KISS** (Keep It Simple, Stupid).

## Comandos

- \okk init\ — inicializa gobernanza en el proyecto actual
- \okk chat\ — registra una conversación/idea
- \okk plan\ — crea o muestra el plan actual
- \okk sigamos\ / \okk seguimos\ / \okk go\ / \okk gogogo!\ — avanza el plan
- \okk sync\ — sincroniza notas y enlaces
- \okk status\ — muestra el estado de la gobernanza
- \okk commit\ — guarda cambios en los planes
- \okk push\ — publica los planes
- \okk fin\ — cierra el ciclo de gobernanza

También acepta cadenas compuestas con \+\, por ejemplo:

\\\
okk log + commit + gogogo!
\\\

## Estructura

Los planes se persisten en \docs/planes/\ con frontmatter y enlaces wiki \[[Nota]]\ para integrarse con Obsidian.

## Estado

🚧 Repo inicial creado. Próximo paso: migrar la versión antigua de \okk-init\ y aplicar mejoras de parsing, persistencia, wiki-links y UX.
