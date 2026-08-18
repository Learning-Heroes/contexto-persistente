# Proyecto

<!-- 1 · Visión general del proyecto -->
<!-- Qué hace el proyecto, stack principal y cómo está organizado. Dos o tres frases bastan. -->
Describe aquí en 2-3 frases qué es el proyecto, para quién es y el stack principal
(lenguaje, framework, base de datos). Ejemplo:
> App Next.js + TypeScript estricto. Datos en Supabase. Monorepo con pnpm workspaces.

## Comandos

<!-- 2 · Comandos de build y test -->
<!-- Si los listas aquí, el agente los ejecuta e intenta dejarlos en verde antes de terminar. -->
- Instalar dependencias: `pnpm install`
- Desarrollo local: `pnpm dev`
- Build: `pnpm build`
- Tests: `pnpm test` ← deben pasar antes de decir que algo está terminado
- Lint: `pnpm lint`

## Estilo de código

<!-- 3 · Estilo de código -->
<!-- Convenciones que no cubre el linter/formatter, o que quieres remarcar. -->
- Componentes en PascalCase, uno por fichero
- Nada de `any`: si dudas, define el tipo
- Los textos van a i18n, nunca escritos directamente en el JSX
- Imports absolutos desde `src/`, no relativos con `../../..`

## Instrucciones de testing

<!-- 4 · Instrucciones de testing -->
<!-- Qué probar, cómo, y qué se considera "hecho". -->
- Cada función pública nueva necesita un test
- Los tests viven junto al fichero que prueban: `foo.ts` → `foo.test.ts`
- No mockees la base de datos en los tests de integración

## Seguridad

<!-- 5 · Consideraciones de seguridad -->
<!-- Zonas sensibles, cosas que requieren confirmación antes de tocarlas. -->
- No toques `/migrations` ni el esquema de base de datos sin preguntar antes
- No añadas dependencias nuevas sin proponerlo primero
- No commitees secretos ni archivos `.env`

---

<!--
  Notas de uso de este archivo (bórralas cuando lo adaptes a tu proyecto real):
  - Va en la raíz del repo. Es Markdown normal: ningún campo es obligatorio.
  - En monorepo: un AGENTS.md por paquete. El agente usa el más cercano al fichero
    que está editando, y ese gana.
  - Es documentación viva: actualízalo cuando cambien comandos, convenciones o riesgos.
  - Lo leen Codex, Cursor, Copilot, Jules, Gemini CLI, Zed, Aider, Junie, Devin y otros.
  - Claude Code NO lo lee por sí solo: ver CLAUDE.md en este mismo repo.
-->
