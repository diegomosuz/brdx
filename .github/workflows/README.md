# Workflows de CI

Esta carpeta está vacía a propósito. Los workflows se crean en el **hito 1** (`docs/plan.md`), después de confirmar si el GitHub Enterprise de PwC permite GitHub Actions en la organización y con qué runners.

## Qué debe hacer la CI desde el hito 1

1. `ruff check`, `ruff format --check`, `mypy --strict` y `pytest -m "not volumen and not red"` en Python 3.14.
2. Construir las imágenes `brdx-py` y `brdx-jvm` para `linux/amd64`.
3. Escanear cada imagen con Trivy (vulnerabilidades, secretos y configuración) y fallar si aparece un HIGH o un CRITICAL. Sin `.trivyignore`, sin `--ignore-unfixed`, sin VEX y sin `--skip-*`.
4. Generar el SBOM en CycloneDX y SPDX y guardar los informes como artefactos.

Los mismos pasos existen como scripts en `scripts/`, para correrlos a mano en la VM si Actions no está disponible.

## Reglas para los workflows

- Acciones de terceros fijadas por **SHA completo del commit**, nunca por tag ni por rama, con el tag como comentario.
- Trivy con versión fija y verificada por checksum o firma. No uses las versiones v0.69.4, v0.69.5 ni v0.69.6 ni las acciones de Trivy publicadas durante el incidente de marzo de 2026 (GHSA-69fq-xp46-6x23): revisa el aviso antes de elegir versión.
- Permisos mínimos (`permissions: contents: read` por defecto) y sin secretos en los logs.
- Ningún workflow descarga ni usa el código del banco; solo el repositorio sintético de PwC.
