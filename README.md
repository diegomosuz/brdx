# brdx

Extractor de reglas de negocio del core bancario Altamira (COBOL) a BRD en Word, un documento por funcionalidad, con cada regla anclada a commit, archivo y líneas. `brdx` es un nombre provisional.

**Estado:** fase 0, hito 1 sin empezar. El avance se registra en [docs/plan.md](docs/plan.md).

## Qué es

Una aplicación de línea de comandos empaquetada en Docker que corre en un servidor del banco sin Internet, operada por SSH. Sobre el mismo índice del repositorio ofrece dos capacidades:

- **Descubrimiento** por aplicativo (`brdx discover`): inventario de funcionalidades desde el código, contraste con la documentación del banco y catálogo validado con los analistas.
- **Extracción** por funcionalidad (`brdx run`): perímetro, análisis, reglas, verificación de cobertura y BRD en `.docx` con la plantilla de ICBC. Nunca se corta: si falta algo, el BRD sale como borrador con su informe de cobertura.

La fase 0 se construye en PwC contra un repositorio sintético con la misma estructura y escala que el real (60 M de líneas) y con el gateway de GenAI de PwC.

## Qué trae este repositorio hoy

Todavía no hay código: hay un esqueleto y lo necesario para construirlo con GitHub Copilot siguiendo el plan.

- Documentación: [plan de la fase 0](docs/plan.md), [diseño](docs/diseno.md), [guía de la CLI](docs/brdx-cli-modulos.md), [repositorio sintético](docs/sintetico.md), [plantilla BRD](docs/plantilla-brd.md), [glosario](docs/glosario.md) y [decisiones](docs/decisiones/README.md).
- Kit de Copilot: [instrucciones generales](.github/copilot-instructions.md), instrucciones por área, prompts y agentes ([cómo usarlo](docs/copilot.md)).
- Configuración de ejemplo para el sintético en `config/`, sin URLs internas ni claves.
- La plantilla BRD de ICBC en PDF (`plantillas/fuente/`), que se reconstruye en Word en el hito 8.

El repositorio debe ser **privado**: contiene la plantilla de ICBC y documentación del proyecto.

## Requisitos

- Git y acceso al GitHub Enterprise de PwC.
- VS Code con GitHub Copilot Chat en modo agente.
- Docker Desktop con WSL 2 (Windows) o Docker Engine con docker compose v2 (VM Linux).
- Python 3.14 local es opcional: las pruebas, el linter y el chequeo de tipos corren en el contenedor de desarrollo.

## Primeros pasos

Los comandos funcionan en PowerShell y en bash; ejecútalos de a uno.

1. Descomprime el kit en tu carpeta de trabajo. Queda la carpeta `brdx/`.
2. Crea un repositorio privado vacío en el GHE de PwC y sube el kit (reemplaza la URL):

   ```bash
   cd brdx
   git init -b main
   git add .
   git commit -m "chore: esqueleto inicial y kit de Copilot de la fase 0"
   git remote add origin https://github.com/<organizacion>/<repositorio>.git
   git push -u origin main
   ```

3. Clona el repositorio sintético **al lado** de `brdx/` y verifica su contenido ([detalle](docs/sintetico.md)):

   ```bash
   cd ..
   git clone -c core.autocrlf=false https://github.com/pwc-ar-adv-ai/mainframe-legacy-code.git
   git -C mainframe-legacy-code rev-parse "HEAD^{tree}"
   ```

   Debe imprimir `b52b418de653311dd502614d39c14542ab2f93ab`. Si no, avisa antes de medir nada.

4. Prepara el entorno local, que no se versiona: copia `compose/.env.example` a `compose/.env`, completa `BRDX_URL_GATEWAY_PWC` y crea `compose/secretos/llm_api_key` con la clave del gateway ([cómo](compose/secretos/README.md)).
5. Abre la carpeta `brdx/` en VS Code y acepta las extensiones recomendadas.
6. En Copilot Chat, en modo agente, ejecuta `/planificar-hito 1`, ajusta el plan y después `/implementar-hito 1`.

## Cómo se trabaja

Cada hito sigue el mismo ciclo: planificar (`/planificar-hito`), implementar (`/implementar-hito`), revisar antes de cada commit (`/revisar-cambios`) y cerrar con evidencia (`/cerrar-hito`). Los commits siguen Conventional Commits en español, por ejemplo `feat(indice): resolver COPY por miembro en todo el repositorio`. Todo el detalle está en [docs/copilot.md](docs/copilot.md).

## Estructura

```text
brdx/
├── .github/            kit de Copilot: instrucciones, prompts, agentes y (desde el hito 1) workflows
├── .vscode/            ajustes y extensiones recomendadas
├── src/brdx/           aplicación Python 3.14 (CLI y worker)
├── src/brdx_bench/     evaluador contra la verdad de base; la aplicación nunca lo importa
├── tests/              unit, integracion, e2e, fallas y casos_cobol
├── bench/              catálogos simulados, ajustes y referencias del banco de pruebas
├── jvm/                parser COBOL, render de diagramas y comparativa de parsers (imagen brdx-jvm)
├── db/                 migraciones de PostgreSQL
├── docker/             Dockerfiles de brdx-py y brdx-jvm
├── compose/            compose del banco y de desarrollo, .env.example y secretos locales
├── config/             configuración de desarrollo (perfil pwc) y prompts versionados
├── plantillas/         plantilla BRD de ICBC (PDF) y, desde el hito 8, la plantilla Word
├── scripts/            calidad, construcción, Trivy, SBOM, empaquetado y brdx-preflight
├── entrega/            estructura del paquete de versión para el SFTP
└── docs/               plan, diseño, guía de la CLI, sintético, plantilla, glosario, decisiones, hitos y seguridad
```

## Reglas que no se negocian

Python 3.14; Docker Compose con imágenes `linux/amd64` que funcionan igual en Windows y en Linux; sin Internet en ejecución; nunca falla y siempre informa la cobertura; Trivy sin HIGH ni CRITICAL y sin exclusiones; BRD en español y `.docx`; determinista primero y sin evidencia no hay regla; lo que depende del banco es configuración. La lista completa está en [.github/copilot-instructions.md](.github/copilot-instructions.md).

## Seguridad

- Nunca se versionan claves, tokens, URLs internas ni hostnames reales: van en `compose/.env` y `compose/secretos/`, que están en `.gitignore`.
- Ningún código del banco entra a este repositorio, a una imagen ni al chat de Copilot. Los problemas del banco llegan como reproducciones anonimizadas.
- El perfil `pwc` solo acepta el repositorio sintético.
