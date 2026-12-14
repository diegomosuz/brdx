---
name: Configuración montada
description: Reglas para los archivos YAML de config/ (supuestos del banco, perfiles de modelos, umbrales) y su validación
applyTo: "config/**"
---

# Configuración

Todo lo que depende del banco o de lo que no se confirmó es configuración montada, no código. Cambiarla en el servidor no requiere una imagen nueva ni otro escaneo de Trivy, y cada corrida registra la huella de la configuración con que corrió.

| Archivo | Qué define |
|---|---|
| `brdx.yaml` | Repositorio y línea base, perfil de visibilidad del índice, páginas de códigos, concurrencia, cuota de tokens, retención del seguimiento y política de versiones del BRD |
| `modelos.yaml` | Perfiles `pwc` y `banco`: URL, nombre del secreto de la clave, repositorios aceptados, alias `clasificador`, `redactor` y `verificador`, red y reintentos |
| `aplicativos.yaml` | Aplicativos y módulos: código, carpeta, nombre, `codigo_id` para los IDs y aplicación madre |
| `convenciones.yaml` | Convención de nombres (solo apoyo) y patrones de rutinas TC y de arquitectura |
| `catalogos.yaml` | Perfil de cada catálogo de `00_catalog`: qué columna es transacción, programa, copybook, campo o error |
| `resoluciones.yaml` | Despacho, llamadas dinámicas, copybooks o PROCs ausentes y despachadores centrales, con justificación, autor y fecha |
| `frontera.yaml` | Rutinas técnicas confirmadas, cajas negras con su contrato y decisiones de frontera |
| `sinonimos.yaml` | Sinónimos funcionales y técnicos para la búsqueda léxica y el contraste |
| `umbrales.yaml` | Compuertas, precisión objetivo, muestra de revisión, umbral de propuestas y confianza mínima |
| `prompts/` | Prompts versionados por tarea y familia de modelo |

## Reglas

- Cada archivo tiene `version:` y un modelo pydantic que lo valida; `brdx config check` falla con código 5 y un mensaje que dice archivo, clave y motivo.
- Claves en español y en `snake_case`; cada clave documentada con un comentario corto.
- **Nunca** secretos ni URLs internas: la clave se referencia por el nombre del secreto de Docker y las URLs van como marcador (`https://<gateway-genai-pwc>`) o como `${VARIABLE}` que se resuelve desde el entorno (`compose/.env`, fuera de Git).
- La configuración de este repositorio es la de desarrollo con el sintético (perfil `pwc`) y sirve de plantilla para la del banco, que vive en `/opt/brdx/config` del servidor.
- Las entradas de `resoluciones.yaml` y `frontera.yaml` llevan siempre `justificacion`, `autor` y `fecha`; sin ellas la configuración no valida.
- Nada de la verdad de base del sintético entra a la configuración (ni nombres de casos esperados ni resultados).
- `codigo_id` de los módulos de BG(1) está pendiente de decisión (código del módulo o de la madre): la configuración tiene que permitir ambas sin tocar código.
