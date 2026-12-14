# Secretos locales

Esta carpeta guarda los secretos de Docker del entorno de desarrollo, uno por archivo. **Nada de esta carpeta se versiona** salvo este README (`.gitignore`).

| Archivo | Contenido | Cuándo hace falta |
|---|---|---|
| `llm_api_key` | Clave del gateway de GenAI de PwC | Para `brdx models probe` y todo lo que use modelos (desde el hito 4) |
| `git_credenciales` | Token de solo lectura del GHE de PwC | Solo si `brdx sync` clona desde el GHE en lugar de copiar el clon local |
| `ca_interna` | Certificados de la CA interna en PEM | Solo si el gateway usa certificados internos |

- Crea cada archivo con un editor y pega solo el valor. brdx recorta espacios y saltos de línea al leer un secreto.
- No escribas la clave en la línea de comandos (queda en el historial), en `compose/.env`, en la configuración ni en el chat de Copilot.
- Dentro de los contenedores, los secretos quedan en `/run/secrets/<nombre>`.
