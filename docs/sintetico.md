# Repositorio sintético de pruebas

El desarrollo de la fase 0 se hace sin el código del banco. En su lugar se usa un repositorio COBOL sintético, generado con IA a partir de la estructura del repositorio real de Altamira y de la reunión del 14/12 con el banco. **No es código del banco** y puede tener errores propios. El aplicativo BG (cuentas) trae una verdad de base contra la que se mide la aplicación.

## Dónde está

| Dato | Valor |
|---|---|
| Repositorio | <https://github.com/pwc-ar-adv-ai/mainframe-legacy-code> (GitHub Enterprise de PwC) |
| Commit de referencia | `329c914674626261508c5d6b557a3c5485f2241d` ("Upload commit", 14/12/2026), un solo commit |
| Árbol de referencia | `b52b418de653311dd502614d39c14542ab2f93ab` (huella del contenido) |
| Tamaño | 2,9 GB y unos 48 mil archivos |

Si la copia del GHE de PwC se volvió a subir, el commit puede ser otro, pero el **árbol** debe ser el mismo: es la huella del contenido. Si el árbol también difiere, el contenido cambió: compáralo con `docs/reference/file_inventory.csv` del propio sintético, avisa a Diego y registra el commit y el árbol nuevos en `config/brdx.yaml` y en esta página antes de medir nada.

## Cómo se clona

Se clona **al lado** de la carpeta de brdx, nunca adentro ni como submódulo: son 2,9 GB que Copilot indexaría, y su verdad de base quedaría en el contexto del agente que escribe el extractor.

```text
carpeta-de-trabajo/
├── brdx/                     este repositorio
└── mainframe-legacy-code/    el sintético, en solo lectura
```

Desde la carpeta de trabajo (PowerShell o bash, un comando por vez):

```bash
git clone -c core.autocrlf=false https://github.com/pwc-ar-adv-ai/mainframe-legacy-code.git
git -C mainframe-legacy-code rev-parse HEAD
git -C mainframe-legacy-code rev-parse "HEAD^{tree}"
```

El último comando debe imprimir `b52b418de653311dd502614d39c14542ab2f93ab`. Las comillas hacen falta en PowerShell.

- `core.autocrlf=false` conserva los finales de línea LF en Windows. Sin eso, Git puede convertir a CRLF los `.csv` y `.md`, y cambian las huellas SHA-256 que la verdad de base registra.
- No modifiques el clon. Si necesitas un commit de prueba (por ejemplo, para el índice incremental o `brdx diff`), créalo en una copia aparte o en una rama local que no se publique.
- En `compose/.env`, `BRDX_SINTETICO` apunta al clon (por defecto `../../mainframe-legacy-code`, relativo a la carpeta `compose/`). El compose de desarrollo lo monta en solo lectura en `/fuente/sintetico`, y `brdx sync` lo copia al volumen `repo`.
- Si necesitas que Copilot lea un archivo del sintético, adjúntalo en el chat (`#file`) o agrega la carpeta al espacio de trabajo solo mientras trabajas en el evaluador (`src/brdx_bench`).

## Qué puede leer cada parte

El extractor solo ve lo que existiría en el banco. Todo lo demás es del evaluador o entra como fuente complementaria registrada.

| Ruta del sintético | Quién la usa | Cómo |
|---|---|---|
| `*/src/**` | Extractor | Se indexa entero, **incluidas las variantes de carga**, como en el banco |
| `00_catalog/**` | Extractor | Catálogos perfilados por `brdx index` (los CSV traen BOM UTF-8) |
| `*/src/cics_artifacts/resource_definitions/**` y `*/src/db2_artifacts/ddl/**` | Extractor, según el escenario | El banco no confirmó tener CSD ni DDL completos. En el escenario `sin-fuentes` se ignoran como evidencia (`fuentes_en_repositorio` en `ignorar`); en `con-fuentes` se registran con `brdx sources add` |
| `deployment/` | Extractor, solo como fuente registrada | `schema.sql` y `schema_v2.sql` como `ddl`. Los `seed*.sql` y `vsam/` solo si un escenario lo pide |
| `scheduler_fixture/` | Extractor, solo como fuente registrada | `current_controlm_simulated.json` como `controlm` vigente y `legacy_jobtrack_simulated.ssl` como `jobtrack` histórica (desactualizada a propósito) |
| `docs/`, `tests/`, `tools/` | Solo el evaluador | Verdad de base, motor semántico en SQLite y validadores del generador |
| `docs/reference/scale_inventory.csv` y `scale_extra_inventory.csv` | Solo el evaluador | Lista de variantes de carga: se excluyen por ruta para medir precisión funcional, nunca se dan al extractor y nunca se excluyen directorios enteros |

Ninguna respuesta esperada entra al contexto del extractor, a los prompts ni a la configuración. Una prueba lo verifica (hito 3).

## Escala

| Medida | Valor |
|---|---|
| Carpetas | 24: 16 aplicativos, 7 módulos de BG(1) (BL, BO, BP, BQ, BX, PQ e YY) y AR (infraestructura) |
| Programas | 40.756 |
| Copybooks | 6.742 |
| JCL | 635 |
| Mapsets BMS | 11 |
| Líneas COBOL | 60.024.210 |
| BG | 1.458 programas y 1.997.130 líneas; con sus siete módulos, unos 3,5 M de líneas |
| Núcleo funcional | 370 programas y 17.906 líneas (113 programas en BG) |
| Carga | 39.822 variantes de plantilla (números 2000 a 7999; 1.326 en BG y 2.364 con sus módulos) y 564 programas batch de arnés (`xx3C8nnn` con JCL `xxJ000nn`; 38 en BG y sus módulos) |

Las variantes cambian constantes, destinos y segmentos y **no son funcionalidades**. Sirven para medir el índice a volumen real y para comprobar que el descubrimiento no las confunda. Una huella estructural que ignora literales y nombres las reduce a 221 formas.

## Aplicativos

`00_catalog/applications.csv` trae carpeta, prefijo de miembros, tipo, catálogo madre, descripción y procedencia. `OBSERVADO` quiere decir que el nombre salió de la captura del repositorio real; `SINTETICO / NO CONFIRMADO`, que lo eligió el generador.

| Carpeta | Prefijo | Tipo | Madre | Descripción | Procedencia |
|---|---|---|---|---|---|
| BG | BG | Aplicación | BG(1) | Cuentas | Observado |
| BL | BL | Módulo | BG(1) | Sistema de código de operación | Observado |
| BO | BO | Módulo | BG(1) | Impactación de OPS | Observado |
| BP | BP | Módulo | BG(1) | Lanzamiento de OPS | Observado |
| BQ | BQ | Módulo | BG(1) | Bloqueos - avisos (chequeras) | Observado |
| BX | BX | Módulo | BG(1) | Tratamiento de incidencias (partidas pendientes) | Observado |
| PQ | PQ | Módulo | BG(1) | Paquetes de productos | Observado |
| YY | YY | Módulo | BG(1) | Lista de tareas | Observado |
| AC | AC | Aplicación | | Administración corporativa y facultades | Sintético |
| AI | AI | Aplicación | | Identidades y clientes | Sintético |
| AL | AL | Aplicación | | Alertas y listas | Sintético |
| AM | AM | Aplicación | | Medios de pago | Sintético |
| AP | AP | Aplicación | | Préstamos | Sintético |
| AS | AS | Aplicación | | Productos y servicios | Sintético |
| BA(1) | B1 | Aplicación | | Archivo contable histórico | Sintético |
| BA | BA | Aplicación | | Contabilidad | Sintético |
| BE | BE | Aplicación | | Títulos | Observado |
| BK | BK | Aplicación | | Caja y tesorería | Sintético |
| BS | BS | Aplicación | | Basilea Service System | Observado |
| BT(1) | BT | Aplicación | | Banca telefónica | Observado |
| BY | BY | Aplicación | | Business Transfers | Observado |
| TC | TC | Aplicación | | Tablas corporativas | Observado |
| AR | AR | Infraestructura | | Arquitectura técnica (alias elegido) | Sintético |
| QG | QG | Aplicación | | Auxiliar (nombre funcional desconocido) | Sintético |

La carpeta no siempre coincide con el prefijo: `BA(1)` usa `B1` y `BT(1)` usa `BT`. Las rutas tienen paréntesis.

## Convenciones del sintético

- **Nombres** con la nomenclatura informada por el banco (posiciones 3 y 4): 1C online sin DB2 directo, 2C online con DB2 (un 2C orquestador no tiene SQL propio y la persistencia va en `xx2C1nnn`), 3C batch sin DB2, 4C batch con DB2, 7C rutina online (validaciones) y 9C rutina batch. Hay nombres fuera del patrón, como `BG4CTR10`. En el código real la convención es solo apoyo: si el código la contradice, manda el código.
- **COMMAREA** común `ACNC001` (en AC) y contrato `ARNC0200` (en AR). Los copybooks compartidos viven en el aplicativo dueño; `COPY` se resuelve por miembro en todo el repositorio y no hay nombres duplicados.
- **Despacho:** los programas de entrada `xx1C0000` tienen definiciones CICS (71 transacciones en 11 programas) y despachan con `EVALUATE` sobre `EIBTRNID` y `LINK`. Las entradas nuevas no tienen transacción: 4 online (BG1C0430, BG1C0510, BT1C0010 y BT1C0020) y 19 servicios sin llamador (los 15 programas BG2C entre BG2C0430 y BG2C0630, salvo BG2C0510, más BQ2C0020, BQ2C0030, BE2C0010 y BE2C0020).
- **Llamadas dinámicas:** 880 `CALL WS-PGM` en variantes y 1 `LINK PROGRAM(WS-PGM)` en BP2C0010 (líneas 48-49), todas con `MOVE` de un literal justo antes.
- **Otros:** VSAM por `EXEC CICS READ` (BGCVMAP) e IDCAMS; cursores en BG4CTR10 y BO4C0010; archivo FB128; DSNTIAUL; PROCs SYNCOB y SYNBIND sin fuente (solo en los 11 JCL de compilación `xxJEFU99`); nivel 78 en 6.721 copybooks; columnas 73-80 numeradas en unos 10.000 archivos; UTF-8; "COBOL 6.x" solo como comentario en 5.712 variantes; DCLGEN divididas (`GT`/`TC`) o juntas.

## Verdad de base

Todo vive en `docs/` del sintético. Las anclas (programa y líneas) se verificaron contra el código el 14/12/2026.

| Archivo | Filas | Contenido |
|---|---:|---|
| `docs/02_BG_CUENTAS_GROUND_TRUTH_V2.md` | | Las 29 operaciones y 6 procesos batch originales y los 13 casos nuevos (BG-V2-01 a 13), con el alta ampliada paso a paso |
| `docs/reference/cases.csv` | 83 | `app,key,transaction,service,validator,dao,write,terminal,title`; 29 de BG |
| `docs/reference/batch_schedule.csv` | 27 | `app,key,job,program,depends_on,description`; 6 de BG |
| `docs/reference/bg_v2_cases.csv` | 13 | `case_id,title,entry,dependency_path,expected_behavior` |
| `docs/reference/bg_rule_evidence.csv` | 239 | `case,program,line_start,line_end,kind,condition_or_sql,error` (201 `COBOL_IF` y 38 `SQL`) |
| `docs/reference/bg_v2_rule_evidence.csv` | 492 | `program,path,line,evidence,provenance` (48 programas) |
| `docs/reference/v2_core_edges.csv` | 6.634 | `source,target,type,source_path,line,detail` |
| `docs/reference/dependencies.csv` | 1.608 | `source,target,type,detail` (anexo v1 migrado) |
| `docs/reference/bg_transitive_program_dependencies.csv` | 944 | `root,direction,target,distance_class` (81 raíces) |
| `docs/reference/scale_inventory.csv` | 39.822 | `path,app,program,type,physical_lines,sha256,policy_family,direct_target,cross_target,role` |
| `docs/reference/scale_extra_inventory.csv` | 564 | `path,app,program,physical_lines,sha256,target,job,jcl,role` |
| `docs/reference/file_inventory.csv` | | `path,bytes,sha256` de todos los archivos |
| `docs/reference/volume_by_application.json`, `v2_extensions.json`, `model.json` | | Volumen por aplicativo, extensiones v2 y modelo semántico |
| `docs/validation/` | | Resultados de las validaciones del generador |
| `tests/` | | Motor semántico en SQLite y sus pruebas (`semantic_engine.py`) |

Aristas de `v2_core_edges.csv` por tipo: JCL_DATASET 2.383, COPY 1.423, JCL_PROGRAM 1.252, CALL 726, SQL_INCLUDE 343, DB2_TABLE 258, CICS_LINK 248 y DYNAMIC_LITERAL 1.

## Casos de BG

- **29 operaciones** (`cases.csv`, `app = BG`): 26 con transacción y 3 servicios internos sin transacción: `bg_active` (BG2C0030, validar cuenta operativa), `bg_owner` (BG2C0040, validar titularidad) y `bg_lock` (BG2C0100, bloquear fila para mantenimiento).
- **6 procesos batch** (`batch_schedule.csv`): BGJ0FU00 a BGJ0FU05, con BG4C0010 a BG4C0060.
- **13 casos nuevos** (`bg_v2_cases.csv`):

| ID | Caso | Entrada |
|---|---|---|
| BG-V2-01 | Alta ampliada hasta activa | BG1C0510 |
| BG-V2-02 | Conversión legacy | BG1C0430 |
| BG-V2-03 | Lanzamiento e impactación online | BP1C0010 |
| BG-V2-04 | Programar o cancelar traspaso | BG2C0630 |
| BG-V2-05 | Cadena batch de traspasos | BGJE0020 |
| BG-V2-06 | Bloqueos y chequeras | BQ2C0020 y BQ2C0030 |
| BG-V2-07 | Incidencias | BX2C0010 |
| BG-V2-08 | Paquetes de productos | PQ2C0010 |
| BG-V2-09 | Lista de tareas | YY2C0010 |
| BG-V2-10 | Títulos: liquidación | BE2C0010 |
| BG-V2-11 | Banca telefónica | BT1C0010 y BT1C0020 |
| BG-V2-12 | Basilea: exposición | BSJE0010 |
| BG-V2-13 | Consultas especializadas (14 consultas en un caso) | BG2C0430 a BG2C0620 |

BG-V2-10, 11 y 12 entran por BE, BT(1) y BS: se miden al barrer esos aplicativos. Los otros 45 casos entran por BG o sus módulos.

## Alta de cuentas: el caso piloto

**Por la transacción BG01.** BG01 → BG1C0000 (despacha por `EIBTRNID`: línea 47 `MOVE EIBTRNID TO CX-OP`, línea 100 `EVALUATE CX-OP`, línea 101 `WHEN OP-BG01`, línea 103 `EXEC CICS LINK`) → BG2C0010 → BG7C0010 (importe inicial cero, líneas 59-60, `AC0003`) → LINK a AC2C0010, AI2C0010, AL2C0010 y AS2C0010 → BG2C1010 inserta en BG_ACCOUNT y BG_OWNER. El procesamiento común audita con AC2C0040.

Perímetro: **19 programas en 5 aplicativos**: AC2C0010, AC2C0040, AC2C1010, AC2C1040, AC7C0010, AC7C0040, AI2C0010, AI2C1010, AI7C0010, AL2C0010, AL2C1010, AL7C0010, AS2C0010, AS2C1010, AS7C0010, BG1C0000, BG2C0010, BG2C1010 y BG7C0010.

**Alta ampliada (BG-V2-01).** BG1C0510 → BG2C0510 → TC2C0010 (tabla 0563 = HABILITADO, líneas 36-39; tabla 0219 = PERMITIDO, líneas 53-56) → QGDTCCT (segmento del cliente) → BG2C0010 (línea 79) → BGDTGRC → PQ2C0010 si `CX-KIND = 'P'` (líneas 95-99) → YY2C0010 da de alta la tarea y la cierra (líneas 113 y 125). Ante un error, la frontera revierte la unidad de trabajo y AR2C0999 registra el error en otra.

Con las dos entradas: **25 programas en 9 aplicativos** (suma BG1C0510, BG2C0510, TC2C0010, PQ2C0010, YY2C0010 y AR2C0999; AR, PQ, TC e YY), más la tabla QGDTCCT de QG.

**Evidencias del alta:** 105 (12 del caso `bg_open` en `bg_rule_evidence.csv` y 93 de BG1C0510, BG2C0510, PQ2C0010 e YY2C0010 en `bg_v2_rule_evidence.csv`).

**Anclas para probar el análisis**

| Programa | Líneas | Qué hay |
|---|---|---|
| BG7C0010 | 59-60 | `IF CX-AMOUNT NOT = 0` → `MOVE 'AC0003' TO CX-RESULT` |
| AI2C1010 | 16-18, 20, 24 | `SELECT STATE, KYC_UNTIL … WHERE … STATE = 'A' AND KYC_UNTIL >= CURRENT DATE`; `EVALUATE SQLCODE`; `MOVE 'AI0001'` |
| AL7C0010 | 39 | `IF CX-AMOUNT > 1000000` (umbral AML): inalcanzable en el alta, porque BG7C0010 exige importe cero |
| BP2C0010 | 48-49 | `MOVE 'BO2C0010' TO WS-PGM` y `EXEC CICS LINK PROGRAM(WS-PGM)` |
| BG2C0510 | 36, 39, 53, 56, 79, 95, 99, 113, 125 | Tablas TC 0563 y 0219 con LINK a TC2C0010, LINK a BG2C0010, condición de paquete y LINK a PQ2C0010, LINK a YY2C0010 |

## Qué no cubre el sintético

No trae `REDEFINES`, `OCCURS`, niveles 88, `COPY REPLACING`, `XCTL`, `START`, `PERFORM THRU`, `ALTER`, `GO TO` intenso (solo hay `GO TO` simple a la salida en 1.266 variantes de AC, AI, AL, BA(1) y BK; nunca en BG), llamadas dinámicas irresolubles, transacciones declaradas en comentarios ni archivos en EBCDIC. Todo eso se cubre con paquetes propios en `tests/casos_cobol/`, con prioridad en lo que el banco confirmó o dejó abierto: `GO TO` intenso, sintaxis de COBOL 6.x, transacciones en comentarios, despachadores centrales y EBCDIC.

## Errores conocidos

- La documentación del sintético cita BG4D0170 y BG4D0250, que no existen (tampoco BG2C1170 ni BG2C1250, sus equivalentes con la nomenclatura v2).
- Es generado con IA: ante una diferencia entre el extractor y la verdad de base, primero se revisa el código del sintético. Si el error es de la verdad de base, se documenta en `bench/esperados/ajustes.yaml` con su justificación; nunca se corrige el clon.

## Escenarios del banco de pruebas

| Escenario | Qué simula |
|---|---|
| `sin-fuentes` | El banco no entrega CSD ni DDL: el despacho y las restricciones se infieren del código, los catálogos y los comentarios |
| `con-fuentes` | CSD, DDL, Control-M y Jobtrack registrados con `brdx sources add` |
| `conflicto` | Una fuente contradice al código (por ejemplo, una transacción apuntando a otro programa): la diferencia se informa |
| Catálogos simulados | Catálogos de funcionalidades armados desde la lista de referencia con 12 alteraciones conocidas, para medir el contraste |
