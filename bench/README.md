# Datos del banco de pruebas

| Carpeta | Contenido |
|---|---|
| `catalogos_simulados/` | Catálogos de funcionalidades armados desde la lista de referencia con 12 alteraciones conocidas (quitadas, renombradas con sinónimos, unidas, separadas y una inexistente), en `.docx`, `.pdf` y `.xlsx`, para medir el contraste (hito 6) |
| `esperados/` | `ajustes.yaml`: diferencias con la verdad de base explicadas por errores del sintético, cada una con su evidencia y justificación |
| `referencias/` | `<version>/<perfil>.json`: métricas de referencia de cada versión. Una caída frente a la referencia impide publicar |

El evaluador vive en `src/brdx_bench/`. La verdad de base se lee del clon del sintético; aquí no se copia.
