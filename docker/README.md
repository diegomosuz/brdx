# Imágenes

Los Dockerfiles se crean en el **hito 1** y el parser se integra en el **hito 2** (`docs/plan.md`).

| Archivo | Imagen | Contenido |
|---|---|---|
| `brdx-py.Dockerfile` | `brdx-py` | Python 3.14, la aplicación y sus dependencias fijadas por versión y hash (incluido Z3). Servicios `cli` y `worker` |
| `brdx-jvm.Dockerfile` | `brdx-jvm` | JRE recortado con jlink, el parser COBOL elegido, PlantUML con Smetana y C4-PlantUML, y fuentes con acentos. Servicios `parser` y `render` |

PostgreSQL usa una imagen mínima y endurecida, fijada por digest.

Reglas (detalle en `.github/instructions/contenedores.instructions.md`):

- Multietapa: la etapa de construcción tiene compiladores y herramientas; la final solo lo que ejecuta. Sin compiladores, gestor de paquetes ni, si la base lo permite, shell.
- Base candidata para Python: Docker Hardened Images, Python 3.14 sobre Debian 13 (variante de ejecución en la etapa final y variante de desarrollo solo en la de construcción). Verifica nombre, tag y digest en el catálogo de DHI al implementarlo. No sirve la distroless de Debian 13 (trae Python 3.13) ni Alpine (las ruedas manylinux necesitan glibc).
- Bases y herramientas por digest, nunca `latest`.
- Usuario sin root, telemetría desactivada y nada que se descargue en ejecución.
- Trivy sin HIGH ni CRITICAL, sin exclusiones (`/revision-trivy`), y SBOM en CycloneDX y SPDX.
