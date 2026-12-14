---
name: Seguridad, CI y empaquetado
description: Trivy sin HIGH ni CRITICAL y sin exclusiones, SBOM, CI reproducible, scripts y paquete de versión para el SFTP
applyTo: ".github/workflows/**, scripts/**, entrega/**, docs/seguridad/**"
---

# Seguridad, CI y empaquetado

Referencias: "Construcción en la VM de PwC y entrega por SFTP" y "Seguridad" en [docs/diseno.md](../../docs/diseno.md); sección 3.1 (`brdx-preflight`) de [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md).

## Trivy

- Criterio de entrega: **cero HIGH y cero CRITICAL sin exclusiones** en cada imagen. Prohibido `.trivyignore`, `--ignore-unfixed`, VEX, `--skip-files` o `--skip-dirs` para esconder hallazgos y bajar la severidad por configuración. Si aparece algo, se cambia la base, la dependencia o el componente.
- Escanea las imágenes **exportadas** con `docker save` (`trivy image --input <archivo>.tar`), igual que las va a escanear el banco, con los escáneres de vulnerabilidades y secretos; los Dockerfiles y el compose con `trivy config`; y el repositorio con `trivy fs --scanners secret`.
- Usa `--severity HIGH,CRITICAL --exit-code 1` para el corte, y guarda además el informe completo (todas las severidades) en JSON y en tabla.
- Cada informe registra la versión de Trivy y la fecha de la base de vulnerabilidades. Se reescanea justo antes de publicar.
- **Versión de Trivy fijada** y verificada (sumas o firma con cosign), nunca `latest`. En marzo de 2026 hubo un compromiso de la cadena de suministro de Trivy (GHSA-69fq-xp46-6x23): no uses las versiones v0.69.4, v0.69.5 ni v0.69.6, y si usas GitHub Actions de Trivy, fíjalas por SHA completo de commit.
- Los informes de cada versión se guardan en `docs/seguridad/<version>/` y viajan en el paquete.

## SBOM y firma

- SBOM en CycloneDX y en SPDX para cada imagen, generados en la CI y guardados con la versión.
- Firma de las imágenes (cosign) preparada por si el banco la pide; la clave nunca se versiona.

## CI

- Un único punto de entrada reproducible que corre en contenedores, en la VM y en Windows con Docker Desktop: lint, tipos, pruebas unitarias y de integración, construcción de imágenes, Trivy, SBOM y el bench del núcleo del sintético.
- Si la organización de GitHub de PwC habilita Actions, el workflow llama a ese mismo punto de entrada. Acciones fijadas por SHA completo de commit, `permissions` mínimos, sin secretos en los logs y sin `pull_request_target`.
- La CI nunca usa el gateway real de modelos salvo un job manual explícito.

## Scripts

- `bash` con `set -euo pipefail` para la VM Linux; un equivalente en PowerShell solo cuando haga falta en Windows. Finales de línea LF.
- `brdx-preflight.sh` es **sh POSIX sin dependencias**: no usa bash ni herramientas que no estén en un SUSE base; mide sin cambiar nada; cada chequeo sale `OK`, `ADVERTENCIA` o `FALLA` con la acción sugerida; códigos 0, 3 o 6. Verifícalo con `sh -n` y shellcheck.
- Ningún script contiene secretos, hostnames internos ni rutas de un usuario.

## Paquete de versión para el SFTP

Un paquete numerado por versión con: imágenes exportadas con `docker save`, `docker-compose.yml`, script equivalente sin compose, migraciones, SBOM CycloneDX y SPDX, informes de Trivy con versión y fecha de la base, notas de versión, banco de pruebas con su referencia, firma opcional y `SHA256SUMS`. Ver `entrega/README.md`.
