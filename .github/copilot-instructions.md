# Instrucciones para GitHub Copilot en brdx

Responde siempre en español neutro y trata al usuario de «tú», sin voseo ni regionalismos. El código, los comentarios, los mensajes de la CLI, los informes y la documentación también van en español, salvo los nombres que imponen las librerías, los estándares o la plantilla del banco.

## Qué es brdx

brdx (nombre provisional) es una aplicación de línea de comandos, empaquetada en Docker, que analiza el código COBOL del core bancario Altamira de ICBC (unos 60 millones de líneas, organizadas por aplicativo de dos letras) y genera un BRD en Word (.docx, en español) por funcionalidad, según la plantilla de ICBC, con cada regla de negocio anclada a commit, archivo y líneas.

Tiene dos capacidades sobre el mismo índice del repositorio:

- **Descubrimiento** (`brdx discover`, módulos 2 a 4): por aplicativo, arma el inventario de funcionalidades desde el código, lo contrasta con el catálogo del banco y deja un catálogo validado por los analistas.
- **Extracción** (`brdx run`, módulos 5 y 6): por funcionalidad, recorre siete pasos (indexar, delimitar el perímetro, analizar, extraer, verificar, generar el BRD y registrar validaciones) y produce el BRD, el informe de cobertura y los anexos.

Estamos en la **fase 0**: se construye en PwC sin el código del banco, contra un repositorio sintético con la misma estructura y escala (60 M de líneas) y contra su verdad de base del aplicativo BG (cuentas). Después se instala en un servidor SUSE del banco, sin Internet, operado solo por SSH.

## Documentos que mandan

Antes de diseñar o implementar, lee la parte que corresponda. Si el código y estos documentos no coinciden, ganan los documentos; si un documento está mal o incompleto, dilo y propón el cambio en vez de apartarte en silencio.

| Documento | Para qué sirve |
|---|---|
| [docs/plan.md](../docs/plan.md) | Hitos de la fase 0, alcance, criterios de aceptación y estado. Define qué se hace y en qué orden |
| [docs/diseno.md](../docs/diseno.md) | Arquitectura, principios, pipeline, cobertura, trazabilidad, stack, despliegue y seguridad |
| [docs/brdx-cli-modulos.md](../docs/brdx-cli-modulos.md) | Especificación de la CLI: comandos, opciones, valores, salidas, configuración, IDs, estados y códigos de salida |
| [docs/sintetico.md](../docs/sintetico.md) | Repositorio sintético: dónde está, qué puede leer el extractor y qué es verdad de base |
| [docs/plantilla-brd.md](../docs/plantilla-brd.md) | Secciones, tablas y nomenclatura que exige la plantilla BRD de ICBC |
| [docs/decisiones/README.md](../docs/decisiones/README.md) | Decisiones tomadas y pendientes |
| [docs/glosario.md](../docs/glosario.md) | Vocabulario del proyecto |

Las instrucciones por área están en `.github/instructions/` y se aplican solas según el archivo que edites. Los flujos repetibles están en `.github/prompts/` (por ejemplo `/implementar-hito`).

## Reglas no negociables

1. **Python 3.14** (compilación estándar, con GIL) para la aplicación, las pruebas y las herramientas. Java solo dentro de la imagen `brdx-jvm`, para el parser COBOL y PlantUML.
2. **Docker Compose**: servicios `cli` y `worker` (imagen `brdx-py`), `parser` y `render` (imagen `brdx-jvm`) y `db` (PostgreSQL). Imágenes `linux/amd64` (x86_64). Todo tiene que funcionar igual en Windows con Docker Desktop y en la VM Linux de PwC.
3. **Sin Internet en ejecución**: nada se descarga en tiempo de ejecución; el único tráfico saliente va al servidor Git y al gateway de modelos configurado. La telemetría de las librerías queda desactivada.
4. **Nunca falla, siempre informa**: una falla afecta solo a la tarea donde ocurre. La corrida llega al final, el BRD sale como borrador si alguna compuerta no se cumple y siempre se genera el informe de cobertura, con cada pendiente, su causa, su evidencia, su impacto, la acción y cómo reproducirlo. Solo se pausa (estado `en-pausa`, código 4) si no puede leer el repositorio o la base.
5. **Trivy sin HIGH ni CRITICAL, sin exclusiones**: nada de `.trivyignore`, `--ignore-unfixed`, VEX ni `--skip-*` para esconder hallazgos. Si aparece uno, se cambia la base, la dependencia o el componente.
6. **BRD en español y en .docx**, con las 25 secciones de la plantilla de ICBC, generado desde un modelo validado por esquema; la plantilla Word solo da formato.
7. **Determinista primero**: parseo, grafo, perímetro, condiciones y escenarios se calculan sin IA. Los modelos solo traducen a lenguaje funcional, clasifican lo dudoso, agrupan y nombran, siempre sobre paquetes de evidencia acotados y con salida validada.
8. **Sin evidencia no hay regla**: todo elemento del BRD apunta a commit, archivo y líneas, o a una fuente complementaria registrada.
9. **Lo que depende del banco es configuración** montada en `config/`, nunca código ni constantes: convenciones de nombres, sinónimos, despacho, llamadas dinámicas, frontera, catálogos, páginas de códigos, prompts, umbrales y alias de modelos.
10. **Modelos agnósticos**: un único adaptador compatible con la API de OpenAI (`POST /chat/completions` con Bearer) y perfiles `pwc` y `banco`. No supongas JSON Schema, tool calling ni embeddings: se miden con `brdx models probe`. No uses tool calling, embeddings ni la librería de LiteLLM.
11. **Secretos solo como secretos de Docker** (`llm_api_key`, `git_credenciales`, `ca_interna`). Nunca escribas claves, tokens, URLs internas de gateways ni hostnames de PwC o del banco en el código, la configuración versionada, las pruebas, los logs ni la documentación: usa marcadores como `https://<gateway-genai-pwc>` o variables `${...}`.
12. **El perfil `pwc` solo acepta el repositorio sintético.** Ningún código del banco entra a este repositorio ni a una imagen.
13. **El extractor nunca ve la verdad de base**: del sintético solo lee lo que existiría en el banco (`*/src/**` y `00_catalog/**`). `docs/`, `tests/` y `tools/` del sintético son del evaluador; `deployment/` y `scheduler_fixture/` entran solo como fuentes complementarias registradas.
14. **Reproducible y trazable**: mismo commit, configuración y modelos dan el mismo BRD con los mismos IDs. Los IDs nunca se reutilizan y cada corrida queda registrada de punta a punta en el seguimiento.

## Mapa del repositorio

| Carpeta | Contenido |
|---|---|
| `src/brdx/` | Paquete Python de la aplicación (CLI y worker). Subpaquetes descritos en `src/brdx/README.md` |
| `src/brdx_bench/` | Evaluador contra la verdad de base del sintético. El extractor nunca lo importa |
| `tests/` | Pruebas: `unit`, `integracion`, `e2e`, `fallas` (inyección de fallas) y `casos_cobol` (paquetes COBOL propios con resultado esperado) |
| `bench/` | Datos del banco de pruebas: catálogos simulados, esperados del evaluador y referencias de métricas por versión |
| `jvm/` | Imagen `brdx-jvm`: `parser` (servicio de parseo COBOL que devuelve la representación intermedia), `render` (PlantUML con Smetana) y `comparativa` (hito 2) |
| `db/migraciones/` | Migraciones SQL de PostgreSQL |
| `docker/` | Dockerfiles multietapa de las imágenes |
| `compose/` | `docker-compose.yml` (banco), `compose.dev.yml` (desarrollo), `.env.example` y secretos locales (no versionados) |
| `config/` | Configuración de desarrollo para el sintético (perfil `pwc`) y prompts versionados. En el banco vive en `/opt/brdx/config` |
| `plantillas/` | Plantilla Word del BRD reconstruida desde el PDF de ICBC (`plantillas/fuente/`) |
| `scripts/` | CI, Trivy, SBOM, empaquetado y `brdx-preflight.sh` |
| `entrega/` | Estructura del paquete de versión para el SFTP |
| `docs/` | Diseño, guía de la CLI, plan, decisiones, informes de cierre de hito y de seguridad |

## Convenciones

- **Idioma del código**: identificadores del dominio en español, sin tildes ni ñ (`corrida`, `pendiente`, `perimetro`, `compuerta`, `anio`); términos técnicos de uso general en inglés cuando son su nombre natural (`parser`, `worker`, `cache`, `hash`, `id`). Los valores que ve el usuario son exactamente los de la guía de la CLI (`en-cola`, `con-pendientes`, `limite-aceptado`, `--solo-pendientes`).
- **Python**: tipado completo, `ruff` (formato y lint) y `mypy --strict`, `pytest`. Detalle en `.github/instructions/python.instructions.md`.
- **Archivos**: UTF-8 y finales de línea LF en el repositorio. Usa `pathlib`; las rutas pueden tener paréntesis y espacios (`BA(1)`, `BT(1)`). Las anclas se guardan con separador `/` y relativas a la raíz del repositorio analizado.
- **Determinismo**: ordena las salidas, usa SHA-256 para huellas (nunca `hash()`), fechas en UTC ISO 8601 y semillas fijas.
- **Commits**: Conventional Commits con descripción en español, por ejemplo `feat(indice): resolver COPY por miembro en todo el repositorio`.

## Cómo trabajar cada tarea

1. Ubica la tarea en `docs/plan.md` (hito y criterio de aceptación). Si no está en el plan, dilo antes de seguir.
2. Lee las secciones del diseño y de la guía de la CLI que aplican, y las instrucciones del área.
3. Presenta un plan corto: archivos que vas a crear o cambiar, pruebas y cómo se verifica el criterio. En cambios grandes, espera confirmación.
4. Implementa en pasos pequeños que pasen las pruebas; escribe las pruebas junto con el código.
5. Verifica con `ruff`, `mypy` y `pytest`, y con Trivy si cambió una imagen o una dependencia. Mientras corriges, vuelve a correr solo lo que falló.
6. Actualiza `docs/plan.md` (estado y evidencia), `docs/decisiones/` si tomaste una decisión, `CHANGELOG.md` y la documentación que cambió.

## Terminal y entorno

- El usuario puede trabajar en Windows (PowerShell) o en la VM Linux (bash). Prefiere comandos que funcionen en los dos: `docker compose ...`, `git ...`, `python -m ...`, `uv ...`. Ejecuta un comando por vez, sin encadenar con `&&` ni usar sintaxis exclusiva de bash.
- Las pruebas, el linter y el chequeo de tipos corren en Python 3.14, preferentemente dentro del contenedor de desarrollo (`compose/compose.dev.yml`); el comando exacto está en el `README.md` desde el hito 1.
- No instales paquetes globales ni cambies la configuración del sistema del usuario.
- El repositorio sintético se clona fuera de esta carpeta y se monta en solo lectura (`docs/sintetico.md`); no lo copies dentro de este repositorio.

## Qué no hacer

- No agregues dependencias sin pasar por `/nueva-dependencia`: ruedas para CPython 3.14 manylinux x86_64, licencia, mantenimiento y Trivy limpio.
- No uses `latest` ni tags flotantes en imágenes, acciones o herramientas: versión fija y digest o hash.
- No agregues servicios, bases ni intermediarios nuevos (Redis, Kafka, Elasticsearch, Langfuse, etc.): la cola, la caché y el seguimiento viven en PostgreSQL.
- No dejes que una excepción del código analizado, de un modelo o de una fuente faltante termine una corrida.
- No hardcodees reglas, nombres de programas, transacciones ni resultados del sintético en el extractor para "pasar" la verdad de base; tampoco filtres las variantes de carga por su numeración.
- No incluyas fragmentos de código real del banco en este repositorio, en las pruebas ni en el contexto de Copilot: trabaja con la reproducción anonimizada del paquete de mejora.
- No edites `docs/diseno.md` ni `docs/brdx-cli-modulos.md` salvo pedido explícito: son copias de los documentos oficiales. Si algo debe cambiar, regístralo en `docs/decisiones/`.

## Decisiones pendientes

- **Código del ID de las reglas que viven en un módulo de BG(1)** (BL, BO, BP, BQ, BX, PQ, YY): `RN-PQ-…` (código del módulo, recomendado y usado en los documentos) o `RN-BG-…` (código de la madre). Sin resolver: impleméntalo como configuración (`codigo_id` en `config/aplicativos.yaml`), nunca fijo en el código.
- El resto está en `docs/decisiones/README.md`.
