---
name: Imágenes Docker y compose
description: Reglas para Dockerfiles, docker compose, secretos, volúmenes y compatibilidad con Windows y Docker Desktop
applyTo: "docker/**, compose/**, **/Dockerfile*, **/*.Dockerfile, **/.dockerignore"
---

# Imágenes y compose

Referencias: "Stack tecnológico, despliegue y seguridad" en [docs/diseno.md](../../docs/diseno.md); secciones 2.1, 2.2 y 2.6 de [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md).

## Imágenes

| Imagen | Contiene | Deja fuera |
|---|---|---|
| `brdx-py` | Python 3.14 sobre base endurecida con glibc (candidata: Docker Hardened Images de Python 3.14 sobre Debian 13, variante de ejecución), la aplicación y sus dependencias con versión y hash, incluido Z3 | Compiladores, gestor de paquetes, herramientas de desarrollo y, si la base lo permite, la shell |
| `brdx-jvm` | JRE recortado con jlink, parser elegido, PlantUML con Smetana y fuentes con acentos | JDK, Maven y Graphviz |
| PostgreSQL | Imagen endurecida y mínima, fijada por digest | Extensiones y utilidades que no se usan |

- Multietapa: la etapa de construcción usa la variante `-dev` o una imagen con herramientas; la final solo copia lo que ejecuta.
- **Base fijada por digest** (`imagen:tag@sha256:...`), con el tag como comentario, y `--platform=linux/amd64`. Nunca `latest`.
- No Alpine para `brdx-py`: las ruedas manylinux (pydantic-core, lxml, psycopg, z3-solver, RapidFuzz...) necesitan glibc.
- Dependencias de Python instaladas con `--require-hashes` desde el lock exportado, sin caché, con bytecode compilado; sin pruebas ni documentación dentro de la imagen.
- Usuario sin privilegios con UID fijo, `WORKDIR` propio y etiquetas OCI (`org.opencontainers.image.version`, `revision`, `created`, `source`) para que `brdx --version` informe versión y digest.
- Healthchecks sin curl ni wget: usan el propio ejecutable (`brdx` o el runtime de Java).
- Después de cambiar una imagen o una dependencia, corre `/revision-trivy`.

## Compose

- `compose/docker-compose.yml`: el del banco. Usa imágenes por tag y digest, **sin `build`**, un solo archivo. El paquete trae además un script equivalente con `docker run` por si docker compose v2 no está disponible.
- `compose/compose.dev.yml`: superposición para desarrollo. Construye desde el código, monta `config/` del repositorio y el clon del sintético en `/fuente/sintetico` en solo lectura, y agrega un servicio `dev` con las herramientas de prueba.
- Servicios y recursos propuestos (se ajustan con `--scale` y con lo que mida `brdx-preflight`): `cli` 0,5 vCPU y 1 GB; `worker` ×4 con 1 vCPU y 3 GB; `parser` ×3 con 2 vCPU y 4 GB; `render` 1 vCPU y 2 GB; `db` 3 vCPU y 16 GB con volumen persistente. Límites con `deploy.resources.limits`.
- Montajes como la sección 2.2 de la guía: `/config` y `/entrada` en solo lectura, `/salidas` con escritura, `/repo` en solo lectura salvo para `brdx sync`, secretos en `/run/secrets`, volumen `db` interno.
- Secretos de Docker como archivos (`compose/secretos/`, fuera de Git): `llm_api_key`, `git_credenciales` y `ca_interna` (opcional). Nunca como variables de entorno con el valor.
- Seguridad: `read_only: true` donde se pueda con `tmpfs` para `/tmp`, `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`, sin `privileged` ni puertos publicados (la CLI se usa con `docker compose run`).
- Red interna para `db`, `parser` y `render`; solo `cli` y `worker` salen hacia Git y el gateway de modelos.

## Windows y Docker Desktop

- Nada de rutas Linux absolutas en `compose.dev.yml`: usa variables de `compose/.env` (copia de `.env.example`, fuera de Git) con rutas relativas.
- Los montajes desde el disco de Windows son lentos con muchos archivos: el repositorio analizado se copia con `brdx sync` a un volumen con nombre (`repo`), no se lee directo del montaje.
- Scripts con LF (lo fija `.gitattributes`); sin enlaces simbólicos; rutas con paréntesis y espacios entre comillas.
- Todo se construye para `linux/amd64`; si `brdx-preflight` mide otra arquitectura en el banco, el mismo proceso genera `linux/arm64`.
