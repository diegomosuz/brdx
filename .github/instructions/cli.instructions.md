---
name: CLI de brdx
description: Cómo implementar comandos de la CLI brdx según la guía docs/brdx-cli-modulos.md
applyTo: "src/brdx/cli/**"
---

# CLI de brdx

La especificación es [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md). Implementa cada comando tal como está ahí: nombre, subcomandos, opciones, valores posibles, valores por defecto, salidas y códigos de salida. Si hace falta algo que la guía no dice, no lo inventes: propón el cambio y regístralo en `docs/decisiones/`.

## Forma de los comandos

- **Typer** para comandos, ayuda y autocompletado. Un módulo por grupo de comandos (`doctor`, `models`, `bench`, `sync`, `index`, `sources`, `discover`, `run`, `scope`, `analyze`, `extract`, `verify`, `review`, `build`, `validate`, `status`, `track`, `logs`, `cancel`, `improve`, `diff`, `config`).
- Opciones en español y en kebab-case, como en la guía: `--solo-pendientes`, `--lista-revisada`, `--umbral-propuesta`. Los valores que acepta cada opción se validan con `StrEnum` o con tipos estrictos, y un valor inválido termina con código 2 sin ejecutar nada.
- Opciones globales de la sección 2.3 en todos los comandos (`--perfil`, `--commit`, `--config`, `--salida`, `--detach`, `--json`, `--verbose`, `--quiet`, `--version`), con la precedencia opción, variable de entorno (`BRDX_PERFIL`, `BRDX_CONFIG`, `BRDX_SALIDA`), archivo de configuración y valor interno. Las que no aplican a un comando se ignoran con un aviso.
- `--json` produce una salida estable y documentada (modelo pydantic), sin texto adicional en stdout; los mensajes para personas van a stderr en ese modo.
- `--detach` solo en comandos largos: encola, devuelve el ID de la corrida (`C-NNNN`) y termina con 0.

## Qué hace la CLI y qué no

- La CLI **no hace el trabajo pesado**: registra la corrida, encola tareas en PostgreSQL y sigue el avance. Un Ctrl+C o un corte de SSH solo desconectan la consola; para detener se usa `brdx cancel`.
- Excepciones: `doctor`, `config`, `sources`, `sync` y las consultas (`status`, `track`, `discover show`, `scope show`) corren en el contenedor `cli`.
- Cada corrida tiene un ID único de la secuencia `C-NNNN`, un tipo (`indice`, `sondeo`, `bench`, `descubrimiento`, `contraste`, `extraccion`) y su carpeta de salida con `corrida.json` (resumen y huella de la configuración). Nada se sobrescribe.
- Las rutas de salida siguen la sección 2.5 (`/salidas/index/<commit>/C-NNNN/`, `/salidas/funcionalidades/<ID>/C-NNNN/`, etc.).

## Códigos de salida (sección 2.7)

| Código | Cuándo |
|---|---|
| 0 | Terminó y cumple, o la corrida quedó en cola con `--detach` |
| 1 | Error interno de la CLI (la corrida, si empezó, queda con su punto de control) |
| 2 | Uso incorrecto: opción o valor inválido |
| 3 | Terminó con pendientes o advertencias (BRD borrador, filas rechazadas, métricas del bench por debajo) |
| 4 | En pausa: no se pudo leer el repositorio o la base |
| 5 | Configuración inválida |
| 6 | Falló un chequeo de `doctor` o de `brdx-preflight` |

Un problema del código analizado, de un modelo o de una fuente faltante nunca produce el código 1: es un pendiente y el código es 3.

## Mensajes

- En español neutro, breves y accionables: qué pasó, dónde y qué hacer. Por ejemplo: `config/umbrales.yaml: la clave compuertas.parseo debe ser un porcentaje entre 0 y 100 (se leyó "cien").`
- Sin trazas de pila en la consola salvo con `--verbose`; la traza completa queda en el seguimiento y en los logs.
- Tablas alineadas como en los ejemplos de la guía; números con separador de miles con punto y decimales con coma en los textos para personas, y formato estándar en `--json`.

## Pruebas de cada comando

- `typer.testing.CliRunner` para cada opción, cada valor inválido (código 2), configuración inválida (código 5) y el caso con pendientes (código 3).
- Prueba del contrato de `--json` contra su modelo.
- Prueba de que el comando registra su corrida y sus eventos de seguimiento.
