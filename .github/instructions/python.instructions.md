---
name: Python de brdx
description: Convenciones de Python 3.14, patrón "nunca falla", determinismo y acceso a archivos para todo el código Python del proyecto
applyTo: "src/**/*.py, tests/**/*.py, bench/**/*.py, scripts/**/*.py"
---

# Python en brdx

## Versión y estilo

- Python **3.14** estándar (con GIL). El paralelismo sale de las réplicas del `worker`, no de hilos ni de la variante sin GIL.
- No agregues `from __future__ import annotations`: en 3.14 las anotaciones se evalúan de forma diferida.
- Tipado completo y `mypy --strict` sin errores en `src/`. Usa la sintaxis moderna: `X | None`, genéricos PEP 695 (`def f[T](x: T) -> T`, `type Alias = ...`), `typing.Self`, `enum.StrEnum`.
- `ruff format` y `ruff check` sin errores; longitud de línea 100.
- Docstrings y comentarios en español, breves, que expliquen el porqué. No documentes lo obvio.
- Valores enumerados que ve el usuario como `StrEnum` con los valores exactos de la guía de la CLI (apéndice A de `docs/brdx-cli-modulos.md`): estados de corrida y de paso, categorías y estados de pendiente, clases de decisión, origen de valores, niveles de confianza del despacho, alias de modelo, tipos de fuente.

## Estructura

- Layout `src/`: paquete `brdx` (aplicación) y paquete `brdx_bench` (evaluador). `brdx` nunca importa `brdx_bench`; hay una prueba que lo verifica.
- Dependencias entre capas: `cli` → servicios de dominio (`indice`, `analisis`, `extraccion`, ...) → `db`, `clientes`, `ia`. El dominio no importa `cli` ni lee variables de entorno o archivos de configuración directamente: recibe un objeto de configuración ya validado.
- Modelos que cruzan fronteras (representación intermedia, respuestas de modelos, modelo del BRD, configuración, salidas `--json`) con **pydantic v2**; valores internos con `dataclasses` (`slots=True`, `frozen=True` cuando se pueda).
- Acceso a PostgreSQL con **psycopg 3** y consultas parametrizadas; SQL explícito, sin ORM. Cargas masivas con `COPY`.

## Patrón "nunca falla"

Toda unidad de trabajo (una tarea de la cola: parsear un programa, interpretar una decisión, dibujar un diagrama) tiene una frontera que convierte cualquier falla en un **pendiente** registrado y deja seguir a la corrida. Nombres orientativos:

```python
def ejecutar_tarea(tarea: Tarea, ctx: Contexto) -> ResultadoTarea:
    with ctx.seguimiento.tramo("tarea", tipo=tarea.tipo, objetivo=tarea.objetivo) as tramo:
        try:
            return tarea.ejecutar(ctx)
        except FallaExterna as exc:  # gateway caído, cuota, tiempo agotado: ya se reintentó
            pendiente = Pendiente.desde_excepcion(exc, categoria=CategoriaPendiente.FALLA_EXTERNA, tarea=tarea)
        except Exception as exc:  # frontera de la tarea: nunca se propaga
            pendiente = Pendiente.desde_excepcion(exc, categoria=CategoriaPendiente.ERROR_INTERNO, tarea=tarea)
        ctx.pendientes.registrar(pendiente)  # misma transacción que el evento de seguimiento
        tramo.marcar_falla(pendiente)
        return ResultadoTarea.con_pendiente(pendiente)
```

- Solo la frontera de la tarea captura `Exception`. Dentro, captura excepciones específicas y conviértelas en resultados parciales con su pendiente: un programa que no parsea entero sigue con el escáner léxico tolerante; un hueco de parseo deja los campos sin origen y sus decisiones en pendiente.
- Cada pendiente lleva todos los campos del apéndice A.2: identificación (ID estable `PEN-<APP>-NNNN`, corrida, commit, aplicativo, programa, líneas), causa (categoría y causa técnica), evidencia (fragmento con contexto), impacto, acción y quién la hace, reproducción (comando, versiones, caso anonimizado) e historial.
- Categorías: `parseo`, `referencia-sin-resolver`, `fuente-faltante`, `lenguaje-no-soportado`, `codificacion`, `clasificacion-dudosa`, `falla-ia`, `falla-externa`, `error-interno`.
- La corrida solo pasa a `en-pausa` si no puede leer el repositorio o la base. Nunca uses `sys.exit()` fuera del punto de entrada de la CLI; los códigos de salida salen de un `IntEnum` con los valores 0 a 6 de la sección 2.7 de la guía.
- El último paso de una corrida (informe de cobertura y BRD) se ejecuta siempre, aunque fallen los anteriores.
- Cada camino de falla nuevo necesita una prueba en `tests/fallas/`.

## Seguimiento y logs

- Cada corrida, paso, tarea, llamada a modelo y artefacto es un tramo con identificadores al estilo OpenTelemetry (traza de 16 bytes y tramo de 8 bytes, en hexadecimal) y el de su padre.
- Los eventos se escriben en la misma transacción que el resultado que registran: no hay resultado sin registro.
- Logs con `logging` de la biblioteca estándar, en JSON a stdout, con `corrida`, `paso`, `tarea`, `traza` y `tramo`. No uses `print` fuera de la salida de la CLI.
- Nunca registres secretos. Los prompts y las respuestas van a las tablas de seguimiento, no a los logs.

## Archivos y rutas

- `pathlib.Path` siempre; nunca concatenes rutas con texto. Las rutas pueden tener paréntesis y espacios (`BA(1)/src/...`).
- Abre los fuentes del repositorio analizado en binario y decodifícalos con la página de códigos detectada o configurada; conserva el mapeo de líneas para las anclas. En cualquier otro archivo de texto indica `encoding="utf-8"`.
- Todo acceso al repositorio analizado pasa por el lector con perfil de visibilidad (`brdx.repo`), que aplica `indice.incluir` y `indice.excluir` de `config/brdx.yaml`. Nunca abras rutas del sintético por fuera de ese lector.
- Las anclas se guardan relativas a la raíz del repositorio, con `/`, más el commit y el rango de líneas.

## Determinismo y rendimiento

- Mismo commit, configuración y modelos producen las mismas salidas: ordena colecciones antes de escribirlas, no dependas del orden de `set`, usa `hashlib.sha256` para huellas y fechas en UTC.
- El repositorio tiene 60 M de líneas: procesa en streaming y por archivo, sin cargar todo en memoria; inserta en lotes; mide tiempo y memoria de cada etapa (van a `rendimiento.xlsx`).
- El trabajo pesado corre en los workers a través de la cola en PostgreSQL; la CLI solo encola y sigue el avance.

## Seguridad

- Nada de `eval`, `exec` ni `pickle` sobre datos externos. YAML con `safe_load` o el cargador validado de la configuración.
- Al extraer archivos (`brdx sync --archivo`, libros de revisión, paquetes), valida rutas contra recorrido de directorios (`..`, rutas absolutas, enlaces).
- `subprocess` con lista de argumentos, sin `shell=True`, y con tiempo límite.
- Los XML de Office se leen y escriben con `python-docx`, `docxtpl` y `openpyxl`, sin resolver entidades externas.
- Desactiva la telemetría de cualquier librería que la tenga.
