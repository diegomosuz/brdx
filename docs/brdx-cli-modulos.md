# brdx: guía de la línea de comandos por módulo

> **Estado:** especificación de diseño, versión 0.2 del 14 de diciembre de 2026, con los ejemplos adaptados al repositorio sintético v2. La CLI todavía no existe: los comandos, parámetros y valores de esta guía son la propuesta que se construye en la fase 0, coherente con el documento de diseño (versión 3). Pueden ajustarse durante la construcción, y `brdx` es un nombre provisional.
>
> **Documento de diseño:** [Diseño de arquitectura: extracción de reglas de negocio y BRD desde Altamira](https://claude.ai/artifact/Hgw3V12EMZmk1WT4U2jzHe)
>
> **Ejemplos:** salvo que se diga otra cosa, usan el repositorio sintético v2 (commit `329c914`) y la funcionalidad de alta de cuentas de BG, con sus dos puntos de entrada: la transacción BG01 y el alta ampliada de BG1C0510. Las salidas de consola y las cifras son ilustrativas.

## Contenido

1. Cómo está organizada la guía
2. Conceptos comunes: invocación, carpetas, opciones globales, identificadores, salidas, configuración, estados y códigos de salida
3. Módulo 1. Exploración del aplicativo
4. Módulo 2. Descubrimiento de funcionalidades
5. Módulo 3. Contraste con el catálogo de ICBC
6. Módulo 4. Validación con analistas
7. Módulo 5. Extracción detallada
8. Módulo 6. Generación del BRD y validación con negocio
9. Transversal A. Seguimiento de corridas
10. Transversal B. Mejora continua
11. Apéndice A. Valores de referencia
12. Apéndice B. Sesión de punta a punta para BG
13. Apéndice C. Referencia rápida de comandos

---

## 1. Cómo está organizada la guía

Los seis módulos siguen las seis etapas del procedimiento que pidió el banco: exploración, descubrimiento, contraste, validación con analistas, extracción detallada y generación del BRD. Los módulos 1 a 4 corren por aplicativo (el 1, además, una vez por commit) y dejan un catálogo confirmado de funcionalidades. Los módulos 5 y 6 corren por funcionalidad y producen su BRD.

El seguimiento y la mejora continua no son etapas: sirven a todos los módulos y se describen al final como secciones transversales.

| Módulo | Etapa del banco | Comandos | Frecuencia | Resultado principal |
|---|---|---|---|---|
| 1. Exploración | 1. Exploración del aplicativo | `brdx-preflight`, `doctor`, `models probe`, `bench`, `sync`, `index`, `sources` | Al instalar y una vez por commit | Índice del repositorio, fichas de los modelos, fuentes registradas |
| 2. Descubrimiento | 2. Descubrimiento de funcionalidades | `discover` | Por aplicativo | Inventario de funcionalidades derivado del código |
| 3. Contraste | 3. Contraste con el catálogo de ICBC | `discover compare` | Por aplicativo y por documento del banco | Matriz de contraste |
| 4. Validación | 4. Validación con analistas | `discover review export`, `discover review import`, `discover show` | Por aplicativo, en iteraciones | Catálogo confirmado y versionado |
| 5. Extracción | 5. Extracción detallada | `run`, `scope`, `analyze`, `extract`, `verify`, `review` | Por funcionalidad | Reglas con evidencia e informe de cobertura |
| 6. BRD | 6. Generación del BRD | `build`, `validate` | Por funcionalidad y por versión | BRD .docx y paquete de entrega |
| Transversal A | Seguimiento | `status`, `track`, `logs`, `cancel` | Siempre | Estado y línea de tiempo de cada corrida |
| Transversal B | Mejora continua | `run --solo-pendientes`, `improve export`, `diff`, `config` | Después de cada corrida | Paquete de mejora y comparación entre corridas |

### Relación con los siete pasos del pipeline

El documento de diseño describe un pipeline de siete pasos por funcionalidad. Cada paso tiene su comando y pertenece a un módulo:

| Paso del pipeline | Comando | Módulo |
|---|---|---|
| 1. Sincronizar e indexar | `brdx sync`, `brdx index` | 1 |
| 2. Proponer el perímetro | `brdx scope` | 5 |
| 3. Analizar el perímetro | `brdx analyze` | 5 |
| 4. Extraer e interpretar | `brdx extract` | 5 |
| 5. Verificar y medir cobertura | `brdx verify` | 5 |
| 6. Generar el BRD | `brdx build` | 6 |
| 7. Registrar validaciones | `brdx validate` | 6 |

`brdx run` encadena los pasos 1 a 6. El paso 7 depende de las sesiones con negocio y se registra aparte.

### Flujo típico

```bash
brdx-preflight                      # una vez, antes de instalar (script en el servidor)
brdx doctor                         # después de instalar o actualizar
brdx models probe                   # al instalar y al cambiar de modelo
brdx bench                          # al instalar cada versión
brdx sync && brdx index             # una vez por commit
brdx sources add ...                # cada vez que el banco entrega una fuente
brdx discover --app BG              # barrido del aplicativo
brdx discover compare ...           # cuando llega la documentación del banco
brdx discover review export|import  # iteraciones con los analistas
brdx run --caso FUN-BG-001          # extracción y BRD de una funcionalidad
brdx review export|import           # revisión por excepción con los funcionales expertos
brdx validate add ... && brdx build # bitácora de validación y nueva versión del BRD
```

---

## 2. Conceptos comunes

### 2.1 Cómo se invoca

La aplicación se opera por SSH desde la carpeta de instalación del servidor. Cada comando corre en un contenedor efímero del servicio `cli`:

```bash
cd /opt/brdx
docker compose run --rm cli brdx <comando> [opciones]
```

Para no escribir el prefijo en cada comando, se sugiere un alias en el `~/.bashrc` del usuario operador. Todos los ejemplos de esta guía lo usan:

```bash
alias brdx='docker compose -f /opt/brdx/docker-compose.yml run --rm cli brdx'

brdx --help          # comandos disponibles
brdx run --help      # parámetros de un comando
brdx --version       # versión de la aplicación y digest de cada imagen
```

Tres cosas que conviene saber:

- **La CLI no hace el trabajo pesado.** Lo encola en PostgreSQL y lo procesan los servicios `worker`, `parser` y `render`. Por eso un corte de SSH o un Ctrl+C solo desconectan la consola: la corrida sigue. Para detenerla se usa `brdx cancel`.
- **Los comandos largos aceptan `--detach`.** Devuelven el ID de la corrida enseguida, y el avance se sigue con `brdx status` o `brdx track --follow`.
- **`brdx-preflight` es la excepción.** Es un script de shell que corre directamente en el servidor, antes de instalar, y no usa contenedores.

### 2.2 Carpetas montadas

| En el servidor | En el contenedor | Acceso | Contenido |
|---|---|---|---|
| `/opt/brdx/config` | `/config` | Solo lectura | Configuración (sección 2.6) |
| `/opt/brdx/entrada` | `/entrada` | Solo lectura | Lo que llega de afuera: documentación del banco, fuentes complementarias, libros revisados, archivo del commit |
| `/opt/brdx/salidas` | `/salidas` | Lectura y escritura | Todo lo que produce la aplicación (sección 2.5) |
| `/opt/brdx/repo` | `/repo` | Solo lectura; solo `brdx sync` escribe | Copia del repositorio fijada a un commit |
| `/opt/brdx/secretos` | `/run/secrets` | Solo lectura, permisos 600 | Secretos de Docker: clave del gateway, credenciales de Git y CA interna |
| Volumen `db` | Interno | Solo PostgreSQL | Índice, grafo, reglas, evidencias, cola de tareas, caché de IA, seguimiento y fuentes registradas |

Para pasarle un archivo a la aplicación, cópialo a `/opt/brdx/entrada` desde tu laptop (por ejemplo con `scp`) y nómbralo como `/entrada/<archivo>` en el comando. Para llevarte un resultado, cópialo desde `/opt/brdx/salidas`.

### 2.3 Opciones globales

Valen para todos los comandos `brdx`. Las que no aplican a un comando se ignoran con un aviso.

| Opción | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--perfil` | `pwc`, `banco` | El campo `perfil` de `config/modelos.yaml`, o la variable `BRDX_PERFIL` | Gateway y modelos que se usan. Con `pwc` la aplicación solo acepta el repositorio sintético |
| `--commit` | SHA de Git, completo o abreviado (7 caracteres o más) | La línea base vigente, que fija `brdx sync --linea-base` | Commit sobre el que se trabaja, en los comandos que leen el repositorio |
| `--config` | Ruta dentro del contenedor | `/config` | Carpeta de configuración |
| `--salida` | Ruta dentro del contenedor | `/salidas` | Carpeta raíz de las salidas |
| `--detach` | Bandera | Apagada | Lanza en segundo plano y devuelve el ID de la corrida. Solo en comandos largos: `index`, `bench`, `models probe`, `discover`, `discover compare`, `run` y los pasos sueltos |
| `--json` | Bandera | Apagada | Salida de consola en JSON, para scripts |
| `--verbose`, `--quiet` | Banderas | Detalle normal | Más o menos detalle en la consola. No cambia lo que se registra en el seguimiento |
| `--help` | Bandera | | Ayuda del comando |
| `--version` | Bandera | | Versión de la aplicación y digest de cada imagen |

**Precedencia de valores:** opción del comando, después variable de entorno, después archivo de configuración y, por último, el valor interno. `brdx config show` dice el valor efectivo de cada parámetro y de dónde sale.

**Variables de entorno:** `BRDX_PERFIL`, `BRDX_CONFIG` y `BRDX_SALIDA`, equivalentes a `--perfil`, `--config` y `--salida`.

### 2.4 Identificadores

| Objeto | Formato | Ejemplo | Notas |
|---|---|---|---|
| Corrida | `C-NNNN` | `C-0007` | Una sola secuencia en el servidor para todos los tipos de corrida: índice, sondeo, bench, descubrimiento, contraste y extracción |
| Commit | SHA de Git | `329c914` | Identifica la línea base analizada; el BRD lo declara en 1.1 |
| Aplicativo | Código del catálogo de aplicativos y módulos | `BG`, `AC`, `AI`, `AL`, `AS`, `B1`, `PQ` | Sale de `config/aplicativos.yaml` y no siempre coincide con la carpeta: en el sintético, `BA(1)` usa `B1` y `BT(1)` usa `BT`. Un módulo tiene su propio código y declara su aplicación madre: `PQ` es un módulo de `BG(1)` |
| Funcionalidad | `FUN-<APP>-NNN-<Nombre>` | `FUN-BG-001-AltaCuenta` | Se puede escribir abreviado: `FUN-BG-001`. FUN no es un prefijo de la plantilla: identifica la unidad de entrega, un BRD. El código es el del aplicativo o módulo de su punto de entrada principal, como `FUN-PQ-001` para una funcionalidad del módulo PQ |
| Ítem del catálogo del banco | `CAT-<APP>-NNN`, más el ID del banco si existe | `CAT-BG-014` | Lo asigna la normalización del módulo 3 |
| Elemento del BRD | `[PREFIJO]-[SISTEMA]-[Número]-[Descripción]` | `RN-BG-003-ImporteInicialCero`, `CU-BG-001-AltaCuenta` | Prefijos de la plantilla: CU, RN, DPN, MFI, DJF, DD, ESC, DCF, SM, MT, RNF, RYA y ERR. El sistema es el aplicativo o módulo donde vive el elemento: una regla de AI que usa el alta de BG es `RN-AI-…`, y una del módulo PQ es `RN-PQ-…` |
| Pendiente | `PEN-<APP>-NNNN` | `PEN-AL-0003` | Estable entre corridas mientras la causa siga |
| Fuente complementaria | `FTE-NNN` | `FTE-007` | Asignado por `brdx sources add` |
| Validación | `VAL-NNNN` | `VAL-0003` | Evento de la bitácora de la sección 4 del BRD |
| Versión del catálogo | `vN` | `v2` | Sube con cada importación del libro de validación |
| Versión del BRD | `X.Y` | `0.3`, `1.0` | Política en la sección 8.1 |

Los IDs nunca se reutilizan: una funcionalidad descartada o una regla retirada conserva su número como retirado. Los números de los ejemplos son ilustrativos: los asigna el registro de IDs.

### 2.5 Dónde quedan las salidas

Nada se sobrescribe: cada corrida escribe en su propia carpeta, con un `corrida.json` que resume la corrida y la huella de su configuración.

```text
/salidas
├── doctor/<fecha-hora>/                       informe de brdx doctor
├── modelos/<perfil>/                          fichas de los modelos (brdx models probe)
├── bench/<versión>/<perfil>/C-0002/           informe del banco de pruebas
├── index/<commit>/C-0001/                     informes de indexación
├── descubrimiento/BG/
│   ├── C-0003/                                inventario de funcionalidades (brdx discover)
│   ├── C-0005/                                lista normalizada y matriz de contraste
│   └── catalogo/                              libros de validación y catálogo confirmado por versión
├── funcionalidades/FUN-BG-001-AltaCuenta/
│   └── C-0007/                                scope.yaml, manifiesto, análisis, cobertura,
│                                              revisión, BRD, anexos y diagramas
├── mejora/C-0007/                             paquete de mejora para desarrollo
└── entregas/                                  paquetes de entrega con sumas SHA-256
```

### 2.6 Configuración montada

Todo lo que depende del banco es configuración, no código. Ajustarla en el servidor no requiere una imagen nueva ni otro escaneo de Trivy, y cada corrida registra la huella de la configuración con que corrió.

| Archivo | Qué define | Quién lo ajusta |
|---|---|---|
| `brdx.yaml` | Repositorio y línea base, página de códigos por defecto y por patrón de ruta, concurrencia, cuota de tokens por corrida, retención del seguimiento y política de versiones del BRD | Líder técnico |
| `modelos.yaml` | Perfiles `pwc` y `banco`: URL, nombre del secreto de la clave, alias `clasificador`, `redactor` y `verificador`, red y reintentos | Líder técnico |
| `aplicativos.yaml` | Catálogo de aplicativos y módulos: código, carpeta, nombre oficial, prefijo de ID y, para cada módulo, su aplicación madre, como los siete módulos de `BG(1)` en el sintético | Equipo, con el catálogo de aplicativos y módulos de ICBC |
| `convenciones.yaml` | Convención de nombres por entorno, solo como apoyo, y patrones de las rutinas TC y de arquitectura. En el real: posiciones 1 y 2 para el sistema o módulo, 3 y 4 para el tipo (1C, 2C, 3C, 4C, 7C, 9C). El sintético v2 usa la misma, con persistencia en `xx2C1nnn` y nombres fuera del patrón como `BG4CTR10` | Equipo |
| `catalogos.yaml` | Perfil de cada catálogo de `00_catalog`: qué columna es transacción, programa, copybook, campo o código de error | Lo propone `brdx index`; el equipo lo confirma |
| `resoluciones.yaml` | Mapeos de transacción a programa, destinos de llamadas dinámicas, copybooks o PROCs ausentes y lógica de despachadores centrales, cada uno con justificación, autor y fecha | Equipo |
| `frontera.yaml` | Rutinas técnicas confirmadas, cajas negras con su contrato y decisiones de frontera | Equipo, con el funcional experto |
| `sinonimos.yaml` | Diccionario de sinónimos funcionales y técnicos, por ejemplo alta, apertura y creación, o cuenta, CTA y caja de ahorro | Equipo |
| `umbrales.yaml` | Compuertas, precisión objetivo, tamaño de la muestra de revisión, umbral de las propuestas del contraste y confianza mínima | Líder técnico |
| `prompts/` | Prompts versionados por tarea y por familia de modelo | Desarrollo; se ajustan en el banco sin imagen nueva |

**Secretos de Docker**, nunca en archivos de configuración ni en imágenes: `llm_api_key` (clave del gateway), `git_credenciales` (solo lectura) y `ca_interna` (opcional, certificados internos).

Ejemplo ilustrativo de `resoluciones.yaml`, con nombres ficticios:

```yaml
# config/resoluciones.yaml
despacho:
  - transaccion: XX01
    programa: XX1C0000
    justificacion: "El comentario de cabecera y el EVALUATE de XX1C0000 coinciden"
    autor: "Líder técnico PwC"
    fecha: 2027-01-20

llamadas_dinamicas:
  - origen: { programa: XX2C0100, lineas: "412-415" }
    variable: WS-PGM-DESTINO
    destinos: [XX7C0010]
    justificacion: "Confirmado por el funcional experto de XX en la sesión VAL-0004"
    autor: "Líder técnico PwC"
    fecha: 2027-01-22

ausentes:
  - tipo: copybook
    nombre: ARQCOM01
    tratamiento: caja-negra
    justificacion: "Copybook de arquitectura que no está en la extracción"
    autor: "Líder técnico PwC"
    fecha: 2027-01-22
```

Después de cambiar la configuración: `brdx config check` para validarla y `brdx run --caso <ID> --solo-pendientes` para reprocesar solo lo afectado.

### 2.7 Estados y códigos de salida

**Estados de una corrida**

| Estado | Significado |
|---|---|
| `en-cola` | Esperando que haya workers libres |
| `en-curso` | Procesando |
| `en-pausa` | No puede leer el repositorio o la base. Lo hecho se conserva y se retoma con `--reanudar` |
| `completa` | Terminó y todas las compuertas se cumplen. En un descubrimiento: todos los puntos de entrada quedaron asignados o descartados con motivo |
| `con-pendientes` | Terminó con alguna compuerta sin cumplir: el BRD sale como borrador y el informe de cobertura dice qué falta y cómo cubrirlo |
| `cancelada` | La detuvo el operador con `brdx cancel`. Lo hecho se conserva y se puede retomar |

**Estados de un paso**, como los muestra `brdx track`: `pendiente`, `en-curso`, `correcto`, `reutilizado` (se tomó de otra corrida, por ejemplo el índice del mismo commit), `propuesto` (perímetro sin confirmar), `confirmado`, `en-revision` (hay elementos esperando a un funcional experto), `con-pendientes` y `omitido` (fuera del rango `--desde`/`--hasta`).

**Códigos de salida**

| Código | Significado |
|---|---|
| 0 | Terminó y cumple: compuertas cumplidas, importación sin errores o chequeos en OK. Con `--detach`, la corrida quedó en cola |
| 1 | Error interno de la CLI. Si la corrida había empezado, queda registrada con su punto de control y se retoma con `--reanudar` |
| 2 | Uso incorrecto: opción o valor inválido. No se ejecutó nada |
| 3 | Terminó con pendientes o advertencias: BRD borrador, filas rechazadas en una importación, chequeos con advertencias o una métrica del bench por debajo de la referencia |
| 4 | En pausa: no se pudo leer el repositorio o la base |
| 5 | Configuración inválida. No se ejecutó nada |
| 6 | Un chequeo de `brdx doctor` o de `brdx-preflight` falló |

Ninguna corrida termina con error por un problema del código analizado, de un modelo o de una fuente faltante: lo registra como pendiente, con su causa y su acción, y sigue.

---

## 3. Módulo 1. Exploración del aplicativo

**Descripción.** Prepara el entorno y construye el índice de todo el repositorio para un commit. Comprueba el servidor y los modelos, mantiene la copia del repositorio, indexa todos los aplicativos y registra las fuentes complementarias que entrega el banco.

**Para qué sirve.**

- Saber qué hay en BG y en los aplicativos que llama antes de descubrir o extraer: programas por tipo, líneas, transacciones, pantallas, tablas, jobs, lenguajes, codificación y dependencias con otros aplicativos.
- Medir el volumen que el banco no conoce, para estimar plazos y cantidad de BRD.
- Dejar listo el índice que reutilizan todas las corridas de descubrimiento y de extracción del mismo commit (paso 1 del pipeline).
- Detectar temprano lo que limita la cobertura: lenguajes no soportados, archivos que no se decodifican, huecos de parseo, despachadores centrales y llamadas dinámicas.

**Cuándo se ejecuta.** Al instalar o actualizar una versión (`brdx-preflight`, `doctor`, `models probe`, `bench`), una vez por commit (`sync`, `index`) y cada vez que el banco entrega una fuente (`sources add`).

| Comando | Qué hace | Dónde corre | Consume modelo |
|---|---|---|---|
| `brdx-preflight` | Mide el servidor antes de instalar | Servidor, como script | No |
| `brdx doctor` | Comprueba la instalación | Contenedor `cli` | Una llamada mínima por alias, sin código |
| `brdx models probe` | Arma la ficha de cada modelo | Workers | Sí, acotado, con código sintético |
| `brdx bench` | Repite la evaluación sintética | Workers | Sí, con código sintético |
| `brdx sync` | Prepara la copia del repositorio | Contenedor `cli` | No |
| `brdx index` | Indexa el repositorio (paso 1) | Workers y parser | No |
| `brdx sources` | Registra fuentes complementarias | Contenedor `cli` | No |

### 3.1 `brdx-preflight`

**Qué hace.** Script de shell sin dependencias que mide el servidor antes de la primera instalación y antes de cada actualización mayor. No instala ni cambia nada. Su informe vuelve a PwC y ajusta el paquete: arquitectura de las imágenes, script equivalente sin compose y ajustes para Docker rootless.

```bash
sh brdx-preflight.sh [--salida <carpeta>] [--gitlab <url>] [--litellm <url>] [--registro <url>] [--sin-red]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--salida` | Carpeta del servidor | `./preflight-<servidor>-<fecha>` | Dónde deja el informe: un `.txt` para leer y un `.json` para PwC |
| `--gitlab` | URL del proyecto en GitLab | Sin valor: no prueba Git | Prueba resolución de nombres, TLS y acceso de lectura a Xintiandi/mainframe-source |
| `--litellm` | URL de LiteLLM | Sin valor: no prueba el gateway | Prueba resolución, TLS y que responda la lista de modelos. No envía código |
| `--registro` | URL del registro de imágenes | Sin valor | Prueba el acceso al registro interno del banco, si lo hay |
| `--sin-red` | Bandera | Apagada | Solo chequeos locales |

**Qué mide**

| Chequeo | Si resulta distinto de lo esperado |
|---|---|
| Versión de SUSE | Se informa; no bloquea |
| Arquitectura | Si no es x86_64, PwC entrega imágenes linux/arm64 |
| CPU, memoria y disco libre | Se ajustan las réplicas y los límites del compose |
| Docker Engine | Debe cumplir la versión mínima que se fija en la fase 0 |
| docker compose v2 | Si no está, se usa el script equivalente con `docker run` |
| Modo rootless | Si Docker es rootless, se aplican los ajustes de volúmenes y permisos |
| Permisos del usuario SSH | Si no puede usar Docker, se pide a infraestructura |
| Montajes y redes | Si hay restricciones de bind mounts o redes, se adapta el compose |
| Proxy y certificados | Se configuran en `modelos.yaml` (`red`) y en los secretos |
| Acceso a GitLab y a LiteLLM | Si no se autoriza clonar, se usa el archivo del commit (`brdx sync --archivo`) |

**Resultado.** Cada chequeo sale como `OK`, `ADVERTENCIA` o `FALLA`, con la acción sugerida. Código de salida: 0 si todo está en OK, 3 si hay advertencias y 6 si hay al menos una falla.

```bash
# Medición completa, con prueba de GitLab y de LiteLLM
sh brdx-preflight.sh --gitlab https://<gitlab-interno>/xintiandi/mainframe-source \
                     --litellm https://<litellm-del-banco>

# Solo chequeos locales, por ejemplo si la red todavía no está habilitada
sh brdx-preflight.sh --sin-red --salida /tmp/preflight
```

### 3.2 `brdx doctor`

**Qué hace.** Comprueba que la instalación funciona: Git, gateway de modelos, PostgreSQL, volúmenes, recursos y configuración. Se ejecuta después de instalar o actualizar, y cada vez que algo falla.

```bash
brdx doctor [--componente <lista>] [--perfil pwc|banco]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--componente` | `git`, `modelos`, `db`, `volumenes`, `recursos`, `config`, `todo` (lista separada por comas) | `todo` | Qué comprobar |
| `--perfil` | `pwc`, `banco` | El configurado | Qué gateway y qué alias probar |

| Componente | Qué comprueba |
|---|---|
| `git` | Credenciales de solo lectura, acceso al repositorio y que el commit de la línea base esté en la copia local |
| `modelos` | Que la URL responda, que la clave sea válida y que cada alias exista. Hace una llamada mínima por alias, sin código |
| `db` | Conexión, versión del esquema, migraciones pendientes y espacio del volumen |
| `volumenes` | `/repo` en solo lectura, `/salidas` con escritura, `/entrada` legible y espacio libre |
| `recursos` | Réplicas activas de worker, parser y render, memoria y CPU disponibles |
| `config` | Lo mismo que `brdx config check` |

```bash
brdx doctor
brdx doctor --componente modelos --perfil banco
brdx doctor --componente git,db --json > /tmp/doctor.json
```

```text
Componente  Resultado    Detalle
git         OK           commit 329c914 presente en /repo
modelos     ADVERTENCIA  el alias verificador usa el mismo modelo que redactor
db          OK           esquema 0.3.0, sin migraciones pendientes
volumenes   OK           /salidas con 1,7 TB libres
recursos    OK           worker 4/4, parser 3/3, render 1/1
config      OK           huella 9f2c41
```

### 3.3 `brdx models probe`

**Qué hace.** Mide las capacidades de cada modelo de un perfil y arma su ficha. Ni el banco ni PwC confirmaron esas capacidades, así que se miden: los datos salen de `/model/info` cuando el gateway lo ofrece, como LiteLLM, y si no, de la configuración; si la ventana de contexto no se conoce, se usa un valor conservador configurable. Además prueba la salida estructurada, mide el rendimiento y evalúa el español con un conjunto fijo de reglas del repositorio sintético.

La ficha vigente queda en la base y el adaptador la usa en las corridas siguientes: con ella fija el tamaño de los paquetes de evidencia, la concurrencia inicial, el presupuesto de tokens y los parámetros que omite porque el modelo no los acepta. No modifica los archivos de configuración.

```bash
brdx models probe [--perfil pwc|banco] [--alias <alias>] [--modelo <nombre>] [--rapido]
                  [--repeticiones N] [--concurrencia-max N] [--detach]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--perfil` | `pwc`, `banco` | El configurado | Gateway que se sondea |
| `--alias` | `clasificador`, `redactor`, `verificador`, `todos` | `todos` | Modelos que se sondean, por su alias |
| `--modelo` | Nombre del modelo en el gateway | Sin valor | Sondea un modelo que no está asignado a ningún alias, por ejemplo una versión nueva de DeepSeek, para decidir si conviene asignarlo |
| `--rapido` | Bandera | Apagada | Solo capacidades, con pocas llamadas: sin prueba de rendimiento ni evaluación del español |
| `--repeticiones` | 1 a 20 | 5 | Llamadas por prueba, para medir latencia y estabilidad |
| `--concurrencia-max` | 1 a 32 | 8 | Techo de la prueba de carga; se detiene antes si aparecen rechazos o latencias altas |

**Qué trae la ficha**

| Campo | Valores | Cómo se obtiene |
|---|---|---|
| `ventana_contexto` | Tokens | `/model/info`, configuración o valor conservador |
| `salida_maxima` | Tokens | Igual que la ventana |
| `json_schema` | `si`, `no` | Prueba con `response_format` y un esquema |
| `modo_json` | `si`, `no` | Prueba con el modo JSON |
| `nivel_salida_estructurada` | 1 (JSON Schema), 2 (modo JSON), 3 (esquema en el prompt) | El mejor nivel que pasó las pruebas. En los tres, la respuesta se valida localmente con pydantic |
| `acepta_temperatura` | `si`, `no` | Prueba con temperatura 0 |
| `razonamiento_separado` | `si`, `no` | Si el modelo devuelve razonamiento aparte, como los de tipo DeepSeek, el adaptador lo separa antes de validar el JSON |
| `latencia_p50`, `latencia_p95` | Segundos | Medidas |
| `concurrencia_sostenible` | Llamadas simultáneas | Prueba de carga |
| `espanol` | Porcentaje de respuestas válidas y en español | Conjunto fijo de reglas del sintético |
| `tool_calling`, `embeddings` | Informativos | No se usan; se registran si el gateway los declara |

```text
Fichas del perfil banco
Alias         Modelo           Ventana  Salida  Estructura     Temp.  Razon.  p50    Conc.  Español
clasificador  <modelo-banco>   64k*     8k      2 (modo JSON)  sí     sí      3,1 s  6      100 %
redactor      <modelo-banco>   64k*     8k      2 (modo JSON)  sí     sí      7,4 s  6      98 %
verificador   <modelo-banco>   64k*     8k      3 (en prompt)  no     sí      9,0 s  4      97 %
* valor conservador de la configuración: el gateway no informó la ventana
```

| Tipo de ejecución | Cuándo | Comando |
|---|---|---|
| Completa | Al instalar, al cambiar de modelo o de versión del gateway | `brdx models probe --perfil banco` |
| Rápida | Antes de una corrida larga, para comprobar que nada cambió | `brdx models probe --rapido` |
| De un candidato | Para evaluar un modelo antes de asignarlo a un alias | `brdx models probe --modelo <nombre>` |

**Salida:** `/salidas/modelos/<perfil>/ficha_<alias>.json` y `fichas_<perfil>.xlsx`.

### 3.4 `brdx bench`

**Qué hace.** Corre el banco de pruebas sintético con los modelos del perfil. El repositorio sintético y su verdad de base viajan con cada versión, porque no son código del banco. Mide la extracción (perímetro contra el cierre transitivo de cada caso, reglas contra las 731 evidencias por programa y línea, 239 de los casos originales y 492 de los nuevos, y grafo contra las 6.634 aristas del núcleo), el descubrimiento (29 operaciones, 6 procesos batch y 13 casos nuevos, sin que las variantes de carga cuenten como funcionalidades), el contraste (catálogos simulados con alteraciones conocidas) y, a pedido, el rendimiento del índice sobre el volumen completo. Compara cada resultado con la referencia que PwC midió para esa versión.

Corre en un espacio separado de la base, sin mezclarse con el índice ni con las reglas del repositorio del banco.

**Para qué sirve.** El gateway de PwC no ofrece DeepSeek, así que en desarrollo se evalúa con otros modelos. `brdx bench` repite la misma evaluación en el banco, con DeepSeek, y muestra si un cambio de modelo, de versión o de prompts baja la calidad antes de usarlo en corridas reales.

```bash
brdx bench [--perfil pwc|banco] [--conjunto <lista>] [--casos <lista>] [--comparar-con <referencia>] [--detach]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--perfil` | `pwc`, `banco` | El configurado | Modelos que se evalúan |
| `--conjunto` | `extraccion`, `descubrimiento`, `contraste`, `indice`, `todo` | `todo` | Qué se evalúa. `indice` mide tiempo, memoria y disco del índice sobre los 60 millones de líneas del sintético; tarda horas, así que `todo` no lo incluye, y en el banco el rendimiento se mide sobre el repositorio real |
| `--casos` | Claves de caso del sintético, como `bg_open`, `bg_close` o `BG-V2-01`, o `todos` | `todos` (los de BG) | Limita la extracción a algunos casos, para una medición rápida |
| `--comparar-con` | `referencia`, `ultima` o un ID de corrida | `referencia` | La referencia publicada con la versión, el último bench del servidor o una corrida puntual |

```text
Bench C-0002 · versión 0.4.0 · perfil banco
Conjunto        Métrica                              Referencia  Banco    Diferencia
extracción      evidencias encontradas (731)         98,7 %      97,9 %   -0,8
extracción      precisión de las reglas              96,2 %      95,4 %   -0,8
extracción      aristas del grafo (6.634)            100 %       100 %    0
descubrimiento  casos de la verdad de base (48)      48          48       0
descubrimiento  variantes como funcionalidad         0           0        0
contraste       alteraciones bien clasificadas (12)  12          11       -1
```

**Salida:** `/salidas/bench/<versión>/<perfil>/C-NNNN/informe_bench.xlsx` y `.json`, con métricas, diferencias contra la referencia, consumo de tokens y tiempos. Viaja en el paquete de mejora. Código de salida 0 si iguala o supera los umbrales de la versión, y 3 si alguna métrica cae: no bloquea la operación, pero conviene revisarlo antes de las corridas reales.

| Tipo de ejecución | Cuándo | Comando |
|---|---|---|
| Completa | Al instalar cada versión | `brdx bench --detach` |
| Solo extracción, pocos casos | Después de ajustar prompts | `brdx bench --conjunto extraccion --casos bg_open,BG-V2-01` |
| Contra el último bench | Al cambiar de modelo en LiteLLM | `brdx bench --comparar-con ultima` |
| Rendimiento del índice | En PwC, con cada versión | `brdx bench --conjunto indice --detach` |

### 3.5 `brdx sync`

**Qué hace.** Prepara la copia local del repositorio fijada a un commit: la trae de GitLab (proyecto Xintiandi, repositorio mainframe-source) con credenciales de solo lectura o la importa desde un archivo del commit si no se autoriza clonar. Verifica la integridad y puede fijar el commit como línea base. Es la única operación que escribe en `/repo`; el resto de los servicios lo monta en solo lectura.

```bash
brdx sync [--ref <rama|tag|commit>] [--archivo <ruta> --commit <sha>] [--linea-base] [--verificar]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--ref` | Rama, tag o commit | El de `brdx.yaml` | Qué traer de GitLab. Con una rama, se fija el commit que tenga en ese momento |
| `--archivo` | `/entrada/<archivo>.tar.gz` o `.zip` | Sin valor | Importa el archivo del commit entregado por el banco, en lugar de clonar |
| `--commit` | SHA | Obligatorio con `--archivo` | Declara qué commit representa el archivo; se registra como origen |
| `--linea-base` | Bandera | Apagada | Fija el commit como línea base: es el valor por defecto de `--commit` en todos los comandos y el que el BRD declara en 1.1 |
| `--verificar` | Bandera | Apagada | No trae nada: compara la copia con el commit, archivo por archivo, e informa diferencias |

| Tipo de ejecución | Cuándo | Comando |
|---|---|---|
| Primera copia | Instalación | `brdx sync --ref <commit-extraccion> --linea-base` |
| Extracción nueva | El banco congela un commit nuevo; el anterior se conserva para `brdx diff` | `brdx sync --ref <commit-nuevo> --linea-base` |
| Sin clonar | No se autoriza clonar desde el servidor | `brdx sync --archivo /entrada/mainframe-source-<commit>.tar.gz --commit <commit> --linea-base` |
| Verificación | Para confirmar que la copia no cambió | `brdx sync --verificar` |

### 3.6 `brdx index`

**Qué hace.** Es el paso 1 del pipeline. Indexa todo el repositorio para un commit:

- Inventario de archivos por aplicativo y por tipo, con lenguaje y codificación detectados.
- Parseo de COBOL (con COPY, SQL y CICS), BMS, JCL, DCLGEN y catálogos.
- Grafo de dependencias entre todos los aplicativos: CALL, LINK, XCTL, START, RETURN TRANSID, COPY, tablas y archivos con su operación, y pasos JCL.
- Vínculos de despacho por capas, cada uno con su confianza.
- Perfil de los catálogos de `00_catalog`, sin suponer su contenido.
- Detección de despachadores centrales y de llamadas dinámicas, con sus candidatos.
- Familias de variantes: programas generados desde una misma plantilla, agrupados por una huella estructural que ignora literales y nombres.
- Informe de salud del parseo, con cada hueco y su causa.

Corre una vez por commit y lo reutilizan todas las corridas. Siempre indexa el repositorio completo, porque una funcionalidad cruza aplicativos: `--prioridad` solo cambia el orden.

```bash
brdx index [--commit <sha>] [--completo | --incremental] [--solo-inventario]
           [--prioridad <aplicativos>] [--solo-fallidos] [--codificacion <página>] [--detach]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--commit` | SHA | Línea base | Commit a indexar; debe estar en la copia (`brdx sync`) |
| `--completo` | Bandera | Automático | Reindexa todo, aunque exista un índice anterior |
| `--incremental` | Bandera | Automático | Procesa solo los archivos que cambiaron respecto del índice anterior y lo que depende de ellos. Es el modo por defecto cuando ya hay un índice de otro commit |
| `--solo-inventario` | Bandera | Apagada | Cuenta archivos, líneas, lenguajes y codificación por aplicativo, sin parsear. Tarda minutos y sirve para medir el volumen |
| `--prioridad` | Lista de aplicativos | Ninguna | Parsea primero esos aplicativos y los que ellos llaman, para empezar antes el descubrimiento. El resto se indexa después, en la misma corrida |
| `--solo-fallidos` | Bandera | Apagada | Reprocesa solo los archivos con huecos, fallas de parseo o fallas de decodificación, por ejemplo después de una versión nueva del parser o de cambiar la página de códigos |
| `--codificacion` | `auto`, `utf-8`, `cp1252`, `latin-1`, `cp284`, `cp1145`, `cp037` | `auto` | Fuerza la página de códigos de esta corrida. `auto` prueba UTF-8 y después Windows-1252 y Latin-1; las páginas `cp284`, `cp1145` y `cp037` son EBCDIC, por si llegan archivos sin convertir. La configuración permanente va en `brdx.yaml`, por aplicativo o por patrón de ruta |

**Qué produce** (`/salidas/index/<commit>/C-NNNN/`)

| Archivo | Contenido |
|---|---|
| `informe_indexacion.xlsx` | Inventario por aplicativo: programas por tipo (según la convención y según el código), líneas, transacciones, pantallas, tablas, jobs, lenguajes, codificación y dependencias con otros aplicativos. Incluye la comparación de carpetas que pueden estar duplicadas, como BA(1) con BA, por contenido y por prefijos de miembros, y los módulos agrupados bajo su aplicación madre |
| `salud_parseo.xlsx` | Archivos con huecos o fallas: construcción, línea, mensaje del parser y categoría del pendiente |
| `despacho.xlsx` | Vínculos de transacción a programa y a rama, con su capa y su confianza; despachadores centrales sospechados; llamadas dinámicas con sus candidatos |
| `catalogos.xlsx` | Qué es cada catálogo de `00_catalog` y cada columna, con la evidencia; alimenta `catalogos.yaml` |
| `convencion.xlsx` | Programas cuyo tipo según el código contradice la convención de nombres. Si se contradicen, manda el código |
| `lenguajes.xlsx` | Archivos por lenguaje, incluidos los no soportados, y desde cuántos puntos de entrada se alcanzan |
| `familias.xlsx` | Familias de variantes: huella, cantidad de miembros, aplicativos, miembros y en qué difieren. El descubrimiento muestra cada familia una sola vez |
| `rendimiento.xlsx` | Tiempo, memoria y disco por etapa y por aplicativo, con la proyección al servidor del banco |

```text
$ brdx index --commit 329c914
Índice C-0001 · commit 329c914 · 24 aplicativos y módulos · completa
Programas 40.756 · Copybooks 6.742 · JCL 635 · Mapsets BMS 11 · Líneas COBOL 60.024.210
Parseo 100 % · Huecos 0 · Archivos sin decodificar 0
Transacciones con programa: 71 de 71 (definiciones CICS y EVALUATE del programa de entrada)
Entradas sin transacción ni llamador: 23 (4 online, 19 servicios)
Llamadas dinámicas: 881, resueltas por literal 881 · Despachadores centrales sospechados: 0
Familias de variantes: 221 formas con 39.822 programas
PROCs sin fuente: SYNCOB y SYNBIND, solo en los JCL de compilación
Tiempo, memoria y disco: rendimiento.xlsx
```

| Tipo de ejecución | Cuándo | Comando |
|---|---|---|
| Inventario rápido | Antes de indexar, para medir el volumen | `brdx index --solo-inventario` |
| Completa | Primer índice de la línea base | `brdx index --detach` |
| Con prioridad | Para empezar antes el descubrimiento de BG | `brdx index --prioridad BG --detach` |
| Incremental | Extracción nueva del banco | `brdx index --commit <commit-nuevo> --detach` |
| Reintento de fallas | Versión nueva del parser o cambio de página de códigos | `brdx index --solo-fallidos` |

### 3.7 `brdx sources`

**Qué hace.** Registra las fuentes complementarias que el banco entrega fuera del repositorio, con su tipo, origen, fecha, huella SHA-256 y vigencia. Lo que se deriva de una fuente la cita como evidencia, igual que a una reunión. Al sumar una fuente, la aplicación marca lo que depende de ella para que `brdx run --solo-pendientes` lo reprocese.

| Subcomando | Qué hace |
|---|---|
| `brdx sources add` | Registra una fuente |
| `brdx sources list` | Lista las fuentes, con filtros `--tipo`, `--aplicativo` y `--vigencia` |
| `brdx sources show <FTE>` | Muestra una fuente: metadatos, qué se leyó de ella y qué reglas y pendientes dependen de ella |
| `brdx sources retire <FTE> --motivo "<texto>"` | La retira con motivo. No se borra: lo que dependía de ella vuelve a pendiente |

```bash
brdx sources add --tipo <tipo> --archivo /entrada/<archivo> --origen "<quién la entregó>"
                 [--fecha AAAA-MM-DD] [--vigencia vigente|historica] [--aplicativos <lista>]
                 [--reemplaza <FTE>] [--descripcion "<texto>"]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--tipo` | Ver la tabla siguiente | Obligatorio | Clase de fuente; decide cómo se lee |
| `--archivo` | `/entrada/<archivo>` | Obligatorio | Se copia al almacén de fuentes con su huella; después el original puede borrarse de `/entrada` |
| `--origen` | Texto | Obligatorio | Quién la entregó y por qué medio |
| `--fecha` | AAAA-MM-DD | Fecha de la carga | Fecha de la información, no de la carga |
| `--vigencia` | `vigente`, `historica` | `vigente` | Una fuente histórica, como Jobtrack, sirve para proponer y no para afirmar |
| `--aplicativos` | Lista de códigos o `todos` | `todos` | Alcance de la fuente |
| `--reemplaza` | `FTE-NNN` | Sin valor | Nueva versión de una fuente: la anterior pasa a histórica |
| `--descripcion` | Texto | Sin valor | Obligatoria con `--tipo otro` |

**Tipos de fuente**

| Tipo | Formato esperado | Qué mejora |
|---|---|---|
| `ddl` | `.sql`, `.ddl` o `.txt` | Claves, foráneas y controles como evidencia directa, en lugar de restricciones inferidas del manejo de SQLCODE |
| `csd` | Salida de DFHCSDUP (LIST o EXTRACT) o equivalente RDO | Vínculo oficial de transacción a programa: capa de confianza `oficial` |
| `controlm` | Exportación de Control-M | Cadenas y dependencias batch vigentes |
| `jobtrack` | `.xlsx`, `.csv` o `.txt` | Orden batch propuesto; se registra como histórica |
| `catalogo-tc` | `.xlsx`, `.csv`, `.docx` o `.pdf` | Nombre y significado funcional de cada tabla corporativa |
| `valores-tc` | `.xlsx` o `.csv` | Valor vigente de una tabla corporativa, con su fecha, en los diagramas de decisión (2.3) |
| `parametros-producto` | `.xlsx` o `.csv` | Parametrizaciones de productos y subproductos que deciden reglas |
| `vsam` | Salida de IDCAMS (DEFINE CLUSTER o LISTCAT) | Claves y organización de los archivos |
| `catalogo-aplicativos` | `.xlsx`, `.docx` o `.pdf` | Nombres oficiales de aplicativos y módulos en el BRD y en el mapa de interacciones |
| `catalogo-funcionalidades` | `.docx`, `.pdf` o `.xlsx` | Referencia para el contraste del módulo 3 |
| `otro` | Cualquiera | Información puntual, citada como evidencia con su descripción |

```bash
brdx sources add --tipo catalogo-tc --archivo /entrada/catalogo_tablas_corporativas.xlsx \
  --origen "Experto de ICBC, entrega por correo" --fecha 2027-01-15

brdx sources add --tipo jobtrack --archivo /entrada/jobtrack_BG.xlsx --vigencia historica \
  --aplicativos BG --origen "ICBC, cadenas históricas de Jobtrack"

brdx sources add --tipo valores-tc --archivo /entrada/valores_tc_lote2.xlsx \
  --origen "ICBC, respuesta a la lista de pedidos de C-0007" --reemplaza FTE-004

brdx sources list --tipo valores-tc
brdx sources show FTE-007
brdx run --caso FUN-BG-001 --solo-pendientes   # reprocesa lo que dependía de la fuente
```

### 3.8 Situaciones frecuentes en la exploración

| Situación | Qué hace la aplicación | Qué haces tú |
|---|---|---|
| Un programa no parsea | Aísla el hueco y sigue con el resto del programa. Si falla entero, un escáner léxico tolerante extrae al menos COPY, CALL, LINK y EXEC SQL, y el programa queda como pendiente de parseo | Nada en el momento: el pendiente viaja en el paquete de mejora |
| Archivos que no se decodifican | Los inventaría como pendientes de codificación | Ajusta la página de códigos en `brdx.yaml` y ejecuta `brdx index --solo-fallidos` |
| Programas en PL/I, Assembler, Easytrieve o REXX | Los inventaría y mide desde cuántos puntos de entrada se alcanzan | Decide con PwC si su peso justifica agregar soporte |
| Sospecha de un despachador central | Lo señala en `despacho.xlsx` | Documenta su lógica una sola vez en `resoluciones.yaml` |
| Sin acceso a GitLab | `brdx sync` no trae nada y `brdx doctor` lo marca | Pide el archivo del commit y usa `brdx sync --archivo` |
| El gateway no soporta JSON Schema | La ficha baja al nivel 2 o 3 | Nada: el adaptador usa el mejor nivel disponible |

---

## 4. Módulo 2. Descubrimiento de funcionalidades

**Descripción.** Barre un aplicativo sobre el índice y arma el inventario de sus funcionalidades a partir del código. Detecta los puntos de entrada, los agrupa en funcionalidades candidatas por lo que comparten en el grafo, y el modelo nombra y describe cada candidata sobre un paquete de evidencia acotado. Lista aparte las rutinas de arquitectura y las técnicas, y todo lo que no pudo agrupar o describir, con su motivo.

**Para qué sirve.**

- Responder qué funcionalidades tiene BG según su código, sin depender de la documentación del banco, que no es exhaustiva y sirve como referencia de validación (módulo 3).
- Dar la base del catálogo confirmado (módulo 4) y de la extracción por funcionalidad (módulo 5).
- Medir el volumen: cuántas funcionalidades hay y, por lo tanto, cuántos BRD.

**Cuándo se ejecuta.** Una vez por aplicativo después de indexar, y otra vez cuando llega una extracción nueva del repositorio.

**Cómo trabaja**

1. **Puntos de entrada.** Todo lo que puede iniciar un comportamiento observable: transacciones CICS resueltas por las capas de despacho, programas online que reciben una pantalla o una COMMAREA y que ningún programa del repositorio llama, ramas de un programa que atiende varias operaciones, jobs JCL y sus pasos, y servicios que otros aplicativos invocan.
2. **Agrupación.** Los puntos de entrada se agrupan por lo que comparten: el servicio que llaman, las tablas que escriben con su operación (alta, modificación, baja o consulta), la pantalla u operación de catálogo que los une y sus nombres. Un programa que atiende muchas operaciones se recorta por rama, y los programas generados desde una misma plantilla se muestran una sola vez, como familia de variantes.
3. **Descripción con IA.** Una llamada por candidata, no por programa: el modelo recibe títulos de pantalla, comentarios de cabecera, operación de catálogo, tablas con su operación, mensajes que se emiten y aplicativos que se llaman, y devuelve nombre funcional, descripción breve, tipo y las evidencias que usó.
4. **Identificación.** Cada candidata recibe un ID estable, `FUN-BG-NNN-Nombre`, ligado a la huella de sus puntos de entrada. Si el punto de entrada está en un módulo, el ID lleva el código del módulo, como `FUN-PQ-001`.

```bash
brdx discover --app <código> [--commit <sha>] [--tipos <lista>] [--agrupacion estricta|normal|amplia]
              [--sin-ia] [--reanudar <C-NNNN>] [--detach]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--app` | Código del aplicativo | Obligatorio | Aplicativo que se barre; si es una aplicación madre, también sus módulos, según `aplicativos.yaml`. Las dependencias hacia otros aplicativos se siguen para agrupar, pero las funcionalidades se asignan al aplicativo o módulo barrido donde está su punto de entrada |
| `--commit` | SHA | Línea base | Necesita el índice de ese commit; si no existe, lo crea antes (paso 1) |
| `--tipos` | `online`, `batch`, `servicio`, `validacion` (lista) | Todos | Tipos de funcionalidad que se incluyen |
| `--agrupacion` | `estricta`, `normal`, `amplia` | `normal` | Granularidad, explicada en la tabla siguiente |
| `--sin-ia` | Bandera | Apagada | Solo agrupación determinista. Los nombres salen del código (transacción, operación de catálogo, título de pantalla) y no se consume cuota |
| `--reanudar` | `C-NNNN` | Sin valor | Retoma un descubrimiento cortado, cancelado o en pausa |

| Valor de `--agrupacion` | Qué hace | Cuándo conviene |
|---|---|---|
| `estricta` | Una candidata por punto de entrada o por rama de operación | Los analistas quieren ver cada operación por separado |
| `normal` | Une los puntos de entrada que comparten servicio y tabla escrita con la misma operación, o pantalla u operación de catálogo; por ejemplo, una consulta previa y su confirmación | Primera pasada |
| `amplia` | Además une por comunidades del grafo, con candidatas más grandes | El catálogo del banco describe funcionalidades amplias |

| Tipo de funcionalidad | Significado |
|---|---|
| `online` | La inicia una transacción o una pantalla |
| `batch` | La inicia un job JCL o uno de sus pasos |
| `servicio` | La invocan otros programas o aplicativos y no tiene transacción propia; en el sintético, validar la cuenta operativa |
| `validacion` | Validación compartida que usan varias funcionalidades |
| Rutinas, aparte | Las rutinas de arquitectura (errores, cancelaciones y auditoría) y las técnicas (fechas, conversiones) no son funcionalidades: se listan aparte, con quién las usa |

**Qué produce** (`/salidas/descubrimiento/<APP>/C-NNNN/`)

| Archivo u hoja | Contenido |
|---|---|
| `inventario_funcionalidades_BG.xlsx` y `.json` | Una fila por candidata: ID, nombre funcional, descripción, tipo, puntos de entrada (transacción, programa, rama o job), operación de catálogo, pantallas, tablas con su operación, aplicativos que llama, evidencias con programa y líneas, y confianza de la agrupación y de la descripción |
| Hoja `Rutinas` | Rutinas de arquitectura y técnicas, con quién las usa |
| Hoja `Familias` | Familias de variantes con su huella, cantidad de miembros, aplicativos y diferencias. Cada familia aparece una vez y los analistas deciden si es una funcionalidad, varias o ninguna |
| Hoja `Sin asignar` | Puntos de entrada que no se agruparon y candidatas que no se describieron, con su motivo |
| Hoja `Métricas` | Puntos de entrada totales, asignados, descartados con motivo y sin asignar; consumo del modelo |

Ejemplo de una fila del inventario sobre el sintético:

| ID | Nombre | Tipo | Puntos de entrada | Tablas | Aplicativos llamados | Confianza |
|---|---|---|---|---|---|---|
| `FUN-BG-001-AltaCuenta` | Alta de cuenta | online | BG01 → BG1C0000, rama `OP-BG01` → BG2C0010 | BG_ACCOUNT (alta), BG_OWNER (alta) | AC, AI, AL, AS | alta |
| `FUN-BG-036-AltaAmpliada` | Alta ampliada hasta cuenta activa | online | BG1C0510, sin transacción definida → BG2C0510 → BG2C0010 | BGDTGRC (alta) y QGDTCCT (consulta), además de las del alta de cuenta | AC, AI, AL, AS, PQ, TC, YY | media |

Según la reunión del 14/12, el alta llega hasta la cuenta activa, así que los analistas pueden unir las dos candidatas al validar el catálogo. Los ejemplos de extracción de esta guía parten de esa decisión: `FUN-BG-001` con sus dos puntos de entrada.

```bash
brdx discover --app BG --detach
# Corrida C-0003 en cola · descubrimiento · BG · commit 329c914
brdx status C-0003
```

```text
Descubrimiento C-0003 · BG · commit 329c914 · completa
Alcance                BG y sus módulos BL, BO, BP, BQ, BX, PQ e YY
Puntos de entrada      26 transacciones, 3 online sin transacción, 23 servicios y los jobs de 7 procesos batch
Funcionalidades        59 (29 online, 23 servicio, 7 batch)
Familias de variantes  71 formas con 2.364 programas y 38 jobs de carga, aparte
Rutinas aparte         AC2C0040 (auditoría; la usa BG1C0000), AR2C0999 (errores; la usa BG1C0510)
Sin asignar            0
```

En el sintético v2, el resultado esperado cubre los 45 casos de la verdad de base que entran por BG o sus módulos: las 29 operaciones originales (26 con transacción y 3 servicios internos), los 6 procesos batch y 10 de los 13 casos nuevos. Los otros 3 entran por BE, BT(1) y BS, y se miden al barrer esos aplicativos. Con la agrupación normal salen 59 candidatas, porque las 14 consultas especializadas y los bloqueos y chequeras, que la verdad de base reúne en un caso cada uno, salen separados: es una diferencia de granularidad que resuelven los analistas. Las variantes de carga nunca cuentan como funcionalidades. `brdx bench --conjunto descubrimiento` lo mide.

| Tipo de ejecución | Cuándo | Comando |
|---|---|---|
| Barrido completo | Primera vez | `brdx discover --app BG --detach` |
| Barrido sin IA | Para medir el volumen rápido, o si el gateway no está disponible | `brdx discover --app BG --sin-ia` |
| Barrido parcial por tipo | Por ejemplo, solo los procesos batch | `brdx discover --app BG --tipos batch` |
| Otra granularidad | Los analistas piden funcionalidades más finas o más amplias | `brdx discover --app BG --agrupacion estricta` |
| Redescubrimiento | Extracción nueva del repositorio | `brdx discover --app BG --commit <commit-nuevo>` |
| Reanudación | Corrida cortada o en pausa | `brdx discover --reanudar C-0003` |

**Redescubrimiento.** Conserva los IDs por huella y marca las candidatas nuevas, cambiadas y desaparecidas respecto del barrido anterior. Las funcionalidades ya confirmadas mantienen su estado salvo que cambien sus puntos de entrada; en ese caso vuelven a validación.

| Situación | Qué hace la aplicación | Qué haces tú |
|---|---|---|
| El gateway no responde | Reintenta; si persiste, la candidata queda con un nombre derivado del código y un pendiente de falla externa | `brdx discover --reanudar` cuando vuelva, o acepta el nombre derivado en la validación |
| Un programa atiende muchas operaciones | Lo recorta por rama | Nada |
| Cientos de programas casi iguales | Los agrupa en una familia de variantes, con su cantidad y sus diferencias | Decide en la validación si la familia es una funcionalidad, varias o ninguna |
| Un programa online o un servicio sin transacción ni llamador | Lo propone como punto de entrada, con la COMMAREA que recibe como entrada | Confírmalo o descártalo en la validación |
| Un punto de entrada no se puede agrupar | Lo lista en `Sin asignar`, con su motivo | Decídelo en el libro de validación |
| Transacciones sin programa | Quedan como pendientes de despacho | Completa `resoluciones.yaml` y vuelve a barrer |

---

## 5. Módulo 3. Contraste con el catálogo de ICBC

**Descripción.** Compara el inventario del barrido con la documentación de funcionalidades que comparte el banco. Primero normaliza esa documentación, venga en Word, PDF o Excel, a una lista revisable. Después busca la correspondencia de lo más firme a lo más débil y clasifica cada ítem.

**Para qué sirve.** Responder la pregunta del banco, si el barrido deja algo afuera, y mostrar qué encontró el barrido que la documentación no menciona. Prepara la matriz que los analistas validan en el módulo 4.

**Cuándo se ejecuta.** Cuando llega la documentación del banco, cuando llega una versión nueva de ella o después de un barrido nuevo. Sin documentación, el descubrimiento entrega su inventario y el contraste espera.

**Cómo trabaja**

1. **Normalización.** Una lista con el ID del banco si existe, nombre, descripción, módulo y las transacciones o programas que el documento mencione, cada ítem con su página o celda de origen. Las tablas se leen de forma determinista y la prosa con ayuda del modelo. El equipo revisa la lista antes de contrastar, porque es la referencia.
2. **Correspondencia**, de lo más firme a lo más débil: primero transacciones, programas u operaciones que el catálogo nombra; después los nombres, con el diccionario de sinónimos y sin distinguir acentos, mayúsculas ni plurales; y al final una propuesta del modelo sobre nombre y descripción, con su confianza, que nunca se acepta sin evidencia.
3. **Búsqueda dirigida.** Lo que el barrido no encontró se busca en todo el índice con los términos y las transacciones del ítem.
4. **Clasificación y métricas.**

```bash
brdx discover compare --app <código> --catalogo <archivo|FTE-NNN> [--catalogo ...]
                      [--solo-normalizar] [--lista-revisada <xlsx>] [--inventario <C-NNNN>]
                      [--busqueda-dirigida si|no] [--umbral-propuesta 0.70] [--sin-ia] [--detach]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--app` | Código del aplicativo | Obligatorio | Aplicativo cuyo inventario se contrasta |
| `--catalogo` | `/entrada/<archivo>` (`.docx`, `.pdf`, `.xlsx`) o `FTE-NNN` | Obligatorio, salvo con `--lista-revisada` | Documentación del banco. Un archivo se registra automáticamente como fuente de tipo `catalogo-funcionalidades`. Se repite si son varios documentos |
| `--solo-normalizar` | Bandera | Apagada | Genera solo la lista normalizada, para revisarla, sin contrastar |
| `--lista-revisada` | `/entrada/<archivo>.xlsx` | Sin valor | La lista normalizada ya revisada por el equipo. Con ella, el contraste es definitivo; sin ella, provisional |
| `--inventario` | `C-NNNN` | Último descubrimiento del aplicativo | Barrido que se contrasta |
| `--busqueda-dirigida` | `si`, `no` | `si` | Busca en todo el índice lo que el catálogo nombra y el barrido no encontró |
| `--umbral-propuesta` | 0 a 1 | 0.70 | Confianza mínima para mostrar una propuesta del modelo. Ninguna propuesta se acepta sola, sea cual sea su confianza |
| `--sin-ia` | Bandera | Apagada | Solo tablas y comparación determinista y por sinónimos. La prosa queda sin normalizar y se informa |

**Resultados posibles**

| Resultado | Significado | Qué se hace |
|---|---|---|
| `coincide` | Una funcionalidad del barrido corresponde a una del catálogo | Pasa a validación con la evidencia de la correspondencia |
| `parcial` | El catálogo agrupa varias del barrido o al revés, o los límites difieren | Los analistas acuerdan el límite y la aplicación une o separa |
| `solo-catalogo` | El barrido no la encontró | Búsqueda dirigida; si no aparece, se explica |
| `solo-codigo` | El barrido la encontró y el catálogo no la menciona | Funcionalidad adicional: deciden los analistas |

**Método de la correspondencia**

| Método | Qué significa | Firmeza |
|---|---|---|
| `transaccion`, `programa`, `operacion` | El catálogo nombra un identificador que el código confirma | Firme |
| `nombre`, `sinonimo` | Coincidencia de nombre, directa o por el diccionario | Media |
| `busqueda-dirigida` | Se encontró al buscar los términos del ítem | Según la evidencia hallada |
| `propuesta-ia` | Propuesta del modelo, con su confianza y su evidencia | Débil: siempre requiere confirmación |

**Explicaciones para `solo-catalogo`**

| Explicación | Significado |
|---|---|
| `otro-aplicativo` | Vive en otro aplicativo; se dice cuál |
| `fuera-del-repositorio` | La lógica no está en el repositorio, por ejemplo porque está en otro sistema |
| `dada-de-baja` | Hay indicios de que ya no se usa |
| `no-reconocida` | Lógica que el barrido no reconoce. Abre un pendiente para desarrollo |

Para `solo-codigo`, la aplicación propone una clase (`no-documentada`, `tecnica` o `sin-uso`) y la decisión es de los analistas.

**Qué produce** (`/salidas/descubrimiento/<APP>/C-NNNN/`)

| Archivo | Contenido |
|---|---|
| `catalogo_normalizado_BG.xlsx` | Ítems `CAT-BG-NNN` con el ID del banco, nombre, descripción, módulo, identificadores mencionados, origen (página o celda) y método de lectura (tabla o prosa con IA) |
| `matriz_contraste_BG.xlsx` | Una fila por par o por ítem suelto: ítem del catálogo, funcionalidad del barrido, resultado, método, confianza, evidencia y explicación |
| Hoja `Métricas` | Las tres cifras del barrido |

| Métrica | Qué mide | Meta |
|---|---|---|
| Puntos de entrada asignados | Asignados a una funcionalidad o descartados con motivo | 100 % |
| Ítems del catálogo explicados | Con correspondencia o con explicación | 100 % |
| Recuperación | Proporción del catálogo que el barrido encontró sin búsqueda dirigida | Se informa: responde si el barrido deja algo afuera |

| Tipo de ejecución | Cuándo | Comando |
|---|---|---|
| Normalización | Llega la documentación del banco | `brdx discover compare --app BG --catalogo /entrada/funcionalidades_cuentas.docx --solo-normalizar` |
| Contraste provisional | Primera lectura, sin revisar la lista | `brdx discover compare --app BG --catalogo FTE-009` |
| Contraste definitivo | Con la lista revisada por el equipo | `brdx discover compare --app BG --lista-revisada /entrada/catalogo_normalizado_BG_rev.xlsx` |
| Recontraste | Versión nueva del documento o barrido nuevo | `brdx discover compare --app BG --lista-revisada <xlsx> --inventario C-0012` |

```text
Contraste C-0005 · BG · inventario C-0003 · lista revisada (definitivo)
Resultado        Ítems
coincide            24
parcial              3
solo-catalogo        2   (1 otro-aplicativo: AI · 1 no-reconocida: PEN-BG-0011)
solo-codigo          4
Puntos de entrada asignados 100 % · Ítems explicados 100 % · Recuperación 89 %
```

| Situación | Qué hace la aplicación | Qué haces tú |
|---|---|---|
| Documento escaneado, sin texto | Lo informa: sin texto no hay normalización | Pide una versión con texto o carga la lista a mano en el formato normalizado y úsala con `--lista-revisada` |
| Ítems sin transacciones ni programas | Usa los nombres y la propuesta del modelo | Revisa la lista normalizada antes del contraste definitivo |
| Propuesta del modelo con confianza alta | La muestra, pero nunca la acepta sola | Confírmala o recházala en el libro de validación |

---

## 6. Módulo 4. Validación con analistas

**Descripción.** Arma el libro de validación para que los analistas de ICBC acuerden qué funcionalidades existen y cuáles son sus límites, importa sus decisiones y guarda el catálogo confirmado y versionado del aplicativo.

**Para qué sirve.** Fijar, antes de extraer, la unidad de entrega: cada funcionalidad confirmada tendrá su BRD. Los límites acordados, es decir, los puntos de entrada incluidos y excluidos, alimentan el perímetro del módulo 5: mientras no cambien, la compuerta del perímetro se cumple sin otra confirmación.

**Cuándo se ejecuta.** Después del contraste, en una o varias iteraciones con los analistas, y cuando un BRD muestra que un límite debe cambiar.

| Subcomando | Qué hace |
|---|---|
| `brdx discover review export` | Genera el libro de validación |
| `brdx discover review import` | Importa las decisiones y versiona el catálogo |
| `brdx discover show` | Muestra el catálogo confirmado, sus versiones y sus límites |

### 6.1 `brdx discover review export`

```bash
brdx discover review export --app <código> [--contraste <C-NNNN>] [--incluir todas|pendientes|marcadas]
                            [--funcionalidad <ID>] [--con-codigo si|no]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--app` | Código del aplicativo | Obligatorio | |
| `--contraste` | `C-NNNN` | Último contraste del aplicativo; si no hay, el último barrido | Matriz de partida |
| `--incluir` | `todas`, `pendientes`, `marcadas` | `todas` la primera vez; `pendientes` después | `todas`: cada funcionalidad. `pendientes`: sin decisión o pospuestas. `marcadas`: nuevas, cambiadas o de confianza baja |
| `--funcionalidad` | ID | Sin valor | Limita el libro a una funcionalidad, por ejemplo para ajustar sus límites después de un BRD |
| `--con-codigo` | `si`, `no` | `si` | Agrega una columna con el fragmento de código de cada punto de entrada; se acordó que puede salir del servidor |

**Hojas del libro**

| Hoja | Contenido |
|---|---|
| `Instrucciones` | Cómo completar el libro, con valores válidos y ejemplos |
| `Funcionalidades` | Una fila por funcionalidad: ID, nombre, descripción, tipo, evidencia, correspondencia con el catálogo del banco, confianza y columnas de decisión |
| `Puntos de entrada` | Una fila por punto de entrada: funcionalidad asignada y columna `Incluir` o `Excluir`, que fija los límites. Con `Separar`, aquí se asigna cada punto a un grupo (A, B…) |
| `Catálogo del banco` | Ítems `solo-catalogo`, con la explicación propuesta |
| `Listas` | Valores válidos de las columnas de decisión |

**Columnas de decisión de la hoja `Funcionalidades`**

| Columna | Valores | Cuándo se completa |
|---|---|---|
| `Decisión` | `Confirmar`, `Renombrar`, `Unir`, `Separar`, `Descartar`, `Posponer` | Siempre |
| `Nuevo nombre` | Texto | Con `Renombrar`; opcional con `Confirmar` |
| `Unir con` | ID de la funcionalidad que queda | Con `Unir` |
| `ID del banco` | ID del catálogo de ICBC | Cuando hay correspondencia confirmada |
| `Motivo` | Texto | Obligatorio con `Unir`, `Separar`, `Descartar` y `Posponer` |
| `Analista` y `Fecha` | Texto y AAAA-MM-DD | Siempre |

**Qué significa cada decisión**

| Decisión | Significado | Efecto en el catálogo |
|---|---|---|
| `Confirmar` | La funcionalidad existe con ese nombre y esos límites | Pasa al catálogo confirmado con su ID |
| `Renombrar` | Existe, con otro nombre | Conserva el número del ID y cambia el nombre y la descripción del ID, por ejemplo de `FUN-BG-001-AltaCuenta` a `FUN-BG-001-AperturaCuenta` |
| `Unir` | Es parte de otra funcionalidad | Queda el ID indicado en `Unir con`; el otro se retira y sus puntos de entrada pasan al que queda |
| `Separar` | Son varias funcionalidades | El grupo A conserva el ID y los demás grupos reciben IDs nuevos |
| `Descartar` | No es una funcionalidad: técnica, sin uso o duplicada | El ID se retira con su motivo y sus puntos de entrada quedan descartados con ese motivo |
| `Posponer` | Falta información | Queda pendiente para la próxima iteración |

### 6.2 `brdx discover review import`

```bash
brdx discover review import --app <código> --archivo /entrada/<libro>.xlsx [--validar-solo]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--app` | Código del aplicativo | Obligatorio | |
| `--archivo` | `/entrada/<libro>.xlsx` | Obligatorio | Libro completado por los analistas |
| `--validar-solo` | Bandera | Apagada | Revisa el libro sin guardar nada: valores válidos, IDs existentes, motivos faltantes, puntos de entrada asignados a dos funcionalidades y filas sin decisión |

**Comportamiento**

- Aplica las filas válidas y lista las inválidas en `informe_importacion.xlsx`. Una funcionalidad con una fila inválida conserva su estado anterior. Si hubo filas inválidas, el código de salida es 3.
- Guarda el catálogo como una versión nueva (`v1`, `v2`…), con autor, fecha y huella del libro, y registra la intervención humana en el seguimiento.
- Si cambian los límites de una funcionalidad que ya tiene BRD, su próxima corrida vuelve a proponer el perímetro y el BRD sale como borrador hasta que se confirma.
- Rechaza un libro cuyas columnas se cambiaron, porque compara la estructura con la del libro exportado.

### 6.3 `brdx discover show`

```bash
brdx discover show --app <código> [--version vN|ultima] [--estado <estado>] [--funcionalidad <ID>] [--historial]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--version` | `vN`, `ultima` | `ultima` | Versión del catálogo |
| `--estado` | `confirmada`, `pospuesta`, `descartada`, `todas` | `confirmada` | Filtro por estado |
| `--funcionalidad` | ID | Sin valor | Detalle de una funcionalidad: límites, puntos de entrada, correspondencia con el catálogo del banco y BRD generados |
| `--historial` | Bandera | Apagada | Decisiones de cada versión, con analista y fecha |

```text
Catálogo de BG · v2 · 42 confirmadas · 1 pospuesta · 1 descartada
ID                            Nombre                         Tipo      Puntos de entrada  BRD
FUN-BG-001-AltaCuenta         Alta de cuenta                 online    BG01, BG1C0510     1.0
FUN-BG-002-ConsultaCuenta     Consultar cuenta y saldos      online    BG02               -
FUN-BG-003-ValidarCuentaOper  Validar cuenta operativa       servicio  BG2C0030           -
FUN-PQ-001-PaquetesProducto   Paquetes de productos          servicio  PQ2C0010           -
...
```

| Tipo de ejecución | Cuándo | Comandos |
|---|---|---|
| Primera validación | Después del contraste definitivo | `export`, sesión con analistas, `import --validar-solo`, `import` |
| Iteración | Quedaron funcionalidades pospuestas o sin decisión | `brdx discover review export --app BG --incluir pendientes` |
| Ajuste de límites | Un BRD mostró que un límite debe cambiar | `brdx discover review export --app BG --funcionalidad FUN-BG-001` |

```bash
brdx discover review export --app BG
# /salidas/descubrimiento/BG/catalogo/validacion_BG_v1.xlsx
# El líder técnico lo copia a su laptop, lo comparte con los analistas
# y deja el libro completado en /opt/brdx/entrada
brdx discover review import --app BG --archivo /entrada/validacion_BG_v1_completado.xlsx --validar-solo
brdx discover review import --app BG --archivo /entrada/validacion_BG_v1_completado.xlsx
brdx discover show --app BG
```

| Situación | Qué hace la aplicación | Qué haces tú |
|---|---|---|
| Un punto de entrada aparece en dos funcionalidades | La validación lo rechaza | Asígnalo a una sola o exclúyelo de una |
| Los analistas no llegan a un acuerdo | La funcionalidad queda como `Posponer` | Sigue con las confirmadas: la extracción no espera al catálogo completo |
| No hay catálogo validado todavía | La extracción funciona igual con un nombre libre | Usa `brdx run --app BG --caso "<nombre>"` (módulo 5) |

---

## 7. Módulo 5. Extracción detallada

**Descripción.** Corre, para una funcionalidad, el pipeline que lleva del índice a las reglas con evidencia: propone y congela el perímetro, analiza cada programa del perímetro, extrae e interpreta las reglas con IA sobre paquetes de evidencia acotados, y verifica la cobertura y la calidad. `brdx run` encadena estos pasos y termina generando el BRD (paso 6, módulo 6). Cada paso también se puede ejecutar por separado.

**Para qué sirve.** Obtener, con cobertura alta y verificable, todas las reglas de negocio de una funcionalidad, estén en el aplicativo de partida o en otros, cada una anclada a su commit, archivo y líneas, con un informe de cobertura que dice qué falta y cómo cubrirlo.

**Cuándo se ejecuta.** Por funcionalidad: la primera vez, después de cada ronda de revisión, configuración o fuentes nuevas (`--solo-pendientes`) y sobre cada commit nuevo.

**Dos compuertas, sin detener la corrida**

| Compuerta | Se cumple cuando | Si no se cumple |
|---|---|---|
| Perímetro | El perímetro está confirmado, por los límites del catálogo confirmado o con `brdx scope confirm` | La corrida usa los candidatos de mayor puntaje, marca el perímetro como no confirmado y el BRD sale como borrador |
| Cobertura | Todas las métricas de `brdx verify` cumplen su umbral, o el pendiente que falta se cerró como límite aceptado | El BRD sale como borrador, con cada pendiente marcado en el texto y listado en la sección 5 |

| Comando | Paso | Consume modelo |
|---|---|---|
| `brdx run` | Encadena los pasos 1 a 6 | Sí |
| `brdx scope propose`, `confirm`, `show` | 2. Proponer el perímetro | No, salvo `--explicar` |
| `brdx analyze` | 3. Analizar el perímetro | No |
| `brdx extract` | 4. Extraer e interpretar | Sí: alias `clasificador` y `redactor` |
| `brdx verify` | 5. Verificar y medir cobertura | Sí: alias `verificador` |
| `brdx review export`, `import` | Revisión por excepción | No |

### 7.1 `brdx run`

```bash
brdx run --caso <ID|"nombre"> [--app <código>] [--commit <sha>] [--perfil pwc|banco]
         [--desde <paso>] [--hasta <paso>] [--solo-pendientes [--base <C-NNNN>]]
         [--reanudar <C-NNNN>] [--cuota-tokens N] [--concurrencia N] [--detach]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--caso` | `FUN-BG-001`, `FUN-BG-001-AltaCuenta` o un nombre entre comillas | Obligatorio, salvo con `--reanudar` | Funcionalidad. Con un ID del catálogo confirmado, parte de los límites acordados. Con un nombre libre, primero lo busca en el catálogo, sin distinguir acentos, mayúsculas ni plurales y con sinónimos; si no lo encuentra, registra una funcionalidad nueva, sin validar, con su propio ID |
| `--app` | Código del aplicativo | Obligatorio con un nombre libre | Con un ID no hace falta, porque el ID trae el aplicativo |
| `--commit` | SHA | Línea base | Commit que se analiza; si no tiene índice, el paso 1 lo crea |
| `--perfil` | `pwc`, `banco` | El configurado | Con `pwc` solo se acepta el repositorio sintético |
| `--desde` | `index`, `scope`, `analyze`, `extract`, `verify`, `build`, o su número | El primer paso sin resultado vigente | Primer paso que se ejecuta; los anteriores se reutilizan |
| `--hasta` | Los mismos valores | `build` | Último paso; por ejemplo, `--hasta scope` para revisar el perímetro antes de seguir |
| `--solo-pendientes` | Bandera | Apagada | Corrida nueva que reprocesa solo lo afectado por lo que cambió desde la corrida base: configuración (resoluciones, sinónimos, frontera, prompts), fuentes nuevas, revisiones importadas y versión de la aplicación. El informe compara la cobertura con la corrida base |
| `--base` | `C-NNNN` | Última corrida de la funcionalidad | Corrida de referencia para `--solo-pendientes` |
| `--reanudar` | `C-NNNN` | Sin valor | Retoma una corrida en pausa, cancelada o cortada desde su último punto de control. No crea una corrida nueva |
| `--cuota-tokens` | Número | El de `brdx.yaml` | Tope de tokens de la corrida. Al alcanzarlo, las tareas que faltan quedan como pendientes de falla externa (cuota) y la corrida termina |
| `--concurrencia` | 1 o más | Adaptativa, según la ficha del modelo | Techo de llamadas simultáneas al modelo. Sin cuotas informadas por el banco, la concurrencia arranca baja y sube mientras no haya rechazos ni latencias altas |

| Tipo de ejecución | Cuándo | Comando |
|---|---|---|
| Completa desde el catálogo | La funcionalidad está confirmada en el módulo 4 | `brdx run --caso FUN-BG-001 --detach` |
| Con nombre libre | Todavía no hay catálogo validado | `brdx run --app BG --caso "alta de cuentas" --detach` |
| En dos tiempos | Para revisar el perímetro antes de extraer | `brdx run --caso <ID> --hasta scope`, editar `scope.yaml`, `brdx scope confirm --caso <ID>` y `brdx run --caso <ID> --desde analyze` |
| Solo pendientes | Después de revisar, configurar o recibir una fuente o una versión nueva | `brdx run --caso FUN-BG-001 --solo-pendientes` |
| Reanudación | Corrida en pausa, cancelada o cortada | `brdx run --reanudar C-0007` |
| Commit nuevo | Extracción nueva del repositorio; reutiliza el análisis de los programas que no cambiaron | `brdx run --caso FUN-BG-001 --commit <commit-nuevo>`, y después `brdx diff` |
| Paso a paso | Diagnóstico | `brdx scope ...`, `brdx analyze ...`, `brdx extract ...`, `brdx verify ...` |

```text
$ brdx run --caso FUN-BG-001 --detach
Corrida C-0007 en cola · extracción · FUN-BG-001-AltaCuenta · commit 329c914 · perfil pwc
Sigue el avance con: brdx status C-0007   o   brdx track C-0007 --follow
```

### 7.2 `brdx scope` (paso 2)

**`brdx scope propose`** combina señales independientes y ordena los candidatos a punto de entrada por puntaje. Con un ID del catálogo confirmado, parte de los puntos de entrada y las exclusiones que acordaron los analistas, y las señales solo completan lo que falte. El modelo puede explicar por qué un candidato es relevante, pero no decide: el orden sale de las señales.

| Señal | Dónde se busca | Ejemplo en el sintético |
|---|---|---|
| `lexica` | Nombres, comentarios, literales, párrafos, textos de pantallas BMS y catálogos, con el diccionario de sinónimos | "alta de cuentas" encuentra la operación "Alta de cuenta" |
| `catalogo` | Catálogos de `00_catalog`, perfilados al indexar | Operación BG01 "Alta de cuenta" de `preformatos.xlsx`, con su servicio BG2C0010 |
| `despacho` | Capas de despacho | BG01 → BG1C0000 → `WHEN OP-BG01` → LINK BG2C0010 |
| `datos` | Programas que escriben en las tablas maestras de la entidad | BG2C1010 inserta en BG_ACCOUNT y BG_OWNER, y BG2C0510 en BGDTGRC |
| `estructural` | Programas raíz online y pasos batch | BG1C0510 recibe una COMMAREA, no tiene transacción definida y ningún programa lo llama |

```bash
brdx scope propose --caso <ID|"nombre"> [--app <código>] [--max-candidatos N] [--flujo-datos si|no] [--explicar]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--caso`, `--app` | Igual que en `brdx run` | | |
| `--max-candidatos` | 1 a 200 | 30 | Cuántos candidatos se listan |
| `--flujo-datos` | `si`, `no` | `si` | Incluye candidatos por flujo de datos: programas que leen o completan lo que escribe la funcionalidad, como un batch posterior |
| `--explicar` | Bandera | Apagada | Pide al modelo una explicación breve de cada candidato, a partir de su evidencia. Consume cuota y no cambia el orden |

El resultado es `scope.yaml`, en la carpeta de la corrida. Se edita en el servidor (`/opt/brdx/salidas/...`) o en tu laptop; en ese caso, vuelve por `/opt/brdx/entrada`. Ejemplo ilustrativo sobre el sintético:

```yaml
# scope.yaml · FUN-BG-001-AltaCuenta · corrida C-0007 · commit 329c914
# Completa "decision" en cada candidato y ejecuta: brdx scope confirm --caso FUN-BG-001
funcionalidad: FUN-BG-001-AltaCuenta
origen: catalogo-confirmado        # o nombre-libre
estado: propuesto
candidatos:
  - punto_entrada: BG01
    tipo: online
    puntaje: 0.97
    senales: [catalogo, despacho, datos, lexica]
    evidencia:
      - "BG1C0000 líneas 101-104: WHEN OP-BG01 → EXEC CICS LINK PROGRAM('BG2C0010')"
      - "preformatos.xlsx: operación BG01 'Alta de cuenta', servicio BG2C0010"
      - "BG2C1010 líneas 15-16 y 33-34: INSERT en BG_ACCOUNT y BG_OWNER"
    decision: incluir

  - punto_entrada: BG1C0510
    tipo: online
    puntaje: 0.86
    senales: [datos, estructural, lexica]
    evidencia:
      - "BG1C0510 línea 21: EXEC CICS LINK PROGRAM('BG2C0510'); sin transacción definida ni llamador en el repositorio"
      - "BG2C0510 línea 4: comentario 'Alta ampliada y activacion de cuenta'"
      - "BG2C0510 línea 79: LINK BG2C0010; líneas 86-87: INSERT en BGDTGRC"
    decision: incluir
    motivo: "El alta llega hasta la cuenta activa (reunión del 14/12)"

  - punto_entrada: BGJ0FU01 / BG4C0020
    tipo: batch
    puntaje: 0.41
    senales: [datos]
    evidencia:
      - "BG4C0020 actualiza BG_ACCOUNT, la tabla que inserta el alta"
      - "Comentario de cabecera: inactiva cuentas sin actividad por 365 días"
    decision: impacto
    motivo: "Proceso posterior de inactivación: impacto en otros procesos, no parte del alta"

  - punto_entrada: ASJ0FU01 / AS4C0020
    tipo: batch
    puntaje: 0.33
    senales: [datos]
    evidencia:
      - "AS4C0020 lee BG_ACCOUNT"
    decision: impacto
    motivo: "Lectura posterior en AS: se lista como impacto en otros sistemas"
```

| Valor de `decision` | Significado |
|---|---|
| `incluir` | Es punto de entrada de la funcionalidad: se expande y entra al perímetro |
| `excluir` | No forma parte de la funcionalidad. Requiere motivo, que aparece en las exclusiones del BRD |
| `impacto` | Lee o completa lo que escribe la funcionalidad y no forma parte de ella: se lista como impacto en otros sistemas |
| Vacío | Sin decidir. Si la corrida sigue sin confirmación, se usan los candidatos de mayor puntaje y el perímetro queda como no confirmado |

**`brdx scope confirm`** congela el manifiesto del perímetro: cada programa, copybook, rutina, mapa, tabla y JCL, agrupado por aplicativo, con su motivo de inclusión y el camino desde el punto de entrada. Esa lista es el alcance taxativo de la sección 1.3 del BRD, y las cajas negras con su motivo alimentan las exclusiones. Desde los puntos confirmados, el grafo sigue llamadas estáticas y dinámicas, transferencias CICS, copybooks con REPLACING aplicado, tablas y archivos con su operación, y pasos JCL, crucen o no a otro aplicativo.

```bash
brdx scope confirm --caso <ID> [--archivo <scope.yaml>] [--por "<nombre y rol>"]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--caso` | ID | Obligatorio | |
| `--archivo` | Ruta al `scope.yaml` editado | El de la última propuesta | Si lo editaste fuera del servidor, indica su ruta en `/entrada` |
| `--por` | Texto | Usuario operador | Quién confirma; queda registrado como intervención humana |

Extracto ilustrativo de `manifiesto_perimetro.xlsx` para el alta de cuentas del sintético v2, con sus dos puntos de entrada:

| Aplicativo | Elemento | Tipo | Motivo | Camino |
|---|---|---|---|---|
| BG | BG1C0000 | Programa, rama `OP-BG01` y procesamiento común | Punto de entrada | BG01 |
| BG | BG1C0510 | Programa sin transacción definida | Punto de entrada del alta ampliada | Confirmado en `scope.yaml` |
| BG | BG2C0510 | Programa | Servicio del alta ampliada | BG1C0510, línea 21 |
| BG | BG2C0010 | Programa | Servicio de la operación | BG1C0000, líneas 103-104; BG2C0510, línea 79 |
| BG | BG7C0010 | Programa | Validación | BG2C0010, línea 22 |
| AC | AC2C0010 | Programa | Validación en otro aplicativo: análisis completo | BG2C0010, líneas 26-27 |
| AI | AI2C0010 | Programa | Validación en otro aplicativo: análisis completo | BG2C0010, líneas 44-45 |
| AL | AL2C0010 | Programa | Validación en otro aplicativo: análisis completo | BG2C0010, líneas 62-63 |
| AS | AS2C0010 | Programa | Validación en otro aplicativo: análisis completo | BG2C0010, líneas 80-81 |
| BG | BG2C1010 | Programa | Persistencia | BG2C0010, línea 98 |
| BG | BG_ACCOUNT, BG_OWNER | Tablas, alta | Escritas por la funcionalidad | BG2C1010 |
| TC | TC2C0010 | Programa | Rutina de tablas corporativas: tablas 0563 y 0219 | BG2C0510, líneas 39 y 56 |
| QG | QGDTCCT | Tabla, consulta | Segmento del cliente | BG2C0510, línea 71 |
| BG | BGDTGRC | Tabla, alta | Escrita por la funcionalidad | BG2C0510, líneas 86-87 |
| PQ | PQ2C0010 | Programa | Módulo de BG(1): paquete de productos, solo si `CX-KIND = 'P'` | BG2C0510, líneas 95-99 |
| YY | YY2C0010 | Programa | Módulo de BG(1): tarea de alta y su cierre | BG2C0510, líneas 113 y 125 |
| AR | AR2C0999 | Programa | Registro de errores en otra unidad de trabajo; rutina de arquitectura | BG1C0510, línea 46 |
| AC | AC2C0040 | Programa | Auditoría del procesamiento común; caja negra si su inventario no muestra decisiones funcionales | BG1C0000, líneas 239-240 |

**`brdx scope show`** muestra la propuesta o el manifiesto y explica por qué está cada elemento.

```bash
brdx scope show --caso <ID> [--manifiesto] [--camino <elemento>] [--frontera]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--manifiesto` | Bandera | Apagada | Muestra el manifiesto congelado en lugar de la propuesta |
| `--camino` | Programa, tabla o copybook | Sin valor | El camino desde el punto de entrada hasta ese elemento, con archivo y líneas |
| `--frontera` | Bandera | Apagada | Decisiones de frontera: cajas negras, rutinas TC, lenguajes no soportados y llamadas dinámicas sin resolver |

```text
$ brdx scope show --caso FUN-BG-001 --camino AL2C0010
BG01 → BG1C0000 (WHEN OP-BG01, línea 101) → LINK BG2C0010 (líneas 103-104)
     → LINK AL2C0010 (BG2C0010, líneas 62-63)
Motivo: validación en otro aplicativo · análisis completo · sus reglas llevan el ID RN-AL-…

$ brdx scope show --caso FUN-BG-001 --camino PQ2C0010
BG1C0510 → LINK BG2C0510 (línea 21) → IF CX-KIND = 'P' (BG2C0510, línea 95)
         → LINK PQ2C0010 (BG2C0510, línea 99)
Motivo: módulo PQ de BG(1), solo para paquetes · análisis completo · sus reglas llevan el ID RN-PQ-…
```

### 7.3 `brdx analyze` (paso 3)

**Qué hace.** Convierte cada programa del perímetro en la representación intermedia propia: estructura y orden de ejecución (PERFORM, PERFORM THRU, GO TO y ALTER), flujo de control, diccionario de datos, flujo de datos entre programas y aplicativos (incluido el guardado y la restauración de la COMMAREA), SQL embebido y archivos. Sobre esa representación arma el inventario de decisiones, el de efectos y el origen de cada valor. Es determinista y guarda el análisis por programa y commit: un programa compartido se analiza una sola vez y lo reutilizan todas las funcionalidades que lo llaman.

```bash
brdx analyze --caso <ID> [--programas <lista>] [--forzar]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--programas` | Lista de programas | Todo el perímetro | Limita el análisis a algunos programas, para diagnóstico |
| `--forzar` | Bandera | Apagada | Recalcula aunque exista el análisis del mismo programa y commit; por ejemplo, para probar una regla de preprocesamiento nueva |

**Salida** (`analisis/` en la carpeta de la corrida): `decisiones.xlsx` (cada IF, WHEN, condición de nivel 88, predicado SQL y control de excepción, con programa y líneas), `efectos.xlsx` (mensajes, escrituras, salidas, llamadas, códigos de retorno y ABEND) y `origen_valores.xlsx` (fijo en el código, parametrizable, dato de entrada o calculado).

### 7.4 `brdx extract` (paso 4)

**Qué hace.**

- Clasifica cada decisión como de negocio, técnica, inalcanzable o pendiente: primero con patrones deterministas y después con el modelo, con evidencia y confianza.
- Interpreta cada decisión de negocio con un paquete de evidencia acotado (condición normalizada, fragmento con líneas, campos, efecto con el texto de `error_list.xlsx` y glosario). El modelo devuelve JSON validado contra un esquema; si no valida, se reintenta con el error y, si vuelve a fallar, va a revisión.
- Consolida la misma regla implementada en varios programas y arma la jerarquía de tres niveles.
- Deriva casos de uso, escenarios con valores concretos calculados por el solucionador (Z3), tablas DMN, secuencias, mensajes, datos, roles y controles, y redacta las narrativas de 2.1 y 2.2 citando los IDs de las reglas.
- Usa el contexto del llamador: si una rama de un programa compartido es imposible en esta funcionalidad, el solucionador lo demuestra y la regla se registra como no aplicable.

```bash
brdx extract --caso <ID> [--sin-cache] [--solo <IDs>]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--sin-cache` | Bandera | Apagada | Ignora la caché de IA y vuelve a llamar al modelo, lo que consume cuota. Sirve para comparar prompts o modelos |
| `--solo` | Lista de IDs de decisión o de regla | Todo | Reinterpreta solo esos elementos |

La caché se indexa por alias, versión del modelo, versión del prompt y paquete de evidencia: repetir una corrida no consume cuota y da el mismo resultado. Los IDs de las reglas se conservan por huella entre corridas.

Ejemplo de regla extraída del sintético (el número es ilustrativo):

| Campo | Valor |
|---|---|
| ID | `RN-BG-003-ImporteInicialCero` |
| Enunciado | El alta de una cuenta exige que el importe inicial sea cero; si no lo es, la operación se rechaza con el mensaje AC0003 |
| Ancla | BG7C0010, líneas 59-60, commit `329c914` |
| Origen de los valores | 0: fijo en el código · importe: dato de entrada |

### 7.5 `brdx verify` (paso 5)

**Qué hace.** Calcula las métricas y las compuertas, corre los controles de calidad (anclas, fidelidad con el alias `verificador`, contraste simbólico, consistencia, estilo funcional y español), arma la cola de revisión, el informe de cobertura con cada pendiente y su acción, y la lista de pedidos al banco.

```bash
brdx verify --caso <ID> [--corrida <C-NNNN>] [--muestra <N|porcentaje>]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--corrida` | `C-NNNN` | La última de la funcionalidad | Corrida que se verifica |
| `--muestra` | Número o porcentaje | El de `umbrales.yaml` | Tamaño de la muestra aleatoria que revisan los funcionales expertos para medir la precisión, además de todas las reglas de confianza baja |

| Métrica | Qué mide | Compuerta |
|---|---|---|
| Parseo | Archivos del perímetro analizados sin errores | 100 % |
| Llamadas resueltas | Llamadas estáticas, dinámicas y CICS con destino conocido por el código, por una fuente o por un mapeo justificado | 100 % |
| Dependencias externas | Programas de otros aplicativos con análisis completo o frontera justificada | 100 % |
| Decisiones clasificadas | Decisiones con clase negocio, técnica o inalcanzable | 100 % |
| Decisiones con regla | Decisiones de negocio vinculadas al menos a una RN | 100 % |
| Efectos explicados | Mensajes, escrituras y salidas cubiertos por una regla o un flujo | 100 % |
| Ramas con escenario | Resultados factibles de cada decisión de negocio con al menos un ESC | 100 % |
| Mensajes documentados | Códigos emitidos en el perímetro presentes en 2.11 con su causa funcional | 100 % |
| Anclas válidas | Elementos del BRD con commit, archivo y líneas verificados | 100 % |
| Glosario | Términos técnicos del BRD definidos en 2.17 | 100 % |
| Precisión | Reglas correctas en la muestra revisada por los funcionales expertos | Propuesta: 95 % o más |

```text
Cobertura C-0007 · FUN-BG-001-AltaCuenta
Métrica                   Valor      Compuerta  Estado
Parseo                    100 %      100 %      cumple
Llamadas resueltas        100 %      100 %      cumple
Dependencias externas     100 %      100 %      cumple
Decisiones clasificadas   98,6 %     100 %      no cumple: PEN-AL-0003, PEN-AL-0004
Decisiones con regla      100 %      100 %      cumple
Efectos explicados        100 %      100 %      cumple
Ramas con escenario       100 %      100 %      cumple
Mensajes documentados     100 %      100 %      cumple
Anclas válidas            100 %      100 %      cumple
Glosario                  100 %      100 %      cumple
Precisión (muestra)       sin medir  95 %       pendiente de revisión
Resultado: el BRD saldrá como borrador · 2 elementos para revisión de AL · 2 pedidos al banco (tablas 0563 y 0219)
```

**Salida:** `cobertura.xlsx` (métricas y pendientes), `pedidos_banco.xlsx` (valores paramétricos y fuentes que faltan, con las reglas que dependen de cada uno) y la cola de revisión. Cada pendiente trae su identificación, causa, evidencia, impacto, acción, reproducción e historial (apéndice A.2).

### 7.6 `brdx review` (revisión por excepción)

Los funcionales expertos de cada aplicativo revisan solo lo que el sistema marca: confianza baja, conflictos, discrepancias del verificador y pendientes que necesitan una decisión funcional, más la muestra para medir la precisión. Como no hay interfaz web, la revisión se hace con libros xlsx que salen y vuelven por la laptop del líder técnico.

**`brdx review export`** genera un libro por aplicativo, para su funcional experto: las reglas de AL las revisa el funcional de AL, aunque aparezcan en el BRD de BG.

```bash
brdx review export --caso <ID> [--aplicativo <código>] [--incluir marcadas|muestra|todas] [--con-codigo si|no]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--aplicativo` | Código | Todos los que tengan elementos | Genera solo el libro de ese aplicativo |
| `--incluir` | `marcadas`, `muestra`, `todas` (lista) | `marcadas,muestra` | `marcadas`: confianza baja, conflictos y pendientes. `muestra`: la muestra aleatoria para medir la precisión. `todas`: cada regla, si el funcional pide una revisión completa |
| `--con-codigo` | `si`, `no` | `si` | Columna aparte con el fragmento de código de cada elemento y sus líneas |

Cada fila trae enunciado, condiciones en lenguaje funcional, escenarios, motivo de la marca, fragmento de código y las columnas de decisión:

| Decisión | Para | Qué hace al importar |
|---|---|---|
| `Aceptar` | Reglas | La regla queda revisada tal como está |
| `Corregir` | Reglas | Aplica los campos corregidos (enunciado, condición, valores). La corrección queda asociada a la huella del elemento y se reaplica en las corridas siguientes |
| `Rechazar` | Reglas | No es una regla de negocio o es incorrecta. Requiere motivo |
| `Resolver` | Pendientes | Registra el dato que faltaba como evidencia. Si se resuelve por configuración, como el destino de una llamada dinámica, genera `resoluciones_sugeridas.yaml` para que el equipo lo pase a `resoluciones.yaml` |
| `Limite-aceptado` | Pendientes | La fuente no existe o no se va a entregar: justificación del equipo y aprobación del funcional experto. El BRD lo declara en sus exclusiones y en la sección 5, y puede quedar completo |

**`brdx review import`** aplica las decisiones y registra quién revisó y cuándo.

```bash
brdx review import --archivo /entrada/<libro>.xlsx [--validar-solo]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--archivo` | `/entrada/<libro>.xlsx` | Obligatorio | Libro completado; el libro dice a qué corrida y aplicativo pertenece |
| `--validar-solo` | Bandera | Apagada | Revisa el libro sin aplicar nada |

```bash
brdx review export --caso FUN-BG-001
# /salidas/funcionalidades/FUN-BG-001-AltaCuenta/C-0007/revision/revision_AL_C-0007.xlsx
# El libro va al funcional experto de AL y vuelve completado a /opt/brdx/entrada
brdx review import --archivo /entrada/revision_AL_C-0007_completado.xlsx --validar-solo
brdx review import --archivo /entrada/revision_AL_C-0007_completado.xlsx
brdx run --caso FUN-BG-001 --solo-pendientes
```

### 7.7 Situaciones frecuentes en la extracción

| Situación | Qué hace la aplicación | Qué haces tú |
|---|---|---|
| Llamada dinámica sin resolver | Incluye a todos los candidatos como no confirmados, una sobreaproximación declarada, y deja la llamada pendiente con sus candidatos | Confirma el destino en `resoluciones.yaml` y ejecuta `--solo-pendientes` |
| Rutina TC sin valores | La regla dice qué parámetro decide y el valor va a la lista de pedidos | Pide el valor y cárgalo con `brdx sources add --tipo valores-tc` |
| Programa en un lenguaje no soportado | Documenta la llamada y su interfaz como frontera no analizable, con un pendiente | Decide con PwC si conviene agregar soporte |
| Restricción de DB2 sin DDL | Si el programa trata un SQLCODE como -803 o -530, registra la restricción como inferida | Si llega el DDL, regístralo con `brdx sources add --tipo ddl` |
| Respuesta del modelo inválida o en otro idioma | Reintenta con el error o con la instrucción reforzada; si persiste, el elemento va a revisión | Revísalo en el libro; si se repite, ajusta los prompts |
| Gateway caído o cuota agotada | Reintenta con espera creciente; si persiste, deja un pendiente de falla externa | `brdx run --caso <ID> --solo-pendientes` cuando vuelva |
| Corte de la sesión SSH | La corrida sigue en los workers | Vuelve a conectarte y usa `brdx status` |
| Repositorio o base inaccesible | La corrida pasa a `en-pausa` (código 4) | Corrige el acceso y ejecuta `brdx run --reanudar <C-NNNN>` |

---

## 8. Módulo 6. Generación del BRD y validación con negocio

**Descripción.** Genera el BRD de una funcionalidad en Word, según la plantilla de ICBC (Anexo 1), desde un modelo de datos validado, con sus anexos. Registra las validaciones con negocio que llenan la bitácora de la sección 4 y arma el paquete de entrega que el líder técnico lleva al repositorio de archivos.

**Para qué sirve.** Entregar a negocio y a los funcionales un documento en español y en lenguaje funcional, donde cada elemento conserva su evidencia, y dejar registro de su validación.

**Cuándo se ejecuta.** Al final de cada corrida (`brdx run` lo incluye), después de cada ronda de correcciones y después de registrar validaciones.

| Comando | Paso | Consume modelo |
|---|---|---|
| `brdx build` | 6. Generar el BRD | No: las narrativas ya se redactaron en el paso 4 |
| `brdx validate add`, `list` | 7. Registrar validaciones | No |

### 8.1 `brdx build`

**Qué hace.**

- Reúne reglas, flujos, escenarios, matrices y diagramas en un modelo del BRD validado por esquema, donde cada elemento conserva sus anclas.
- Llena la plantilla reconstruida desde el PDF con plantillas Jinja dentro del Word (docxtpl) y con python-docx para las tablas grandes. El índice queda marcado para actualizarse al abrir el archivo.
- Pide al servicio `render` los diagramas de PlantUML (C4, actividades con carriles, árboles de decisión, jerarquía, casos de uso, secuencia e interacciones), y divide los que superan un tamaño legible en un maestro y subdiagramas.
- Si alguna compuerta no se cumple, marca el borrador en la portada, el encabezado y el control de versiones (1.1), muestra la cobertura en la primera página, marca cada pendiente en el texto con su ID y lo lista en la sección 5.

```bash
brdx build --caso <ID> [--corrida <C-NNNN>] [--version X.Y] [--estado auto|borrador]
           [--cambios "<texto>"] [--diagramas png|svg] [--plantilla <ruta>] [--paquete si|no]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--caso` | ID | Obligatorio | Funcionalidad |
| `--corrida` | `C-NNNN` | La última corrida con `verify` terminado | Corrida de la que sale el BRD |
| `--version` | `X.Y` | La siguiente según `brdx.yaml` | Versión que se registra en 1.1 |
| `--estado` | `auto`, `borrador` | `auto` | `auto`: completo si todas las compuertas se cumplen y borrador si no. `borrador`: lo fuerza, por ejemplo para una revisión intermedia. No existe una opción para forzar completo |
| `--cambios` | Texto | Resumen generado con `brdx diff` contra la versión anterior | Resumen de cambios para 1.1 |
| `--diagramas` | `png`, `svg` | `png` | Formato de las imágenes dentro del Word. Las fuentes `.puml`, `.bpmn` y `.dmn` van siempre en el anexo |
| `--plantilla` | Ruta a un `.docx` | La plantilla reconstruida de ICBC, en `/config` | Para usar una versión nueva de la plantilla, validada antes página por página |
| `--paquete` | `si`, `no` | `si` | Arma el paquete de entrega con sumas SHA-256 |

**Política de versiones por defecto** (se cambia en `brdx.yaml`)

| Situación | Versión |
|---|---|
| Primer build, en borrador | 0.1 |
| Builds siguientes en borrador | 0.2, 0.3… |
| Primer build completo | 1.0 |
| Correcciones o validaciones posteriores | 1.1, 1.2… |
| Nueva línea base (otro commit) | 2.0 |

**Qué produce** (`/salidas/funcionalidades/<ID>/C-NNNN/`)

| Archivo | Contenido |
|---|---|
| `BRD_FUN-BG-001-AltaCuenta_v0.1_borrador.docx` o `BRD_FUN-BG-001-AltaCuenta_v1.0.docx` | El BRD según la plantilla |
| `anexo_trazabilidad.xlsx` | Anclas completas de cada elemento: ruta, líneas y commit |
| `cobertura.xlsx` | Informe de cobertura y calidad, con cada pendiente, su causa, su impacto y la acción para cubrirlo |
| `pedidos_banco.xlsx` | Valores paramétricos y fuentes que faltan, con las reglas que dependen de cada uno |
| `diagramas/` | Imágenes y fuentes editables `.puml`, `.bpmn` y `.dmn` |
| `revision/` | Libros de revisión por aplicativo, si hay elementos marcados |
| `informe_corrida.xlsx` y `.json` | Línea de tiempo, compuertas, métricas y consumo de modelos, sin código |
| `/salidas/mejora/C-NNNN/` | Paquete de mejora para desarrollo (sección 10) |
| `/salidas/entregas/FUN-BG-001-AltaCuenta_v1.0_C-0009.zip` y `.sha256` | Paquete de entrega que reúne todo lo anterior |

El líder técnico copia el paquete a su laptop por SSH y lo sube al repositorio de archivos:

```bash
# Desde la laptop
scp operador@<servidor>:/opt/brdx/salidas/entregas/FUN-BG-001-AltaCuenta_v1.0_C-0009.* .
sha256sum -c FUN-BG-001-AltaCuenta_v1.0_C-0009.sha256
# En Windows, con PowerShell: Get-FileHash -Algorithm SHA256 <archivo>
```

| Tipo de ejecución | Cuándo | Comando |
|---|---|---|
| Automática | Al final de `brdx run` | Incluida en `brdx run` |
| Regeneración | Después de validaciones o correcciones | `brdx build --caso FUN-BG-001` |
| Borrador intermedio | Para una revisión parcial con negocio | `brdx build --caso FUN-BG-001 --estado borrador --paquete no` |
| Desde una corrida anterior | Para reproducir una versión | `brdx build --caso FUN-BG-001 --corrida C-0007 --version 0.1` |

### 8.2 `brdx validate` (paso 7)

**`brdx validate add`** registra cada interacción con negocio: fecha, interlocutores, artefacto validado, tipo y resultado. Ese registro llena la bitácora de la sección 4, y la plantilla exige al menos un evento por artefacto.

```bash
brdx validate add --caso <ID> --tipo <tipo> --resultado <resultado> --artefacto <ref> [--artefacto <ref> ...]
                  --interlocutores "<nombre o rol>; ..." [--fecha AAAA-MM-DD]
                  [--observaciones "<texto>"] [--adjunto /entrada/<archivo>]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--caso` | ID | Obligatorio | Funcionalidad |
| `--tipo` | `sesion`, `taller`, `correo`, `revision-documental` | Obligatorio | Tipo de interacción |
| `--resultado` | `aprobado`, `aprobado-con-observaciones`, `rechazado` | Obligatorio | Resultado de la validación |
| `--artefacto` | ID de un elemento (`RN-BG-003`), una sección (`2.3`) o `BRD` | Obligatorio; se repite | Qué se validó |
| `--interlocutores` | Lista separada por punto y coma | Obligatorio | Personas y rol |
| `--fecha` | AAAA-MM-DD | Hoy | Fecha de la interacción |
| `--observaciones` | Texto | Sin valor | Obligatorio con `aprobado-con-observaciones` o `rechazado` |
| `--adjunto` | `/entrada/<archivo>` | Sin valor | Acta o correo, que se registra con su huella |

**Efectos**

- Cada evento recibe un ID `VAL-NNNN` y entra en la bitácora de la sección 4 en el siguiente `brdx build`.
- El informe de cobertura marca los artefactos que todavía no tienen validación.
- Las observaciones se cargan como correcciones con `brdx review` y el BRD se regenera con una versión nueva en 1.1.
- La firma de los funcionales expertos en la sección 4 forma parte de la aceptación del BRD.

**`brdx validate list`** lista los eventos de una funcionalidad.

```bash
brdx validate list --caso <ID> [--sin-validar]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--sin-validar` | Bandera | Apagada | Lista los artefactos que todavía no tienen ningún evento de validación |

```bash
brdx validate add --caso FUN-BG-001 --fecha 2027-02-03 --tipo sesion \
  --interlocutores "Funcional experto de BG; Analista de cuentas de ICBC; Líder técnico de PwC" \
  --artefacto 2.3 --artefacto CU-BG-001-AltaCuenta --artefacto RN-BG-003 \
  --resultado aprobado-con-observaciones \
  --observaciones "Aclarar en 2.11 la causa funcional del mensaje AC0003" \
  --adjunto /entrada/acta_sesion_BG_2027-02-03.pdf
brdx validate list --caso FUN-BG-001 --sin-validar
brdx build --caso FUN-BG-001     # versión nueva con la bitácora actualizada
```

| Situación | Qué hace la aplicación | Qué haces tú |
|---|---|---|
| Compuertas sin cumplir | Genera el BRD como borrador, con los pendientes marcados | Revisa `cobertura.xlsx`: cada pendiente dice qué hacer y quién lo hace |
| Un artefacto sin validación | El informe de cobertura lo marca | Regístralo con `brdx validate add` cuando se valide |
| ICBC entrega una versión nueva de la plantilla | Usa la plantilla indicada con `--plantilla` | Valídala página por página antes de usarla en una entrega |
| Diagrama demasiado grande | Lo divide en un maestro y subdiagramas | Nada |

---

## 9. Transversal A. Seguimiento de corridas

**Descripción.** Registra todo lo que pasa en cada corrida, de cualquier tipo, en seis niveles: corrida, paso, tarea, llamada a modelo, artefacto e intervención humana. Es un módulo de la imagen `brdx-py` con sus tablas en PostgreSQL: no suma servicios ni imágenes, y nada se envía a herramientas externas, como confirmó el banco.

**Para qué sirve.** Responder tres preguntas: qué está pasando ahora, qué pasó en cada paso y de dónde sale cada parte del BRD. El control de versiones del BRD (1.1) registra la corrida que generó cada versión, así que desde el documento se llega a todo su proceso.

| Comando | Qué hace |
|---|---|
| `brdx status` | Avance en vivo |
| `brdx track` | Línea de tiempo de una corrida, historia de una regla o corridas de una funcionalidad |
| `brdx track export` | Informe de corrida en xlsx y JSON |
| `brdx logs` | Eventos registrados por los servicios |
| `brdx cancel` | Detiene una corrida |

### 9.1 `brdx status`

```bash
brdx status [<C-NNNN>] [--app <código>] [--caso <ID>] [--todas] [--cada <segundos>]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `<C-NNNN>` | ID de corrida | Sin valor: lista las corridas activas y las últimas terminadas | Detalle de una corrida: avance por paso, tareas pendientes, errores, tiempo estimado y consumo de tokens |
| `--app`, `--caso` | Código o ID | Sin filtro | Filtros de la lista |
| `--todas` | Bandera | Apagada | Incluye las corridas antiguas |
| `--cada` | Segundos | Sin valor | Refresca la vista hasta que la corrida termina |

```text
$ brdx status C-0007
Corrida C-0007 · extracción · FUN-BG-001-AltaCuenta · en-curso · 14 min
Paso 4 Extraer e interpretar     312 de 480 tareas · faltan unos 6 min
Modelo   1,9 M tokens (redactor 1,4 M · verificador 0,5 M) · caché 64 %
Errores  0 · Reintentos 3 · Pendientes nuevos 2
```

### 9.2 `brdx track`

```bash
brdx track <C-NNNN> [--paso <número|nombre>] [--llamadas] [--follow]
brdx track --regla <ID>
brdx track --funcionalidad <ID>
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `<C-NNNN>` | ID de corrida | | Línea de tiempo de la corrida |
| `--paso` | 1 a 7 o el nombre del paso | Todos | Detalle de un paso: tareas, duración, reintentos y errores |
| `--llamadas` | Bandera | Apagada | Llamadas al modelo: alias, modelo, versión del prompt, tokens, latencia, uso de la caché y resultado de las validaciones de esquema, idioma y verificador |
| `--follow` | Bandera | Apagada | Muestra los eventos a medida que ocurren, en la misma sesión SSH |
| `--regla` | ID de regla | | Historia de una regla: programas y líneas, llamadas al modelo, revisiones y versiones del BRD donde aparece |
| `--funcionalidad` | ID | | Todas las corridas y versiones del BRD de una funcionalidad |

```text
$ brdx track C-0007
Corrida C-0007 · BG · alta de cuentas · commit 329c914 · brdx 0.3.0 · perfil pwc
Paso                            Duración  Estado        Detalle
1 Sincronizar e indexar         -         reutilizado   índice del commit 329c914
2 Proponer el perímetro         1 min     confirmado    25 programas en 9 aplicativos
3 Analizar el perímetro         2 min     correcto      sin huecos de parseo
4 Extraer e interpretar         9 min     correcto      64 % de las llamadas desde la caché
5 Verificar y medir cobertura   1 min     en revisión   2 elementos marcados para AL
6 Generar el BRD                -         pendiente
7 Registrar validaciones        -         pendiente
```

```text
$ brdx track --regla RN-BG-003
RN-BG-003-ImporteInicialCero · creada en C-0007 · vigente
Ancla          BG7C0010, líneas 59-60, commit 329c914
Método         IA · redactor <modelo> · prompt interpretar-regla v4 · llamada 0193 del paso 4
Revisión       aceptada en la muestra de BG (revision_BG_C-0007.xlsx)
Validación     VAL-0003, aprobado con observaciones
En el BRD      v0.1 (borrador), v1.0
```

### 9.3 `brdx track export`

```bash
brdx track export <C-NNNN> [--formato xlsx,json]
```

Genera el informe de corrida: línea de tiempo, compuertas, métricas, consumo de modelos y origen de cada artefacto. No lleva código y viaja en el paquete de entrega.

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--formato` | `xlsx`, `json` (lista) | `xlsx,json` | Formatos del informe |

### 9.4 `brdx logs`

```bash
brdx logs [--corrida <C-NNNN>] [--servicio cli|worker|parser|render|db|todos]
          [--nivel error|advertencia|info|depuracion] [--desde <30m|2h|AAAA-MM-DDTHH:MM>] [--follow]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--corrida` | `C-NNNN` | Todas | Filtra por corrida |
| `--servicio` | `cli`, `worker`, `parser`, `render`, `db`, `todos` | `todos` | Filtra por servicio |
| `--nivel` | `error`, `advertencia`, `info`, `depuracion` | `info` | Nivel mínimo |
| `--desde` | Duración o fecha y hora | Última hora | Desde cuándo |
| `--follow` | Bandera | Apagada | Sigue los eventos nuevos |

Lee los eventos que los servicios registran en la base, que son los mismos que cada contenedor escribe como JSON en su salida. Por eso no necesita acceso a Docker desde el contenedor. Para los logs crudos de un contenedor, usa Docker directamente: `docker compose logs -f worker`.

### 9.5 `brdx cancel`

```bash
brdx cancel <C-NNNN> [--motivo "<texto>"]
```

Detiene una corrida: las tareas en curso terminan o se cortan, lo hecho queda con sus puntos de control y la corrida pasa a `cancelada`. Se retoma con `brdx run --reanudar <C-NNNN>` o `brdx discover --reanudar <C-NNNN>`.

**Retención.** El resumen de cada corrida se conserva siempre; el detalle, como prompts, respuestas y eventos de tarea, el tiempo que fije `brdx.yaml`. Los prompts y las respuestas con código nunca salen del servidor.

---

## 10. Transversal B. Mejora continua

**Descripción.** Cierra el ciclo entre el banco y desarrollo. Cada corrida termina con un informe de cobertura y un paquete de mejora. Lo que se corrige por configuración se ajusta en el banco y se reprocesa solo lo afectado; lo que requiere código vuelve como una versión nueva por SFTP, escaneada con Trivy.

**Para qué sirve.** Subir la cobertura corrida a corrida sin volver a procesar todo, y que cada falla del banco llegue a desarrollo con lo necesario para diagnosticarla rápido.

**El ciclo**

1. La corrida en el banco termina y genera el informe de cobertura y el paquete de mejora.
2. El líder técnico los revisa y los lleva a PwC por el mismo camino que el BRD.
3. En desarrollo se diagnostica con el fragmento real; la reproducción anonimizada entra al banco de pruebas como caso de regresión, y se publica una versión nueva por SFTP, con Trivy.
4. En el banco, `brdx run --solo-pendientes` reprocesa solo lo afectado, y el informe compara la cobertura con la corrida anterior.

| Comando | Qué hace |
|---|---|
| `brdx improve export` | Regenera o combina paquetes de mejora |
| `brdx run --solo-pendientes` | Reprocesa solo lo afectado (sección 7.1) |
| `brdx diff` | Compara dos corridas o dos commits |
| `brdx config check`, `show` | Valida la configuración y muestra sus valores efectivos |
| `brdx bench` | Repite la evaluación sintética después de cambiar prompts o modelos (sección 3.4) |

### 10.1 `brdx improve export`

El paquete de mejora se genera solo al final de cada corrida. Este comando lo regenera con otras opciones o reúne varias corridas en un paquete.

```bash
brdx improve export --corrida <C-NNNN> [--corrida <C-NNNN> ...] [--pendientes <lista>]
                    [--categoria <lista>] [--sin-fragmentos]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--corrida` | `C-NNNN`; se repite | Obligatorio | Corridas que se incluyen |
| `--pendientes` | Lista de IDs `PEN-...` | Todos los abiertos | Limita el paquete a algunos pendientes |
| `--categoria` | Categorías del apéndice A.2 (lista) | Todas | Limita por categoría |
| `--sin-fragmentos` | Bandera | Apagada | Paquete sin código real, por si el banco restringe su salida: quedan la causa, la ubicación y la reproducción anonimizada |

**Contenido por pendiente:** identificación, causa, evidencia (fragmento real con su contexto y copybooks), impacto, acción, reproducción e historial, más una reproducción anonimizada: un fragmento mínimo con la misma estructura sintáctica, nombres y literales neutros, que la aplicación genera y verifica en el servidor antes de exportarlo. Incluye los resultados de `brdx bench` si los hay.

**Salida:** `/salidas/mejora/<fecha>-<corridas>/paquete_mejora.zip` y su `.sha256`.

### 10.2 `brdx diff`

```bash
brdx diff --base <C-NNNN|commit> --nuevo <C-NNNN|commit> [--caso <ID>] [--formato xlsx,json]
```

| Parámetro | Valores posibles | Por defecto | Significado |
|---|---|---|---|
| `--base`, `--nuevo` | IDs de corrida o commits | Obligatorios | Con corridas, compara reglas y proceso. Con commits, compara además el código: programas que cambiaron y funcionalidades cuyo perímetro los incluye, es decir, qué BRD conviene actualizar |
| `--caso` | ID | Todas las funcionalidades con corridas en ambos lados | Limita a una funcionalidad |
| `--formato` | `xlsx`, `json` (lista) | `xlsx` | Formato del informe; la consola siempre muestra el resumen |

**Qué compara:** reglas nuevas, modificadas y retiradas, con las secciones del BRD afectadas; y lo que cambió en el proceso: versiones de la aplicación y del parser, configuración, prompts, modelos, tiempos y métricas. El resultado alimenta el control de versiones (1.1).

```text
$ brdx diff --base C-0007 --nuevo C-0009
Diff C-0007 → C-0009 · FUN-BG-001-AltaCuenta
Reglas      2 nuevas · 3 modificadas · 0 retiradas
Secciones   2.3, 2.11, 2.12
Proceso     resoluciones.yaml: 1 mapeo nuevo · prompt interpretar-regla v4 → v5
Cobertura   decisiones clasificadas 98,6 % → 100 % · BRD borrador → completo
```

```bash
# Extracción nueva del repositorio: qué funcionalidades conviene reprocesar
brdx diff --base <commit-anterior> --nuevo <commit-nuevo>
```

### 10.3 `brdx config`

```bash
brdx config check [--archivo <nombre>]
brdx config show [--archivo <nombre>] [--origen]
```

| Subcomando o parámetro | Significado |
|---|---|
| `check` | Valida sintaxis y referencias: que programas y transacciones existan en el índice, que los IDs sean válidos, que cada mapeo tenga justificación y autor, y que los alias apunten a modelos con ficha. Código de salida 0 o 5 |
| `show` | Muestra el valor efectivo de cada parámetro y la huella de la configuración que registra cada corrida |
| `--archivo` | Limita a un archivo, por ejemplo `resoluciones.yaml` |
| `--origen` | Dice de dónde sale cada valor: opción, variable de entorno, archivo o valor interno |

### 10.4 Qué se corrige dónde

| Categoría del pendiente | Se corrige en | Después |
|---|---|---|
| `parseo` | Desarrollo: regla de preprocesamiento o ajuste del parser | Versión nueva, `brdx index --solo-fallidos` y `brdx run --solo-pendientes` |
| `referencia-sin-resolver` | `resoluciones.yaml`, en el banco | `brdx config check` y `brdx run --solo-pendientes` |
| `fuente-faltante` | El banco entrega la fuente; si no llega, límite aceptado | `brdx sources add` y `brdx run --solo-pendientes` |
| `lenguaje-no-soportado` | Desarrollo, si su peso lo justifica; mientras tanto, frontera documentada | Versión nueva y `brdx run --solo-pendientes` |
| `codificacion` | `brdx.yaml`: página de códigos | `brdx index --solo-fallidos` y `brdx run --solo-pendientes` |
| `clasificacion-dudosa` | Revisión funcional | `brdx review export` e `import`, y `brdx run --solo-pendientes` |
| `falla-ia` | `prompts/`, alias, tamaño de paquete o modo de salida | `brdx bench` y `brdx run --solo-pendientes` |
| `falla-externa` | Reintentos automáticos; si persiste, la corrida siguiente | `brdx run --solo-pendientes` |
| `error-interno` | Desarrollo | Versión nueva y `brdx run --reanudar` o `--solo-pendientes` |

Lo que se resuelve por configuración, como sinónimos, convenciones, mapeos de despacho y de llamadas dinámicas, página de códigos o prompts, se corrige directamente en el banco, sin versión nueva.

---

## 11. Apéndice A. Valores de referencia

### A.1 Niveles de confianza del despacho

Cada vínculo entre transacción, operación y programa guarda la capa que lo resolvió y su confianza.

| Confianza | Capa que la da | Notas |
|---|---|---|
| `oficial` | Definiciones CICS (CSD o RDO), si el banco las entrega | Programa que atiende cada transacción |
| `alta` | Despacho en el código: EVALUATE o tablas en memoria sobre EIBTRNID, códigos de operación o constantes | Evidencia directa en el código |
| `media` | Comentarios que declaran transacciones; literales de RETURN TRANSID, START, XCTL y SEND o RECEIVE MAP; catálogos de `00_catalog` | El comentario puede estar desactualizado y se contrasta con el código |
| `apoyo` | Convención de nombres | Solo propone; nunca decide sola |
| `manual` | Mapeo en `resoluciones.yaml` | La que declara quien lo carga, con su justificación |

### A.2 Pendientes

**Campos de cada pendiente:** identificación (ID estable, corrida, commit, aplicativo, programa y líneas), causa (categoría y causa técnica), evidencia (fragmento con su contexto), impacto (decisiones, reglas y secciones afectadas, y cuánto sube la cobertura si se resuelve), acción (qué hacer y quién lo hace), reproducción (comando, versiones y caso anonimizado) e historial.

| Categoría | Ejemplo | Quién lo resuelve |
|---|---|---|
| `parseo` | Construcción del dialecto que el parser no reconoce, incluidas diferencias entre COBOL 4.2 y 6.x | Desarrollo |
| `referencia-sin-resolver` | Copybook ausente, llamada dinámica, transacción sin programa o PROC que no está en el repositorio | Configuración en el banco |
| `fuente-faltante` | DDL, definición CICS, planificación batch o valor de una tabla corporativa | El banco, a pedido; si no llega, límite aceptado |
| `lenguaje-no-soportado` | Programa en PL/I, Assembler, Easytrieve o REXX dentro del perímetro | Desarrollo, si su peso lo justifica |
| `codificacion` | Archivo que no se pudo decodificar | Configuración: página de códigos |
| `clasificacion-dudosa` | Decisión sin clase con confianza suficiente | Revisión funcional |
| `falla-ia` | JSON inválido, otro idioma o desacuerdo del verificador | Configuración: prompts, alias, tamaño de paquete o modo de salida |
| `falla-externa` | Gateway caído, cuota agotada o tiempo agotado | Reintentos; si persiste, la corrida siguiente |
| `error-interno` | Excepción de la propia aplicación | Desarrollo |

| Estado del pendiente | Significado |
|---|---|
| `abierto` | Sin resolver |
| `en-revision` | Esperando una decisión funcional en un libro de revisión |
| `resuelto` | Resuelto por código, configuración, fuente o revisión |
| `limite-aceptado` | No se puede resolver: justificado por el equipo, aprobado por el funcional experto y declarado en el BRD |

### A.3 Clases de decisión

| Clase | Criterio | Destino |
|---|---|---|
| `negocio` | Cambia el resultado funcional: aceptar, rechazar, calcular, derivar o cambiar un estado | Regla RN del BRD |
| `tecnica` | Controla SQLCODE, respuestas CICS, estado de archivos, índices o buffers | Fuera del cuerpo; alimenta el comportamiento en falla (sección 3) |
| `inalcanzable` | No hay camino factible desde los puntos de entrada | Hallazgo en la sección 5; en un programa compartido, nota de no aplicable |
| `pendiente` | No se pudo clasificar con confianza | Revisión; mientras tanto, el BRD sale como borrador |

### A.4 Origen de los valores

| Origen | Ejemplo |
|---|---|
| `fijo` | Literal, constante o nivel 88; por ejemplo, el importe cero que exige BG7C0010 |
| `parametrizable` | Leído de una tabla o archivo de parámetros, con su tabla y columna; si pasa por una rutina TC, con la tabla corporativa y la clave, como las tablas 0563 y 0219 que consulta el alta ampliada |
| `entrada` | Recibido de la pantalla, del formato o de la COMMAREA |
| `calculado` | Derivado de otros valores, con su fórmula |

### A.5 Otros valores

| Concepto | Valores |
|---|---|
| Pasos de `--desde` y `--hasta` | `index` (1), `scope` (2), `analyze` (3), `extract` (4), `verify` (5), `build` (6) |
| Alias de modelo | `clasificador`, `redactor`, `verificador` |
| Señales del perímetro | `lexica`, `catalogo`, `despacho`, `datos`, `estructural` |
| Decisión en `scope.yaml` | `incluir`, `excluir`, `impacto` |
| Tipos de funcionalidad | `online`, `batch`, `servicio`, `validacion` |
| Resultados del contraste | `coincide`, `parcial`, `solo-catalogo`, `solo-codigo` |
| Decisiones del libro de validación | `Confirmar`, `Renombrar`, `Unir`, `Separar`, `Descartar`, `Posponer` |
| Decisiones del libro de revisión | `Aceptar`, `Corregir`, `Rechazar`, `Resolver`, `Limite-aceptado` |
| Resultado de una validación | `aprobado`, `aprobado-con-observaciones`, `rechazado` |
| Tipos de corrida | `indice`, `sondeo`, `bench`, `descubrimiento`, `contraste`, `extraccion` |

---

## 12. Apéndice B. Sesión de punta a punta para BG

Secuencia completa, desde la instalación hasta el primer BRD completo. Los IDs de corrida y de fuente son ilustrativos.

```bash
# ── Antes de instalar ────────────────────────────────────────────────
sh brdx-preflight.sh --gitlab https://<gitlab-interno>/xintiandi/mainframe-source \
                     --litellm https://<litellm-del-banco>
# El informe vuelve a PwC, que ajusta el paquete si hace falta.

# ── Instalación (paquete del SFTP, después del escaneo del banco) ───
cd /opt/brdx
sha256sum -c SHA256SUMS
docker load -i brdx-py-<versión>.tar
docker load -i brdx-jvm-<versión>.tar
docker load -i brdx-postgres-<versión>.tar
docker compose up -d --scale worker=4 --scale parser=3

# ── Módulo 1. Exploración ────────────────────────────────────────────
brdx doctor
brdx models probe --perfil banco
brdx bench --detach                               # evaluación sintética con DeepSeek
brdx sync --ref <commit-extraccion> --linea-base
brdx index --solo-inventario                      # volumen en minutos
brdx index --prioridad BG --detach                # índice completo, BG primero
brdx sources add --tipo catalogo-aplicativos --archivo /entrada/catalogo_aplicativos.xlsx \
  --origen "ICBC, catálogo de aplicativos y módulos"
brdx sources add --tipo catalogo-tc --archivo /entrada/catalogo_tc.xlsx \
  --origen "ICBC, catálogo de tablas corporativas"

# ── Módulo 2. Descubrimiento ─────────────────────────────────────────
brdx discover --app BG --detach                   # C-0003
brdx status C-0003

# ── Módulo 3. Contraste ──────────────────────────────────────────────
brdx discover compare --app BG --catalogo /entrada/funcionalidades_cuentas.docx --solo-normalizar
# El equipo revisa catalogo_normalizado_BG.xlsx y lo deja en /opt/brdx/entrada
brdx discover compare --app BG --lista-revisada /entrada/catalogo_normalizado_BG_rev.xlsx

# ── Módulo 4. Validación con analistas ──────────────────────────────
brdx discover review export --app BG
# Sesión con los analistas; el libro completado vuelve a /opt/brdx/entrada
brdx discover review import --app BG --archivo /entrada/validacion_BG_v1_completado.xlsx --validar-solo
brdx discover review import --app BG --archivo /entrada/validacion_BG_v1_completado.xlsx
brdx discover show --app BG

# ── Módulo 5. Extracción detallada ───────────────────────────────────
brdx run --caso FUN-BG-001 --detach               # C-0007: termina con BRD 0.1 borrador
brdx track C-0007
brdx review export --caso FUN-BG-001              # un libro por aplicativo con elementos marcados
# Los funcionales expertos revisan; los libros vuelven a /opt/brdx/entrada
brdx review import --archivo /entrada/revision_AL_C-0007_completado.xlsx
brdx config check                                 # si hubo resoluciones nuevas en resoluciones.yaml
brdx run --caso FUN-BG-001 --solo-pendientes      # C-0009: compuertas cumplidas, BRD 1.0

# ── Módulo 6. BRD y validación con negocio ──────────────────────────
brdx validate add --caso FUN-BG-001 --tipo sesion --resultado aprobado \
  --interlocutores "Funcional experto de BG; Analista de cuentas de ICBC" --artefacto BRD
brdx build --caso FUN-BG-001                      # BRD 1.1 con la bitácora
# Desde la laptop del líder técnico:
#   scp operador@<servidor>:/opt/brdx/salidas/entregas/FUN-BG-001-AltaCuenta_v1.1_* .

# ── Mejora continua ──────────────────────────────────────────────────
brdx improve export --corrida C-0007 --corrida C-0009
brdx diff --base C-0007 --nuevo C-0009
```

Con el catálogo confirmado, la siguiente funcionalidad empieza directamente en el módulo 5 (`brdx run --caso FUN-BG-002`) y reutiliza el índice, el análisis por programa, la caché de IA y las reglas ya revisadas.

---

## 13. Apéndice C. Referencia rápida de comandos

| Comando | Módulo | Qué hace | Consume modelo | Escribe |
|---|---|---|---|---|
| `brdx-preflight` | 1 | Mide el servidor antes de instalar | No | Informe local |
| `brdx doctor` | 1 | Comprueba la instalación | Mínimo, sin código | `/salidas/doctor` |
| `brdx models probe` | 1 | Ficha de cada modelo | Sí, código sintético | Base y `/salidas/modelos` |
| `brdx bench` | 1 | Evaluación sintética | Sí, código sintético | Espacio separado y `/salidas/bench` |
| `brdx sync` | 1 | Copia del repositorio fijada a un commit | No | `/repo` |
| `brdx index` | 1 | Índice del repositorio (paso 1) | No | Base y `/salidas/index` |
| `brdx sources add`, `list`, `show`, `retire` | 1 | Fuentes complementarias | No | Base y almacén de fuentes |
| `brdx discover` | 2 | Inventario de funcionalidades | Sí, una llamada por candidata | Base y `/salidas/descubrimiento` |
| `brdx discover compare` | 3 | Normalización y contraste | Sí, prosa y propuestas | Base y `/salidas/descubrimiento` |
| `brdx discover review export`, `import` | 4 | Libro de validación y catálogo confirmado | No | Base y `/salidas/descubrimiento/<APP>/catalogo` |
| `brdx discover show` | 4 | Catálogo confirmado | No | Nada |
| `brdx run` | 5 | Pasos 1 a 6 encadenados | Sí | Base, `/salidas/funcionalidades` y `/salidas/entregas` |
| `brdx scope propose`, `confirm`, `show` | 5 | Perímetro (paso 2) | No | `scope.yaml` y manifiesto |
| `brdx analyze` | 5 | Representación intermedia e inventarios (paso 3) | No | Base y `analisis/` |
| `brdx extract` | 5 | Reglas y artefactos derivados (paso 4) | Sí | Base |
| `brdx verify` | 5 | Métricas, compuertas, cobertura y pedidos (paso 5) | Sí, verificador | Base, `cobertura.xlsx` y `pedidos_banco.xlsx` |
| `brdx review export`, `import` | 5 | Revisión por excepción | No | Libros de revisión y base |
| `brdx build` | 6 | BRD .docx, anexos y paquete (paso 6) | No | `/salidas/funcionalidades` y `/salidas/entregas` |
| `brdx validate add`, `list` | 6 | Bitácora de validación (paso 7) | No | Base |
| `brdx status` | A | Avance en vivo | No | Nada |
| `brdx track`, `track export` | A | Línea de tiempo e informe de corrida | No | Informe de corrida |
| `brdx logs` | A | Eventos de los servicios | No | Nada |
| `brdx cancel` | A | Detiene una corrida | No | Estado de la corrida |
| `brdx improve export` | B | Paquete de mejora | No | `/salidas/mejora` |
| `brdx diff` | B | Comparación de corridas o commits | No | Informe de diferencias |
| `brdx config check`, `show` | B | Validación y valores efectivos de la configuración | No | Nada |
