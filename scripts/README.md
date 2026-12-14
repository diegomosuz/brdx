# Scripts

Se crean a partir del **hito 1**. Todos corren igual en PowerShell y en bash: se escriben en Python 3.14 o como comandos `docker`. La excepción es `brdx-preflight.sh`, que es bash puro porque corre en el servidor SUSE antes de instalar.

| Script previsto | Qué hace | Hito |
|---|---|---|
| Calidad | `ruff`, `mypy --strict` y `pytest` dentro del contenedor de desarrollo | 1 |
| Construcción | Construye `brdx-py` y `brdx-jvm` para `linux/amd64` | 1 |
| Seguridad | Trivy (vulnerabilidades, secretos y configuración) y SBOM CycloneDX y SPDX de cada imagen, con informes en `docs/seguridad/` | 1 |
| Empaquetado | Arma el paquete de versión de `entrega/` con sumas SHA-256 | 10 |
| `brdx-preflight.sh` | Mide el servidor del banco: SUSE, arquitectura, Docker, compose v2, rootless, permisos, espacio, GitLab y LiteLLM | 10 |

Reglas: herramientas con versión fija y verificada, sin `shell=True`, con tiempo límite, sin secretos en la salida. Detalle en `.github/instructions/seguridad-ci.instructions.md`.
