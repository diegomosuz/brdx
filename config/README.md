# Configuración

Configuración de **desarrollo** con el repositorio sintético (perfil `pwc`). Sirve también de plantilla para la del banco, que vive en `/opt/brdx/config` del servidor y se monta en `/config` dentro de los contenedores.

| Archivo | Qué define |
|---|---|
| `brdx.yaml` | Repositorio y línea base, perfil de visibilidad del índice, codificación, concurrencia, cuota de tokens, retención del seguimiento y política de versiones del BRD |
| `modelos.yaml` | Perfiles `pwc` y `banco`, alias de modelos, red y reintentos |
| `aplicativos.yaml` | Aplicativos y módulos, aplicación madre y código de los IDs (`codigo_id`) |
| `convenciones.yaml` | Convención de nombres (solo apoyo), rutinas TC y de arquitectura, transacciones en comentarios |
| `catalogos.yaml` | Perfil confirmado de los catálogos de `00_catalog` |
| `resoluciones.yaml` | Despacho, llamadas dinámicas, ausentes y despachadores centrales, con justificación |
| `frontera.yaml` | Rutinas técnicas, cajas negras y decisiones de frontera |
| `sinonimos.yaml` | Sinónimos para la búsqueda y el contraste |
| `umbrales.yaml` | Compuertas, precisión, muestra de revisión y umbral de propuestas |
| `prompts/` | Prompts versionados por tarea y familia |

Reglas:

- Sin secretos ni URLs internas. La URL del gateway de PwC se toma de `BRDX_URL_GATEWAY_PWC` en `compose/.env` (fuera de Git) y la clave es el secreto de Docker `llm_api_key`.
- Cada archivo tiene `version:` y lo valida `brdx config check` (código 5 si algo está mal).
- Las entradas de `resoluciones.yaml` y `frontera.yaml` llevan `justificacion`, `autor` y `fecha`.
- Nada de la verdad de base del sintético entra aquí.
- Las claves y los valores son una propuesta del kit: el hito 1 los fija con sus modelos pydantic y, si cambian, se actualiza este ejemplo.
