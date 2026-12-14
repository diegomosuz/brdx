# Plan de la fase 0

Versión 1.0 · 2026-12-14 · Estado: **hito 1 sin empezar**

Este plan dice qué se construye en la fase 0, en qué orden y cómo se comprueba que cada parte está terminada. Lo usan las personas del equipo y GitHub Copilot (`/planificar-hito`, `/implementar-hito`, `/cerrar-hito`). Si el plan, el diseño ([diseno.md](diseno.md)) y la guía de la CLI ([brdx-cli-modulos.md](brdx-cli-modulos.md)) no coinciden, se registra la diferencia en [decisiones/](decisiones/README.md) y se corrige el documento que corresponda.

## Objetivo de la fase 0

Tener la aplicación de punta a punta en Python 3.14, sobre el repositorio sintético y con el gateway de GenAI de PwC: descubrimiento y extracción, parsers comparados, seguimiento de corridas y una primera versión limpia en Trivy, lista para entregar por SFTP e instalar en el servidor del banco.

## Criterio de salida de la fase 0

La fase 0 termina cuando se cumple todo esto, con evidencia en `docs/hitos/`:

1. Índice completo de los 60 millones de líneas del sintético v2, con tiempo y recursos medidos en la VM y proyectados al servidor del banco (16 vCPU, 64 GB, 2 TB NVMe).
2. Descubiertos los 48 casos de la verdad de base de BG (29 operaciones, 6 procesos batch y 13 casos nuevos) sin que ninguna variante de carga cuente como funcionalidad.
3. El alta de cuentas, por BG01 y por el alta ampliada, y los demás casos extraídos, con perímetro y reglas medidos contra la verdad de base.
4. Cero HIGH y cero CRITICAL en Trivy, sin exclusiones, en todas las imágenes del paquete.
5. Entregables: imágenes v0.1 en el SFTP, comparativa de parsers, informe del banco de pruebas de BG, informe de rendimiento del índice, plantilla Word reconstruida desde el PDF, `brdx-preflight` e informes de Trivy.

## Cómo se usa este plan

- Cada hito tiene objetivo, dependencias, alcance, entregables, criterios de aceptación y referencias. Un hito está cerrado cuando todos sus criterios están marcados `[x]` con su evidencia (comando, resultado o archivo) y existe `docs/hitos/hito-NN.md`.
- Las cifras de los criterios salen de la verdad de base del sintético (ver [sintetico.md](sintetico.md)). Si una medición no coincide, no se ajusta el extractor para "pasar": se investiga y se informa si es un error del extractor o de la verdad de base (que es generada con IA y tiene errores conocidos).
- Un hito grande se puede cortar en partes; cada parte deja el repositorio en verde.
- El evaluador (`src/brdx_bench`) crece con los hitos, desde el 3, como comando de desarrollo (por ejemplo `python -m brdx_bench indice`). En el hito 10 se empaqueta como `brdx bench`.

## Resumen

| Hito | Nombre | Depende de | Resultado principal | Estado |
|---|---|---|---|---|
| 1 | Esqueleto, doctor y CI con Trivy | — | Compose con las cinco piezas, CLI base, `brdx doctor`, Trivy y SBOM | Sin empezar |
| 2 | Comparativa de parsers: ProLeap y Che4z | 1 | Parser principal elegido con datos e integrado en `brdx-jvm` | Sin empezar |
| 3 | Representación intermedia e índice | 1, 2 | `brdx sync`, `brdx index` y `brdx sources` sobre los 60 M de líneas | Sin empezar |
| 4 | Adaptador de modelos y `brdx models probe` | 1 | Conexión agnóstica por perfiles, salida estructurada y fichas | Sin empezar |
| 5 | Análisis: control, datos, llamadas, Z3 y efectos | 3 | Decisiones, efectos, origen de valores y clasificación deterministas | Sin empezar |
| 6 | Descubrimiento | 3, 4 | `brdx discover`, `compare`, `review` y `show` medidos contra la verdad de base | Sin empezar |
| 7 | Perímetro y extracción de reglas | 4, 5, 6 | `brdx scope`, `analyze` y `extract` con reglas medidas contra la verdad de base | Sin empezar |
| 8 | Verificación, cobertura y BRD en Word | 7 | `brdx verify` y `brdx build` con la plantilla reconstruida | Sin empezar |
| 9 | Seguimiento, revisión, validación y diff | 8 | `track`, `review`, `validate`, `improve` y `diff` | Sin empezar |
| 10 | Endurecimiento, bench y empaquetado v0.1 | 1 a 9 | `brdx bench`, `brdx-preflight` y paquete v0.1 para el SFTP | Sin empezar |

El hito 4 puede avanzar en paralelo con los hitos 2 y 3. Partes del hito 3 que no dependen del parser (inventario, JCL, BMS, DCLGEN, catálogos, fuentes) pueden empezar antes de cerrar el hito 2.

## Definición de terminado (vale para todos los hitos)

- `ruff check`, `ruff format --check`, `mypy --strict` y `pytest` en verde en Python 3.14, dentro del contenedor de desarrollo, en Windows con Docker Desktop y en la VM Linux.
- Cada camino nuevo que puede fallar tiene su prueba de inyección de fallas y termina en un pendiente con categoría, no en una excepción que corta la corrida.
- Comandos, opciones, valores, salidas, IDs, estados y códigos de salida iguales a la guía de la CLI.
- Si cambió una imagen o una dependencia: Trivy con 0 HIGH y 0 CRITICAL, sin exclusiones.
- Sin claves, URLs internas, hostnames reales ni código del banco en el repositorio, las pruebas, los logs o las salidas.
- Lo que depende del banco quedó en `config/`, no en el código.
- Documentación actualizada: este plan (criterios y evidencia), `CHANGELOG.md`, `docs/decisiones/` si hubo una decisión y `docs/hitos/hito-NN.md` al cerrar.

---

## Hito 1. Esqueleto, doctor y CI con Trivy

**Objetivo.** Tener la base ejecutable en los dos entornos de desarrollo: imágenes, compose, base de datos, cola de tareas, seguimiento mínimo, la CLI con sus convenciones y el circuito de seguridad (Trivy y SBOM) funcionando desde el primer día.

**Depende de:** nada.

**Alcance**

- `pyproject.toml` con `requires-python = ">=3.14,<3.15"`, configuración de `ruff`, `mypy --strict` y `pytest` (marcadores `sintetico`, `volumen`, `docker`, `red`, `lento`) y dependencias fijadas por versión y hash (gestor a decidir; propuesta: `uv`).
- Paquete `brdx.nucleo`: carga y validación con pydantic de los archivos de `config/`, precedencia de valores (opción, variable de entorno, archivo, valor interno) y huella de la configuración; rutas; registro de IDs (`C-NNNN`, `PEN-<APP>-NNNN`, `FTE-NNN`, `VAL-NNNN`, `FUN-…`, `CAT-…` y elementos del BRD) sin reutilización; modelo de pendiente con las categorías del apéndice A.2 de la guía; códigos de salida 0 a 6; logs JSON.
- CLI con Typer: opciones globales (guía 2.3), `brdx --version`, `brdx doctor` (guía 3.2, seis componentes), `brdx config show` y `brdx config check` (guía 10.3) y un `brdx status` mínimo.
- Migración `0001` con los esquemas `nucleo`, `cola` y `seguimiento`, y un aplicador de migraciones idempotente.
- Cola de tareas en PostgreSQL (`FOR UPDATE SKIP LOCKED`), worker con reintentos, aislamiento de fallas por tarea y puntos de control. Una tarea de prueba recorre CLI, cola, worker y seguimiento.
- Seguimiento mínimo: corrida, pasos, tareas y eventos con identificadores al estilo OpenTelemetry.
- `docker/`: Dockerfiles multietapa de `brdx-py` (candidata: Docker Hardened Images, Python 3.14 sobre Debian 13) y `brdx-jvm` (JRE recortado con jlink; `parser` y `render` responden salud, sin lógica todavía); imagen de PostgreSQL elegida y fijada por digest.
- `compose/`: `docker-compose.yml` (forma del banco) y `compose.dev.yml` (desarrollo: contenedor con Python 3.14 para pruebas y montaje del sintético en solo lectura en `/fuente/sintetico` desde `BRDX_SINTETICO`); `.env.example`; secretos de Docker (`llm_api_key`, `git_credenciales`, `ca_interna`).
- `scripts/`: lint, pruebas, construcción, Trivy y SBOM, que corran igual en PowerShell y en bash (Python 3.14 o comandos `docker`).
- CI en GitHub Actions del GHE de PwC si la organización lo permite (ver `.github/workflows/README.md`); si no, los mismos scripts a mano con su informe en `docs/seguridad/`.
- `README.md` con los comandos exactos de construcción, pruebas y uso.

**Entregables:** imágenes `brdx-py` y `brdx-jvm` 0.0.x, compose, migración 0001, CLI base, informes de Trivy y SBOM en `docs/seguridad/hito-01/`, CI o scripts equivalentes.

**Criterios de aceptación**

- [ ] En Windows con Docker Desktop y en la VM Linux, las dos imágenes se construyen para `linux/amd64` y `docker compose up -d` deja sanos `db`, `worker` (4 réplicas), `parser` (3) y `render` (1).
- [ ] `brdx --version` muestra la versión de la aplicación y el digest de cada imagen.
- [ ] `brdx doctor` informa los seis componentes (`git`, `modelos`, `db`, `volumenes`, `recursos`, `config`) con el formato de la guía y sale con 0 si todo está bien, con 3 si hay advertencias y con 6 si un chequeo falla (por ejemplo, con la base detenida). Con el gateway inaccesible, marca `modelos` en falla dentro de su tiempo límite, sin colgarse.
- [ ] `brdx doctor --json` produce un JSON estable (mismas claves y orden) y el informe queda en `/salidas/doctor/<fecha-hora>/`.
- [ ] `brdx config check` sale con 5 ante un archivo inválido y dice archivo, campo y motivo; `brdx config show` muestra el valor efectivo de cada parámetro y de dónde sale.
- [ ] Una opción o un valor inválido sale con 2 sin ejecutar nada.
- [ ] La tarea de prueba recorre CLI, cola, worker y seguimiento; si el worker muere a mitad de la tarea, la tarea se reintenta y la corrida termina (prueba de inyección de fallas).
- [ ] Las corridas reciben IDs `C-NNNN` de una sola secuencia y un ID nunca se reutiliza.
- [ ] Trivy (vulnerabilidades, secretos y configuración) sobre `brdx-py`, `brdx-jvm` y PostgreSQL: 0 HIGH y 0 CRITICAL, sin `.trivyignore`, sin `--ignore-unfixed`, sin VEX y sin `--skip-*`. Informes guardados con la versión de Trivy y la fecha de su base, y SBOM en CycloneDX y SPDX.
- [ ] Contenedores sin root; `/repo` y `/config` en solo lectura; imágenes finales sin compiladores ni gestor de paquetes.
- [ ] Sin tráfico saliente inesperado: telemetría de las librerías desactivada y, con la red de los contenedores aislada, `brdx doctor --componente db,config,volumenes` no intenta salir.
- [ ] Una prueba cubre rutas con paréntesis y espacios (`BA(1)`, `BT(1)`) y el repositorio queda con LF y UTF-8 (`.gitattributes`, `.editorconfig`).
- [ ] Ninguna dependencia sin ruedas para CPython 3.14 manylinux x86_64; lock con hashes.

**Referencias:** diseño, secciones "Stack tecnológico, despliegue y seguridad", "Seguimiento de corridas", "Operación por SSH" y "Seguridad"; guía, secciones 2.1 a 2.7, 3.2, 9.1 y 10.3.

---

## Hito 2. Comparativa de parsers: ProLeap y Che4z

**Objetivo.** Elegir con datos el parser COBOL principal, decidir si el otro entra como respaldo e integrarlo en `brdx-jvm` detrás de un contrato propio, para que cambiar de parser no toque el resto de la aplicación.

**Depende de:** hito 1.

**Alcance**

- `jvm/comparativa/`: arnés que corre los dos candidatos, [ProLeap](https://github.com/uwol/proleap-cobol-parser) y el motor de [Che4z COBOL Language Support](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol), sobre el mismo conjunto:
  - el núcleo del sintético (370 programas);
  - una muestra estratificada de variantes de carga, al menos una por familia, incluidas las que usan `GO TO`, columnas 73-80 numeradas y el comentario "COBOL 6.x";
  - los paquetes propios de `tests/casos_cobol/` con lo que el sintético no trae: `GO TO` intenso, `PERFORM THRU`, `ALTER`, `REDEFINES`, `OCCURS`, niveles 88, `COPY REPLACING`, `XCTL`, `START`, sintaxis propia de COBOL 6.x, transacciones declaradas en comentarios y EBCDIC;
  - AWS CardDemo (Apache 2.0) como código COBOL, CICS y BMS escrito por personas.
- Métricas por parser y por construcción: programas sin error, huecos, COPY resueltos (con `REPLACING`), `EXEC SQL` y `EXEC CICS` reconocidos, fidelidad del flujo de control, tolerancia a errores (recupera el resto del programa), tiempo y memoria por programa, licencia, mantenimiento, tamaño de imagen y Trivy.
- Contrato del servicio `parser`: entrada (programa y resolutor de copybooks) y salida JSON versionada con la representación intermedia mínima; la completa se define en el hito 3.
- Versión de Java (LTS) que exijan los candidatos y JRE recortado con jlink.
- Registro de la decisión en `docs/decisiones/`.

**Entregables:** informe `docs/hitos/hito-02-comparativa.md` con las tablas de métricas, decisión registrada e imagen `brdx-jvm` con el parser elegido.

**Criterios de aceptación**

- [ ] Los dos parsers corridos sobre el mismo conjunto, con métricas reproducibles por un solo comando.
- [ ] Tabla construcción × parser (parsea, parsea con huecos, falla) para todas las construcciones de la lista.
- [ ] Tiempo y memoria medidos y proyectados a los 40.756 programas con 3 réplicas de 2 vCPU y 4 GB.
- [ ] `brdx-jvm` con cada candidato escaneada: 0 HIGH y 0 CRITICAL sin exclusiones. Un candidato que no lo logre se descarta o se reemplaza el componente que trae la vulnerabilidad.
- [ ] Decisión registrada: parser principal, y respaldo solo si recupera programas que el principal no parsea.
- [ ] El servicio `parser` responde el contrato con el parser elegido para los 370 programas del núcleo sin errores.

**Referencias:** diseño, "Componentes principales" (parser COBOL), "Representación intermedia" y "Riesgos y mitigaciones"; guía, 3.6 y 3.8.

---

## Hito 3. Representación intermedia e índice

**Objetivo.** Indexar el repositorio completo por commit: inventario, representación intermedia, grafo de dependencias entre todos los aplicativos, despacho por capas, llamadas dinámicas, familias de variantes y salud del parseo, medidos contra la verdad de base y con el rendimiento proyectado al servidor del banco.

**Depende de:** hitos 1 y 2. Se puede cortar en tres partes: 3.1 `sync`, inventario y fuentes; 3.2 representación intermedia y grafo; 3.3 despacho, llamadas dinámicas, familias y rendimiento.

**Alcance**

- `brdx sync` (guía 3.5): con el sintético, copia desde el montaje local `/fuente/sintetico` o clona desde el GHE de PwC; verifica commit y árbol; `--linea-base`, `--verificar` y `--archivo`. En Docker Desktop copia al volumen `repo` para no indexar a través del montaje de Windows.
- Perfil de visibilidad del sintético en `config/brdx.yaml`: solo `*/src/**` y `00_catalog/**`. Las variantes de carga **no** se excluyen: se indexan igual que en el banco.
- Representación intermedia (`brdx.ri`) versionada: programas, divisiones, párrafos y secciones, sentencias, datos, COPY expandidos con su origen, SQL, CICS y llamadas, con anclas a archivo y líneas físicas originales, también dentro de los COPY.
- Parsers propios para JCL (pasos, programas, DD, datasets y PROCs ausentes), BMS, DCLGEN, DDL y definiciones CICS (para cuando llegan como fuente) y perfilado de los catálogos de `00_catalog` sin suponer su contenido.
- Resolución de COPY por miembro en todo el repositorio (los compartidos viven en el aplicativo dueño, como `ACNC001` en AC y `ARNC0200` en AR).
- Grafo con tipos: CALL, LINK, XCTL, START, RETURN TRANSID, COPY, SQL INCLUDE, tablas y archivos con su operación, y pasos JCL.
- Despacho por capas con su confianza (guía A.1) y llamadas dinámicas por propagación de constantes, con candidatos cuando no se resuelven.
- Detección de codificación y página de códigos configurable; escáner léxico tolerante para los programas que el parser no procesa.
- Familias de variantes por huella estructural que ignora literales y nombres.
- Índice incremental por commit y `--solo-fallidos`.
- `brdx index` (guía 3.6) con sus opciones y sus ocho informes.
- `brdx sources add|list|show|retire` (guía 3.7). En el sintético: `deployment/schema.sql` como `ddl`, las definiciones CICS como `csd`, `scheduler_fixture/current_controlm_simulated.json` como `controlm` y `legacy_jobtrack_simulated.ssl` como `jobtrack` histórica.
- Tres escenarios de fuentes para medir: `sin-fuentes` (DDL y CSD del repositorio ignorados, como en el banco), `con-fuentes` (registradas) y `conflicto` (una fuente contradice al código).
- Evaluador: métricas de inventario, grafo, despacho y familias contra la verdad de base.

**Entregables:** comandos `sync`, `index` y `sources`; informes de índice del sintético; informe de rendimiento con proyección; métricas del evaluador en `docs/hitos/hito-03.md`.

**Criterios de aceptación**

- [ ] `brdx sync` deja `/repo` en el commit esperado y verifica el árbol registrado en `docs/sintetico.md`; `brdx sync --verificar` no informa diferencias.
- [ ] `brdx index --solo-inventario`: 24 carpetas (16 aplicativos, 7 módulos de BG(1) y AR), 40.756 programas, 6.742 copybooks, 635 JCL, 11 mapsets BMS y 60.024.210 líneas COBOL, consistentes con `volume_by_application.json` y `file_inventory.csv`. Tarda minutos.
- [ ] Índice completo: parseo 100 %, 0 huecos y 0 archivos sin decodificar. Si el parser elegido no llega, cada hueco queda como pendiente con su categoría y el cierre del hito se discute con Diego.
- [ ] Grafo: las 6.634 aristas de `v2_core_edges.csv` (JCL_DATASET 2.383, COPY 1.423, JCL_PROGRAM 1.252, CALL 726, SQL_INCLUDE 343, DB2_TABLE 258, CICS_LINK 248, DYNAMIC_LITERAL 1) encontradas con tipo, origen, destino, archivo y línea. Las aristas de más se listan y se explican.
- [ ] Las 944 filas de `bg_transitive_program_dependencies.csv` (81 raíces) y las 1.608 dependencias de `dependencies.csv` reproducidas.
- [ ] Despacho: 71 de 71 transacciones con programa. En `sin-fuentes`, por el `EVALUATE` sobre `EIBTRNID` del programa de entrada, los catálogos y los comentarios, con confianza menor que `oficial`; en `con-fuentes`, en capa `oficial`; en `conflicto`, la diferencia queda informada.
- [ ] Entradas sin transacción ni llamador: 23, de las cuales 4 son online (BG1C0430, BG1C0510, BT1C0010 y BT1C0020) y 19 son servicios, propuestas como puntos de entrada.
- [ ] Llamadas dinámicas: 881 (880 `CALL WS-PGM` en variantes y el `LINK PROGRAM(WS-PGM)` de BP2C0010, líneas 48-49), todas resueltas por literal. Si aparece un despachador central sospechado, se explica (el ejemplo de la guía espera ninguno).
- [ ] PROCs sin fuente: SYNCOB y SYNBIND, informadas como fuente faltante; aparecen solo en los 11 JCL de compilación (`xxJEFU99`).
- [ ] 0 COPY sin resolver, salvo los miembros de sistema (por ejemplo `SQLCA`), reconocidos como tales.
- [ ] Las 39.822 variantes de carga quedan en familias (2.364 de ellas y 38 jobs de carga en BG y sus módulos). Referencia medida con una huella sin literales ni nombres: 221 formas en todo el repositorio; la cantidad de formas de BG y sus módulos que da la guía (71) es ilustrativa. Las diferencias con la referencia se explican.
- [ ] Rendimiento: tiempo, memoria y disco por etapa en la VM, proyectados al servidor del banco en `rendimiento.xlsx`.
- [ ] Incremental: con un commit de prueba que cambia pocos archivos, solo se reprocesa lo afectado y el resultado es igual al de un índice completo de ese commit.
- [ ] Robustez: un programa corrupto, un copybook ausente y un archivo en EBCDIC (paquetes de `tests/casos_cobol/`) producen pendientes con su categoría y la corrida termina.
- [ ] Determinismo: dos índices del mismo commit dan los mismos informes, salvo fechas y tiempos.
- [ ] Una prueba demuestra que el extractor no leyó nada fuera de `*/src/**` y `00_catalog/**`.

**Referencias:** diseño, "Contexto y restricciones", "Delimitación de la funcionalidad" (despacho y llamadas dinámicas) y "Representación intermedia"; guía, 3.5 a 3.8 y A.1.

---

## Hito 4. Adaptador de modelos y `brdx models probe`

**Objetivo.** Conexión a modelos agnóstica por perfiles, con salida estructurada en tres niveles, caché, control de carga y la ficha medida de cada modelo.

**Depende de:** hito 1. Puede avanzar en paralelo con los hitos 2 y 3.

**Alcance**

- `brdx.ia`: un único adaptador con el SDK de OpenAI, URL y clave por perfil (`POST /chat/completions` con Bearer). Sin tool calling, sin embeddings y sin la librería de LiteLLM.
- Perfiles `pwc` y `banco` de `config/modelos.yaml` y alias `clasificador`, `redactor` y `verificador`.
- Salida estructurada en tres niveles (JSON Schema, modo JSON, esquema en el prompt), validación local con pydantic y reintento con el error.
- Separación del razonamiento (modelos tipo DeepSeek) antes de validar el JSON; control de idioma con reintento reforzado.
- Caché por huella (alias, versión del modelo, versión del prompt y paquete de evidencia) en el esquema `ia`.
- Control de carga: reintentos con espera creciente, concurrencia adaptativa y cuota de tokens por corrida.
- Cada llamada queda en el seguimiento con perfil, modelo, tokens y latencia, sin contenido de secretos.
- Prompts versionados en `config/prompts/`, con variantes por familia de modelo.
- `brdx models probe` (guía 3.3) con sus opciones; fichas en `/salidas/modelos/<perfil>/`.
- Guardia del perfil `pwc`: solo acepta el repositorio `sintetico`.
- Simulador local compatible con OpenAI para pruebas sin red: JSON inválido, otro idioma, razonamiento, 429, 5xx y demoras.

**Entregables:** adaptador, `brdx models probe`, fichas de los modelos del gateway de PwC, simulador y pruebas.

**Criterios de aceptación**

- [ ] Con el perfil `pwc` (URL por variable de entorno y clave por secreto), `brdx models probe` arma la ficha de cada alias con todos los campos de la guía, y `--modelo` sondea un candidato sin asignarlo.
- [ ] Contra el simulador: el nivel de salida estructurada se elige bien según lo que soporta; el razonamiento se separa; una respuesta en otro idioma se reintenta; 429 y 5xx esperan y reintentan; hay tiempo límite; ninguna falla termina la corrida (queda pendiente `falla-ia` o `falla-externa`).
- [ ] Una llamada idéntica sale de la caché, sin consumir cuota y con el mismo resultado.
- [ ] El perfil `pwc` rechaza con código 5 una configuración que apunte a un repositorio que no sea el sintético.
- [ ] Una prueba busca el valor del secreto en logs, seguimiento y salidas y no lo encuentra.
- [ ] Al menos dos familias de modelos del gateway de PwC caracterizadas, o la limitación registrada como decisión.

**Referencias:** diseño, "Conexión a modelos y capa de IA"; guía, 2.6 y 3.3.

---

## Hito 5. Análisis: control, datos, llamadas, Z3 y efectos

**Objetivo.** Obtener de forma determinista, para cada programa, sus decisiones con la condición normalizada, sus efectos, el origen de cada valor y la clasificación de cada decisión, con Z3 para detectar caminos imposibles en el contexto de una funcionalidad.

**Depende de:** hito 3. Hasta el hito 7, las pruebas del extractor usan paquetes propios y el evaluador elige los programas a medir (los de las evidencias de la verdad de base) y llama al motor como caja negra; `brdx analyze --caso` se conecta cuando exista el perímetro.

**Alcance**

- Flujo de control: `PERFORM`, `PERFORM THRU`, `GO TO`, `ALTER`, `EVALUATE`, `IF` anidados y salidas (`GOBACK`, `EXEC CICS RETURN`).
- Diccionario de datos con COPY expandidos, niveles, `REDEFINES`, `OCCURS`, 88 y 78.
- Flujo de datos dentro del programa y entre programas y aplicativos, incluido el guardado y la restauración de la COMMAREA (el llamador guarda, llama y conserva solo campos puntuales).
- Condiciones normalizadas sobre campos de negocio, resolviendo 88, 78, constantes y `MOVE` previos.
- Efectos: códigos de resultado y mensajes, escrituras SQL y de archivos, llamadas, `SYNCPOINT` y `ROLLBACK`.
- SQL como regla: `WHERE` y manejo de `SQLCODE`.
- Origen de cada valor (guía A.4) y clase de cada decisión (guía A.3: negocio, técnica, inalcanzable).
- Z3 para factibilidad de caminos y para los valores concretos de los escenarios.
- Caché de análisis por programa y commit.

**Entregables:** motor de análisis en `brdx.analisis`, paquetes de `tests/casos_cobol/` con su `esperado.yaml` y métricas del evaluador.

**Criterios de aceptación**

- [ ] BG7C0010, líneas 59-60 (`IF CX-AMOUNT NOT = 0` y `MOVE 'AC0003' TO CX-RESULT`): decisión con condición "importe distinto de cero", efecto código AC0003 y clase negocio.
- [ ] AI2C1010: la regla sale del SQL (líneas 16-18, `STATE = 'A' AND KYC_UNTIL >= CURRENT DATE`) y del `EVALUATE SQLCODE` (línea 20), con `SQLCODE 100` llevando a `AI0001` (línea 24); clase negocio, origen tabla.
- [ ] AL7C0010, línea 39 (`IF CX-AMOUNT > 1000000`): en el contexto del alta, donde BG7C0010 exige importe cero, Z3 la marca inalcanzable con la cadena de evidencia; fuera de ese contexto sigue siendo de negocio.
- [ ] BG2C0510: las consultas a TC2C0010 con las tablas 0563 (líneas 36-39) y 0219 (líneas 53-56) quedan como decisiones con origen tabla corporativa, y el `IF CX-KIND = 'P'` (línea 95) condiciona el LINK a PQ2C0010 (línea 99).
- [ ] BP2C0010: el destino dinámico de las líneas 48-49 se resuelve a BO2C0010 por propagación del literal.
- [ ] Guardado y restauración de la COMMAREA: no aparecen flujos de datos falsos entre llamador y llamado.
- [ ] Las 731 evidencias de la verdad de base (239 de `bg_rule_evidence.csv` y 492 de `bg_v2_rule_evidence.csv`) quedan cubiertas por una decisión o un efecto en su programa y línea. Meta: 100 %; el hito cierra con la cifra medida y cada diferencia explicada.
- [ ] Los paquetes propios de `GO TO` intenso, `PERFORM THRU`, `ALTER`, `REDEFINES`, `OCCURS`, 88 y `COPY REPLACING` dan el resultado de su `esperado.yaml`.
- [ ] Analizar dos veces el mismo programa y commit reutiliza el resultado de la caché.
- [ ] Una construcción no soportada deja un pendiente y el resto del análisis sigue.

**Referencias:** diseño, "Extracción de reglas de negocio" (representación intermedia, decisiones, efectos y condiciones, origen de cada valor, clasificación); guía, 7.3 y A.3 a A.4.

---

## Hito 6. Descubrimiento

**Objetivo.** Los módulos 2 a 4 del procedimiento del banco: inventario de funcionalidades por aplicativo, contraste con su documentación y libro de validación con los analistas, medidos contra la verdad de base.

**Depende de:** hitos 3 y 4 (`--sin-ia` solo necesita el 3).

**Alcance**

- `brdx discover` (guía 4): puntos de entrada, agrupación `estricta`, `normal` y `amplia`, descripción con IA por candidata sobre evidencia acotada, IDs estables por huella, rutinas aparte, familias y hoja `Sin asignar`.
- `brdx discover compare` (guía 5): normalización de `.docx`, `.pdf` y `.xlsx`, correspondencia de lo más firme a lo más débil (transacciones y programas, sinónimos, propuesta del modelo con umbral), búsqueda dirigida y resultados `coincide`, `parcial`, `solo-catalogo` y `solo-codigo`.
- `brdx discover review export|import` y `brdx discover show` (guía 6): libro de validación y catálogo confirmado por versión.
- `bench/catalogos_simulados/`: catálogos armados desde la lista de referencia con 12 alteraciones conocidas (funcionalidades quitadas, renombradas con sinónimos, unidas, separadas y una que no existe).
- Evaluador de descubrimiento y contraste.

**Entregables:** comandos del descubrimiento, inventarios de BG, BE, BT(1) y BS, catálogos simulados y métricas.

**Criterios de aceptación**

- [ ] `brdx discover --app BG` (BG y sus módulos BL, BO, BP, BQ, BX, PQ e YY) cubre los 45 casos que entran por BG o sus módulos: las 29 operaciones originales (26 con transacción y 3 servicios internos: BG2C0030, BG2C0040 y BG2C0100), los 6 procesos batch (BGJ0FU00 a BGJ0FU05) y 10 de los 13 casos nuevos (BG-V2-01 a 09 y 13).
- [ ] Los barridos de BE, BT(1) y BS cubren BG-V2-10, 11 y 12.
- [ ] Ninguna de las 1.326 variantes de BG (2.364 con sus módulos) ni de los 38 jobs de carga aparece como funcionalidad: salen en la hoja `Familias`, una vez por familia.
- [ ] Con agrupación normal, el ejemplo de la guía (ilustrativo) da 59 candidatas (29 online, 23 servicio y 7 batch), porque las 14 consultas especializadas (BG-V2-13) y los bloqueos y chequeras (BG-V2-06) salen separados. El evaluador acepta correspondencias de una a varias y cada diferencia con ese ejemplo se explica.
- [ ] Rutinas aparte: AC2C0040 (auditoría) y AR2C0999 (errores), con quién las usa. `Sin asignar` en 0 o con el motivo de cada punto.
- [ ] `--sin-ia` funciona sin gateway, con nombres derivados del código.
- [ ] Un segundo barrido del mismo commit conserva todos los IDs; un redescubrimiento marca las candidatas nuevas, cambiadas y desaparecidas.
- [ ] Contraste: las 12 alteraciones de los catálogos simulados quedan en la categoría correcta y ninguna propuesta del modelo se acepta sin evidencia.
- [ ] Libro de validación: exportación, edición simulada e importación con validaciones (filas rechazadas con motivo y código 3), hasta el catálogo confirmado `v1`, con `FUN-BG-001` que une el alta por BG01 y el alta ampliada (el alta llega hasta la cuenta activa, según la reunión del 14/12).
- [ ] Con el gateway caído durante el barrido, las candidatas quedan con nombre derivado y pendiente `falla-externa`, y `--reanudar` completa.

**Referencias:** diseño, "Descubrimiento de funcionalidades"; guía, 4, 5 y 6.

---

## Hito 7. Perímetro y extracción de reglas

**Objetivo.** Pasos 2 a 4 del pipeline para una funcionalidad: perímetro propuesto, confirmado y congelado en su manifiesto; análisis del perímetro; interpretación funcional con IA sobre paquetes de evidencia; reglas consolidadas con su jerarquía y artefactos derivados, todo medido contra la verdad de base.

**Depende de:** hitos 4, 5 y 6.

**Alcance**

- `brdx scope` (guía 7.2): propuesta, `scope.yaml`, confirmación, manifiesto, `show --camino` y `--frontera`, política de frontera (`frontera.yaml`), cajas negras y llamadas dinámicas no resueltas como sobreaproximación declarada.
- `brdx analyze --caso` (guía 7.3) sobre el perímetro, reutilizando la caché del hito 5.
- `brdx extract` (guía 7.4): paquetes de evidencia acotados, interpretación con el alias `redactor`, consolidación de la misma regla en varios programas, jerarquía de tres niveles, casos de uso, escenarios con valores de Z3, tablas DMN, secuencias, mensajes, datos, roles y controles.
- `brdx run` (guía 7.1) encadenando los pasos 1 a 4, con compuertas que no detienen la corrida.
- IDs de los elementos con el código del aplicativo o módulo donde vive el elemento, tomado de `codigo_id` en `config/aplicativos.yaml` (ver la decisión pendiente).

**Entregables:** comandos `scope`, `analyze`, `extract` y `run` (pasos 1 a 4); extracción de los 48 casos del sintético; referencia de métricas en `bench/referencias/`.

**Criterios de aceptación**

- [ ] `brdx scope --caso FUN-BG-001` propone, por BG01, 19 programas en 5 aplicativos (AC, AI, AL, AS y BG) y, con el alta ampliada, 25 programas en 9 aplicativos (suma AR, PQ, TC e YY), más la tabla QGDTCCT de QG; tablas escritas: BG_ACCOUNT, BG_OWNER y BGDTGRC. Exhaustividad del 100 % contra el cierre transitivo de la verdad de base; lo que sobra se justifica.
- [ ] `brdx scope show --camino` explica cada elemento con archivo y líneas; por ejemplo, AL2C0010 desde BG2C0010, líneas 62-63, y PQ2C0010 desde BG2C0510, líneas 95-99.
- [ ] Frontera: AR2C0999 queda como rutina de arquitectura y AC2C0040 como auditoría (caja negra si su inventario no muestra decisiones funcionales), por la política de frontera (`convenciones.yaml` y, si hace falta, `frontera.yaml`), sin nombres de programas del sintético fijados en el código.
- [ ] Las 105 evidencias del alta (12 del caso `bg_open` y 93 de BG1C0510, BG2C0510, PQ2C0010 e YY2C0010) quedan cubiertas por reglas RN con ancla válida. Las reglas de otros aplicativos llevan su código (`RN-AI-…`, `RN-AL-…`).
- [ ] Reglas verificables del alta: importe inicial cero (BG7C0010, líneas 59-60, AC0003); cliente activo con KYC vigente (AI2C1010, líneas 16-24, AI0001); tablas corporativas 0563 en HABILITADO y 0219 en PERMITIDO (BG2C0510 con TC2C0010); paquete solo si `CX-KIND = 'P'` (PQ2C0010); y el umbral de AL7C0010 (línea 39) fuera del BRD como inalcanzable, con su motivo en las exclusiones.
- [ ] Cada resultado factible de cada decisión de negocio del alta tiene un escenario con valores concretos calculados por Z3.
- [ ] Los 48 casos extraídos, con perímetro y reglas medidos contra la verdad de base (evidencias encontradas sobre las 731 y precisión de las reglas); la referencia queda en `bench/referencias/`.
- [ ] Todo texto generado está en español y sin nombres COBOL fuera de las referencias; cada respuesta del modelo pasó la validación del esquema.
- [ ] Una segunda corrida idéntica sale de la caché y conserva todos los IDs.
- [ ] Con el gateway caído o con respuestas inválidas, quedan pendientes `falla-ia` o `falla-externa` y la corrida llega al final.

**Referencias:** diseño, "Delimitación de la funcionalidad", "Interpretación funcional con IA", "Consolidación y jerarquía" y "Artefactos derivados"; guía, 7.1 a 7.4 y 7.7.

---

## Hito 8. Verificación, cobertura y BRD en Word

**Objetivo.** Pasos 5 y 6 del pipeline: métricas y compuertas, controles de calidad, informe de cobertura y BRD en `.docx` con la plantilla de ICBC reconstruida desde el PDF.

**Depende de:** hito 7.

**Alcance**

- `brdx verify` (guía 7.5): las 11 métricas, compuertas desde `umbrales.yaml`, controles de anclas, fidelidad (alias `verificador`), contraste simbólico, consistencia, estilo funcional y español; `cobertura.xlsx`, `pedidos_banco.xlsx` y cola de revisión.
- Plantilla Word reconstruida desde `plantillas/fuente/ICBC_Xintiandi_ANEXO1_Template_BRD_BusinessRequirements.pdf` (ver [plantilla-brd.md](plantilla-brd.md)).
- Modelo del BRD validado por esquema y renderizado con docxtpl y python-docx.
- Diagramas PlantUML (con C4-PlantUML) dibujados por `render` con Smetana, en PNG y SVG, divididos en maestro y subdiagramas cuando son grandes.
- `brdx build` (guía 8.1): BRD completo o borrador, anexos y paquete de entrega con sumas SHA-256.

**Entregables:** comandos `verify` y `build`, plantilla Word, BRD del alta del sintético con su informe de cobertura.

**Criterios de aceptación**

- [ ] `brdx verify --caso FUN-BG-001` calcula las 11 métricas. En el sintético, las compuertas del alta se cumplen al 100 % o cada incumplimiento tiene su pendiente con causa, evidencia, impacto y acción.
- [ ] Un operador o un valor alterado a propósito en una regla se detecta en el contraste simbólico, aunque la redacción parezca correcta.
- [ ] `brdx build --caso FUN-BG-001` genera el `.docx` con las 25 secciones en el orden de la plantilla: 11 salen del análisis (automáticas o con revisión), 11 las redacta la IA y 3 son manuales (1.4, 2.14 y 4) con su marcador.
- [ ] La plantilla reconstruida se comparó página por página con el PDF y la revisión quedó registrada en el informe del hito.
- [ ] Con un pendiente inyectado, el BRD sale como borrador con la marca en portada, encabezado y control de versiones, la cobertura en la primera página y los pendientes marcados en el texto; código de salida 3.
- [ ] Cada RN tiene ancla (commit, archivo y líneas) y aparece en la matriz de trazabilidad (2.12) con su diagrama de decisión, casos de uso y escenarios.
- [ ] Los diagramas se generan en el servicio `render`, sin Graphviz, y son legibles.
- [ ] El `.docx` abre sin advertencias en Microsoft Word.
- [ ] Mismo commit, configuración y modelos dan el mismo modelo de BRD y los mismos IDs.
- [ ] El paquete de entrega queda en `/salidas/entregas/` con su archivo de sumas SHA-256.

**Referencias:** diseño, "Cobertura y calidad", "Trazabilidad y evidencias", "Mapeo a la plantilla BRD" y "Generación del Word y ciclo de revisión"; guía, 7.5 y 8.1.

---

## Hito 9. Seguimiento, revisión, validación y diff

**Objetivo.** Completar lo transversal y el ciclo con los expertos: seguimiento de punta a punta, revisión por excepción, bitácora de validación, mejora continua y comparación entre commits.

**Depende de:** hito 8.

**Alcance**

- `brdx status`, `track`, `track export`, `logs` y `cancel` completos (guía 9).
- `brdx review export|import` por aplicativo (guía 7.6).
- `brdx validate` (guía 8.2) y regeneración de la sección 4 del BRD.
- `brdx improve export` (guía 10.1): paquete de mejora con pendientes, métricas, configuración sin secretos y, solo si se piden, fragmentos de código.
- `brdx diff` (guía 10.2) y `brdx run --solo-pendientes`, `--reanudar`, `--desde` y `--hasta`.

**Entregables:** comandos transversales completos y pruebas de punta a punta del ciclo.

**Criterios de aceptación**

- [ ] `brdx track C-NNNN` muestra la corrida de punta a punta, de la funcionalidad al BRD: pasos, tareas, llamadas a modelos con tokens y latencia, pendientes y tiempos; `brdx track export` la exporta.
- [ ] `brdx cancel` detiene una corrida y `--reanudar` la retoma sin perder lo hecho. Con la base caída a mitad de corrida, queda `en-pausa` (código 4) y retoma.
- [ ] `brdx review export` genera un libro por aplicativo (las reglas de AL van al funcional de AL aunque aparezcan en el BRD de BG); `import` aplica las decisiones y rechaza filas inválidas con su motivo.
- [ ] `brdx validate` registra `VAL-NNNN` y la sección 4 del BRD se regenera.
- [ ] `brdx improve export` arma el paquete de mejora y su reproducción anonimizada se convierte en un caso de `tests/casos_cobol/regresiones/`.
- [ ] `brdx diff` entre la línea base y un commit de prueba que cambia BG7C0010 lista las funcionalidades y reglas afectadas y recomienda reprocesar `FUN-BG-001`.
- [ ] Después de agregar una resolución o una fuente, `brdx run --caso FUN-BG-001 --solo-pendientes` reprocesa solo lo afectado.

**Referencias:** diseño, "Seguimiento de corridas", "Revisión por excepción", "Validación con negocio" e "Informe de cobertura y ciclo de mejora"; guía, 7.6, 8.2, 9 y 10.

---

## Hito 10. Endurecimiento, bench y empaquetado v0.1

**Objetivo.** Primera versión entregable al banco: imágenes limpias en Trivy, banco de pruebas empaquetado para repetirse en el banco con sus modelos, `brdx-preflight` y el paquete del SFTP, con la instalación ensayada sin Internet.

**Depende de:** hitos 1 a 9.

**Alcance**

- `brdx bench` (guía 3.4) con los conjuntos `extraccion`, `descubrimiento`, `contraste` e `indice`, referencia por versión y esquema separado en la base. El sintético y su verdad de base viajan con la versión porque no son código del banco.
- `brdx-preflight` (guía 3.1): script de shell sin dependencias.
- Paquete numerado (diseño, "Construcción en la VM de PwC y entrega por SFTP"): imágenes con `docker save`, `docker-compose.yml` y script equivalente con `docker run`, migraciones, SBOM CycloneDX y SPDX, firma de imágenes si el banco la pide, informes de Trivy con versión y fecha de la base, notas de versión y sumas SHA-256.
- Endurecimiento: sin root, sistema de archivos de solo lectura donde se pueda, imágenes mínimas y sin shell si la base lo permite.
- Ensayo de instalación en una VM limpia sin Internet, siguiendo el apéndice B de la guía.

**Entregables:** paquete `v0.1.0`, informe del bench, informe de rendimiento del índice, informes de Trivy y notas de versión.

**Criterios de aceptación**

- [ ] Trivy sobre las imágenes exportadas, reescaneadas justo antes de publicar: 0 HIGH y 0 CRITICAL sin exclusiones (vulnerabilidades, secretos y configuración).
- [ ] SBOM CycloneDX y SPDX y sumas SHA-256 de todo el paquete.
- [ ] `brdx bench` completo en el perfil `pwc` iguala o supera la referencia, que queda en `bench/referencias/0.1.0/`.
- [ ] `brdx bench --conjunto indice` mide el índice de los 60 M de líneas en la VM y deja el informe de rendimiento con la proyección al servidor del banco.
- [ ] Instalación ensayada en una VM limpia sin Internet, solo con el paquete, hasta el BRD del alta.
- [ ] `brdx-preflight` corre en bash sin dependencias y produce su informe.
- [ ] Volver a la versión anterior es cambiar la versión en el compose (ensayado con dos paquetes).
- [ ] Notas de versión y `CHANGELOG.md` en `v0.1.0`.
- [ ] Criterio de salida de la fase 0 cumplido.

**Referencias:** diseño, "Construcción en la VM de PwC y entrega por SFTP", "Desarrollo sin el repositorio del banco" y "Plan por fases"; guía, 3.1, 3.4 y apéndice B.

---

## Decisiones pendientes que afectan a la fase 0

El detalle y el registro están en [decisiones/README.md](decisiones/README.md).

| Decisión | Hito donde se necesita | Mientras tanto |
|---|---|---|
| Código del ID de las reglas que viven en un módulo de BG(1): `RN-PQ-…` o `RN-BG-…` | 7 | Configurable con `codigo_id` en `config/aplicativos.yaml`; los documentos usan el código del módulo |
| Parser principal y respaldo | 2 | Contrato propio del servicio `parser` |
| Imágenes base de `brdx-py`, `brdx-jvm` y PostgreSQL | 1 | Candidata para Python: Docker Hardened Images, Python 3.14 sobre Debian 13 |
| Gestor de dependencias y lock con hashes | 1 | Propuesta: `uv` |
| Versiones de Java y de PostgreSQL | 1 y 2 | Las que salgan limpias en Trivy y pidan los candidatos |
| Modelos del gateway de PwC por alias | 4 | Al menos dos familias; el verificador de otra familia si se puede |
| CI en el GHE de PwC | 1 | Scripts equivalentes a mano |
| Umbral de precisión | Piloto (fase 3) | Propuesta: 95 % en `umbrales.yaml` |

## Registro de avance

| Fecha | Hito | Qué se hizo | Evidencia |
|---|---|---|---|
| 2026-12-14 | — | Kit inicial: esqueleto, instrucciones de Copilot, plan, diseño y guía de la CLI | Este repositorio |
