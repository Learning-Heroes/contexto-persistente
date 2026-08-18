@AGENTS.md

<!--
  Claude Code lee CLAUDE.md y no lee AGENTS.md por sí solo.
  La solución oficial (Anthropic): un CLAUDE.md de una línea que importa AGENTS.md
  con @AGENTS.md, y debajo solo lo específico de Claude Code.
  Evita mantener dos archivos con las mismas reglas duplicadas y desincronizadas.
-->

## Específico de Claude Code

- Usa `/init` para regenerar sugerencias si este archivo queda desactualizado.
- Mantén este archivo por debajo de 200 líneas: cuanto más largo, más contexto
  gasta y menos caso hace.
- Si necesitas partir reglas por tema o carpeta, usa `.claude/rules/*.md` con
  `paths:` en el frontmatter para que cada regla cargue solo con los ficheros
  que encajan.
