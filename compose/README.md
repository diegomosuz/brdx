# Compose

Los archivos de compose se crean en el **hito 1** (`docs/plan.md`). Esta carpeta ya trae `.env.example` y la carpeta de secretos.

| Archivo | Contenido |
|---|---|
| `docker-compose.yml` | Forma del banco: servicios `cli`, `worker` (4 réplicas), `parser` (3), `render` (1) y `db`, con imágenes por tag y digest, sin `build` |
| `compose.dev.yml` | Superposición de desarrollo: construye las imágenes, monta `config/` del repositorio, el clon del sintético en `/fuente/sintetico` (solo lectura), `salidas/` y `entrada/` locales, y agrega el servicio `dev` con Python 3.14 para pruebas, lint y tipos |
| `.env.example` | Variables del entorno. Copia a `.env` (fuera de Git) |
| `secretos/` | Secretos locales como archivos (fuera de Git) |

Uso previsto en desarrollo, desde la raíz del repositorio (PowerShell o bash, un comando por vez):

```bash
docker compose -f compose/docker-compose.yml -f compose/compose.dev.yml build
docker compose -f compose/docker-compose.yml -f compose/compose.dev.yml up -d
docker compose -f compose/docker-compose.yml -f compose/compose.dev.yml run --rm cli brdx doctor
docker compose -f compose/docker-compose.yml -f compose/compose.dev.yml run --rm dev pytest
```

Reglas (detalle en `.github/instructions/contenedores.instructions.md`):

- Imágenes `linux/amd64`; funciona igual en Windows con Docker Desktop y en la VM Linux.
- Montajes como la sección 2.2 de la guía: `/config` y `/entrada` en solo lectura, `/salidas` con escritura, `/repo` en solo lectura salvo para `brdx sync`, secretos en `/run/secrets`.
- En Docker Desktop, la copia del repositorio vive en el volumen `repo` y no en un montaje de Windows, para no indexar a través del sistema de archivos del host.
- Contenedores sin root, `read_only` donde se pueda, `cap_drop: [ALL]`, `no-new-privileges` y sin puertos publicados.
