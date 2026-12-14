# Cómo trabajar con GitHub Copilot en este repositorio

Este repositorio trae un kit para GitHub Copilot en VS Code: instrucciones generales, instrucciones por área, prompts reutilizables y dos agentes. Con eso, Copilot conoce las reglas del proyecto, el plan de la fase 0, el diseño y la guía de la CLI sin que tengas que repetirlos en cada chat.

## Requisitos

- VS Code reciente con la extensión **GitHub Copilot Chat** y la licencia de Copilot de PwC. Los agentes personalizados (`.agent.md`) y el campo `agent` de los prompts llegaron a VS Code a fines de 2025; si tu versión es anterior, mira "Solución de problemas".
- Modo agente habilitado. Si no aparece, puede estar desactivado por la política de Copilot de la organización: consúltalo con quien administra Copilot en PwC.
- Las extensiones recomendadas de `.vscode/extensions.json` (VS Code las ofrece al abrir la carpeta).
- El repositorio sintético clonado **fuera** de esta carpeta ([sintetico.md](sintetico.md)).

## Qué carga Copilot y cuándo

| Archivo | Cuándo se usa |
|---|---|
| `.github/copilot-instructions.md` | En todas las conversaciones del espacio de trabajo: reglas no negociables, mapa del repositorio, convenciones y forma de trabajar |
| `.github/instructions/*.instructions.md` | Automáticamente, cuando el archivo que se edita o se adjunta coincide con su `applyTo` |
| `.github/prompts/*.prompt.md` | Cuando escribes `/nombre` en el chat |
| `.github/agents/*.agent.md` | Cuando eliges el agente en el selector de agentes del chat |
| `.vscode/settings.json` | Activa las instrucciones, el formato de los commits y las herramientas de Python |

En cada respuesta, la lista **Referencias** muestra qué instrucciones se aplicaron. Si falta alguna, adjunta el archivo con `#file` o revisa "Solución de problemas".

### Instrucciones por área

| Archivo | Se aplica a |
|---|---|
| `python.instructions.md` | `src/**/*.py`, `tests/**/*.py`, `bench/**/*.py`, `scripts/**/*.py` |
| `cli.instructions.md` | `src/brdx/cli/**` |
| `cobol-indice-analisis.instructions.md` | `src/brdx/indice/**`, `ri/**`, `analisis/**`, `perimetro/**`, `fuentes/**` y `jvm/parser/**` |
| `ia.instructions.md` | `src/brdx/ia/**`, `config/prompts/**` |
| `brd.instructions.md` | `src/brdx/brd/**`, `src/brdx/informes/**`, `plantillas/**` |
| `db.instructions.md` | `db/**`, `src/brdx/db/**`, `src/brdx/cola/**`, `src/brdx/seguimiento/**` |
| `config.instructions.md` | `config/**` |
| `pruebas.instructions.md` | `tests/**` |
| `casos-cobol.instructions.md` | `tests/casos_cobol/**` |
| `bench-evaluador.instructions.md` | `bench/**`, `src/brdx_bench/**` |
| `java.instructions.md` | `jvm/**` |
| `contenedores.instructions.md` | `docker/**`, `compose/**`, Dockerfiles y `.dockerignore` |
| `seguridad-ci.instructions.md` | `.github/workflows/**`, `scripts/**`, `entrega/**`, `docs/seguridad/**` |
| `docs.instructions.md` | `docs/**/*.md`, los `README.md` y `CHANGELOG.md` |

### Prompts

| Prompt | Para qué |
|---|---|
| `/planificar-hito` | Plan detallado de un hito, sin editar archivos |
| `/implementar-hito` | Implementa un hito o una parte, con pruebas y evidencia |
| `/cerrar-hito` | Verifica cada criterio de aceptación y escribe `docs/hitos/hito-NN.md` |
| `/nuevo-comando` | Implementa un comando de la CLI tal como lo define la guía |
| `/test-verdad-de-base` | Agrega o amplía una métrica del evaluador |
| `/caso-cobol` | Crea un paquete COBOL propio con resultado esperado |
| `/comparativa-parsers` | Comparativa ProLeap y Che4z del hito 2 y registro de la decisión |
| `/prompt-modelo` | Crea o ajusta un prompt versionado con su esquema y su medición |
| `/migracion-db` | Crea una migración de PostgreSQL con su prueba |
| `/nueva-dependencia` | Evalúa una dependencia antes de agregarla |
| `/revision-trivy` | Escanea las imágenes y propone correcciones sin exclusiones |
| `/revisar-nunca-falla` | Busca caminos que puedan cortar una corrida |
| `/diagnosticar-pendiente` | Reproduce y corrige un pendiente con un caso anonimizado |
| `/medir-bench` | Corre el banco de pruebas y explica las diferencias con la referencia |
| `/revisar-cambios` | Revisa los cambios pendientes, sin editar archivos |

### Agentes

| Agente | Herramientas | Uso |
|---|---|---|
| `planificador` | Solo lectura y búsqueda | Planifica sin tocar archivos. Su botón **Implementar el plan** pasa el plan al agente |
| `revisor` | Solo lectura y búsqueda | Revisa un diff contra las reglas. Su botón **Corregir hallazgos** pasa los hallazgos al agente |

## Flujo recomendado para cada hito

1. Abre un chat nuevo en modo agente y ejecuta `/planificar-hito 1` (o elige el agente `planificador`). Ajusta el plan conversando hasta que te convenza.
2. Ejecuta `/implementar-hito 1`, o usa el botón **Implementar el plan**. Revisa cada cambio antes de aceptarlo y deja que corra las pruebas.
3. Antes de cada commit, ejecuta `/revisar-cambios` (o el agente `revisor` con `#changes`). Corrige lo bloqueante.
4. Haz commit con Conventional Commits en español; el botón de generar mensaje de commit ya usa ese formato.
5. Cuando todos los criterios estén cumplidos, ejecuta `/cerrar-hito 1`.

## Buenas prácticas

- Un hito o una tarea por chat. Cuando cambies de tema, abre un chat nuevo: el contexto largo empeora las respuestas.
- Adjunta lo que importa (`#file`, una selección o `#changes`) en lugar de pegar textos largos.
- Pide planes cortos y pasos pequeños que dejen las pruebas en verde.
- Lee los comandos de terminal antes de aprobarlos. El agente debe ejecutar uno por vez y sin `&&`, para que funcionen en PowerShell y en bash.
- **Nunca** pegues en el chat código real del banco, claves, tokens ni URLs internas. Para un problema del banco, usa la reproducción anonimizada del paquete de mejora.
- Si Copilot propone algo que contradice el plan o el diseño, pídele que lo registre en `docs/decisiones/` en lugar de aceptarlo en silencio.

## Solución de problemas

| Síntoma | Qué revisar |
|---|---|
| Las instrucciones no aparecen en **Referencias** | Que `github.copilot.chat.codeGeneration.useInstructionFiles` esté activo (lo está en `.vscode/settings.json`) y que abriste la carpeta raíz del repositorio, no una subcarpeta |
| Una instrucción por área no se aplica | Que el archivo que editas coincida con su `applyTo`; si no, adjúntala con `#file` |
| `/implementar-hito` no aparece | Escribe `/` en el chat para ver los prompts; los archivos deben estar en `.github/prompts/` y terminar en `.prompt.md` |
| El prompt corre en modo "pregunta" y no edita | Tu versión de VS Code no reconoce el campo `agent`: actualiza VS Code o cambia `agent: agent` por `mode: agent` en los prompts |
| No aparecen los agentes `planificador` y `revisor` | Tu versión usa los modos de chat anteriores: actualiza VS Code o copia los archivos a `.github/chatmodes/` con la extensión `.chatmode.md` |
| Quieres ver exactamente qué recibió el modelo | Comando **Developer: Show Chat Debug View** |
