# Seguridad: informes de Trivy y SBOM

Aquí quedan los informes de seguridad de cada hito que cambia imágenes (`hito-NN/`) y de cada versión publicada (`vX.Y.Z/`).

| Archivo | Contenido |
|---|---|
| `trivy-<imagen>.json` y `.txt` | Vulnerabilidades, secretos y configuración, con la versión de Trivy y la fecha de su base |
| `sbom-<imagen>.cdx.json` | SBOM en CycloneDX |
| `sbom-<imagen>.spdx.json` | SBOM en SPDX |
| `resumen.md` | Imagen, digest, base usada, hallazgos por severidad y qué se cambió para llegar a cero |

Reglas:

- Criterio: 0 HIGH y 0 CRITICAL, sin `.trivyignore`, sin `--ignore-unfixed`, sin VEX y sin `--skip-*`.
- Los informes no deben contener secretos, URLs internas ni hostnames reales; revísalos antes de versionarlos.
- PwC conserva los informes de cada versión y los entrega cuando el banco los pide; el banco escanea aparte con su propio Trivy.
