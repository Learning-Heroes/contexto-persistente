# Contexto persistente

> Material de la sesión **M1.04 · AGENTS.md, .cursor/rules y CLAUDE.md: contexto persistente**.
> Un archivo y tu IA ya conoce el proyecto.

Este repo es una plantilla comentada de los tres formatos que hoy usan los agentes
de código para leer contexto de un proyecto de forma persistente, en vez de que
tengas que repetirlo en cada prompt.

## Quién lee qué

| Archivo | Quién lo lee | Qué es |
|---|---|---|
| [`AGENTS.md`](./AGENTS.md) | Codex, Cursor, Copilot, Jules, Gemini CLI, Zed, Aider, Junie, Devin… (+60.000 repos públicos) | Estándar abierto, Markdown normal, sin campos obligatorios. Hoy lo gobierna la Agentic AI Foundation (Linux Foundation). |
| [`.cursor/rules/`](./.cursor/rules/) | Solo Cursor | Reglas con metadatos (frontmatter): siempre activas, por criterio del agente, por patrón de fichero o a mano. |
| [`CLAUDE.md`](./CLAUDE.md) | Solo Claude Code | Claude Code **no** lee `AGENTS.md` por sí solo. Este repo usa la solución oficial: un `CLAUDE.md` que importa `AGENTS.md` con `@AGENTS.md`. |

En caso de conflicto: el prompt del chat manda sobre todo lo escrito, y entre
archivos gana el más cercano al fichero que se está editando.

## Cómo adaptar esto a tu proyecto

1. Copia `AGENTS.md` a la raíz de tu repo y rellena las cinco secciones
   (visión general, comandos, estilo, testing, seguridad).
2. Si usas Cursor, revisa `.cursor/rules/` y decide qué reglas necesitas
   además de `AGENTS.md` (Cursor también lee `AGENTS.md` directamente).
3. Si usas Claude Code, deja `CLAUDE.md` tal cual (`@AGENTS.md` + lo específico
   de Claude) para no duplicar reglas en dos sitios que se pueden desincronizar.
4. En monorepo, repite `AGENTS.md` por paquete: el agente usa el más cercano
   al fichero que edita.

### Prompt para el primer borrador

Pégalo en tu agente favorito, en la raíz del repo real que quieras documentar:

```
Recorre este repositorio y redacta un AGENTS.md siguiendo estas cinco secciones:
1. Visión general del proyecto (2-3 frases: qué hace, stack, cómo se organiza)
2. Comandos de build y test (los que existan en package.json/Makefile/etc.)
3. Estilo de código (convenciones que no cubra ya el linter)
4. Instrucciones de testing (qué se considera "hecho")
5. Consideraciones de seguridad (zonas sensibles, qué requiere confirmación)
Sé breve y concreto. No inventes comandos que no existan en el repo.
```

Tú corriges y recortas el borrador que salga.

### El ejercicio que convence en cinco minutos

Prueba la misma tarea en dos ramas de un repo real: una sin archivo de contexto
y otra con `AGENTS.md`/`CLAUDE.md` ya escrito. La diferencia en cuántas veces
tienes que repetir contexto es la demo.

## Fuentes

- [agents.md](https://agents.md)
- [cursor.com/docs · Rules](https://cursor.com/docs)
- [docs.claude.com · Claude Code memory](https://docs.claude.com)
