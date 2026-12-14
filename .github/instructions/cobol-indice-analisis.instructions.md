---
name: COBOL, índice y análisis
description: Conocimiento de COBOL, CICS, DB2 y JCL de Altamira para el índice, la representación intermedia, el análisis, el perímetro y las fuentes complementarias
applyTo: "src/brdx/indice/**, src/brdx/ri/**, src/brdx/analisis/**, src/brdx/perimetro/**, src/brdx/fuentes/**, jvm/parser/**"
---

# COBOL, índice y análisis

Referencias: secciones "Contexto y restricciones", "Delimitación de la funcionalidad", "Extracción de reglas de negocio" y "Cobertura y calidad" de [docs/diseno.md](../../docs/diseno.md); sección 3.6 y apéndice A de [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md); [docs/sintetico.md](../../docs/sintetico.md).

## Estructura del repositorio analizado

- Raíz con `00_catalog/` (`error_list.xlsx`, `formatos.xlsx`, `preformatos.xlsx`; en el sintético también CSV) y una carpeta por aplicativo o módulo con `src/cobol_artifacts/{programs,copybooks}`, `src/cics_artifacts/bms_mapsets`, `src/db2_artifacts/dclgen_structures` y `src/jcl`. En el sintético hay además `src/db2_artifacts/ddl` y `src/cics_artifacts/resource_definitions` (CSD), que el banco no confirmó: se tratan como fuentes, configurables con `indice.fuentes_en_repositorio`.
- El código del aplicativo no siempre coincide con la carpeta: `BA(1)` usa `B1` y `BT(1)` usa `BT`. BG(1) es una aplicación madre con los módulos BL, BO, BP, BQ, BX, PQ e YY, cada uno en su carpeta. Todo esto sale de `config/aplicativos.yaml`, nunca del código.
- Nombres de 8 caracteres: posiciones 1-2 sistema o módulo; 3-4 tipo (1C online, 2C online con DB2, 3C batch, 4C batch con DB2, 7C rutina online, 9C rutina batch). La convención es **solo apoyo**: el tipo real sale del código (EXEC CICS, SQL propio o de lo que llama, si lo ejecuta un JCL). Un 2C orquestador puede no tener SQL propio; hay nombres fuera del patrón como `BG4CTR10`. Informa las contradicciones en `convencion.xlsx`.

## Formato y dialecto

- Formato fijo: columnas 1-6 secuencia, 7 indicador (`*` y `/` comentario, `-` continuación, `D` depuración), 8-72 código (área A 8-11, área B 12-72), 73-80 identificación. Ignora 73-80 al parsear pero conserva la línea original para las anclas. En el sintético unos 10.000 archivos traen numeración en 73-80.
- COBOL 4.2 mayoritario y 6.x. Tolera el nivel 78 (constante, extensión que IBM Enterprise COBOL no define; aparece en 6.721 copybooks del sintético) y trátalo como constante para la propagación.
- Codificación: detecta y registra la de cada archivo. `auto` prueba UTF-8, después Windows-1252 y Latin-1; las páginas EBCDIC `cp037`, `cp284` y `cp1145` se configuran por aplicativo o patrón de ruta en `brdx.yaml`. Un archivo que no se decodifica nunca se pierde: queda en el inventario como pendiente `codificacion`.
- Lenguajes no soportados (PL/I, Assembler, Easytrieve, REXX): se detectan, se inventarían, se mide desde cuántos puntos de entrada se alcanzan y quedan como frontera no analizable (`lenguaje-no-soportado`).

## Resolución de referencias

- `COPY` y `EXEC SQL INCLUDE` se resuelven **por nombre de miembro en todo el repositorio**: los copybooks compartidos viven en el aplicativo dueño (`ACNC001` en AC, `ARNC0200` en AR). Si aparecen duplicados o faltantes, es un pendiente `referencia-sin-resolver` con sus candidatos; la regla de desempate es configuración.
- `COPY ... REPLACING` se aplica antes de analizar. Las DCLGEN pueden venir separadas en declaración y estructura (`GT`/`TC`) o juntas.
- Llamadas: `CALL 'PGM'` estática; `CALL WS-PGM` y `EXEC CICS LINK PROGRAM(WS-PGM)` dinámicas, resueltas por **propagación de constantes** dentro del programa y a través de la COMMAREA. En el sintético las 881 dinámicas cargan un literal justo antes (por ejemplo `MOVE 'BO2C0010' TO WS-PGM` en BP2C0010). Si no hay destino único: candidatos del código y de los programas que siguen el patrón, incluidos en el perímetro como **no confirmados** (sobreaproximación declarada), y un pendiente con dónde se arma el nombre y el mapeo que falta en `config/resoluciones.yaml`.
- Un programa con muchos llamadores y muchas llamadas dinámicas salientes, o una tabla cuyos valores coinciden con nombres de programa, es un **despachador central sospechado**: se informa en `despacho.xlsx`.

## Despacho de transacciones (por capas, cada vínculo con su confianza)

| Confianza | Capa |
|---|---|
| `oficial` | Definiciones CICS (CSD o RDO), si se registran como fuente |
| `alta` | Despacho en el código: EVALUATE o tablas sobre EIBTRNID, códigos de operación o constantes |
| `media` | Comentarios que declaran transacciones; literales de RETURN TRANSID, START, XCTL, SEND/RECEIVE MAP; catálogos de `00_catalog` |
| `apoyo` | Convención de nombres: propone, nunca decide sola |
| `manual` | `config/resoluciones.yaml`, con justificación, autor y fecha |

En el sintético, `BG1C0000` hace `MOVE EIBTRNID TO CX-OP` y despacha con `EVALUATE CX-OP` / `WHEN OP-BG01` (constante) / `EXEC CICS LINK`: la rama se resuelve propagando la constante. Las entradas nuevas como `BG1C0510` no tienen transacción: reciben la COMMAREA desde fuera del repositorio y se detectan como raíces sin llamador.

## Grafo

- Aristas con archivo y línea: COPY, INCLUDE, CALL, LINK, XCTL, START, RETURN TRANSID, tablas DB2 con su operación (lectura, alta, modificación, baja), archivos (SELECT/FD, EXEC CICS READ/WRITE/REWRITE/DELETE FILE), pasos JCL (`EXEC PGM`, PROC, DD con DSN y DISP) y datasets de intercambio entre jobs.
- El evaluador compara contra los tipos de la verdad de base (`COPY`, `CALL`, `CICS_LINK`, `SQL_INCLUDE`, `DB2_TABLE`, `JCL_PROGRAM`, `JCL_DATASET`, `DYNAMIC_LITERAL`); el índice puede tener tipos más ricos, con un mapeo explícito en `brdx_bench`.
- Las PROCs que no están en el repositorio (en el sintético `SYNCOB` y `SYNBIND`, solo en JCL de compilación) quedan como `fuente-faltante`.

## Familias de variantes

- Huella estructural por programa que ignora literales y nombres (identificadores y literales normalizados, estructura conservada), determinista y estable entre commits. En el sintético, las 39.822 variantes de carga se reducen a 221 formas.
- Nunca filtres variantes por su numeración o por listas del sintético: el evaluador las excluye por ruta para medir precisión, el extractor las trata como cualquier programa.

## Representación intermedia (RI)

- Propia e independiente del parser: estructura (divisiones, secciones, párrafos), flujo de control (PERFORM, PERFORM THRU, GO TO, ALTER, IF, EVALUATE, SEARCH, AT END, INVALID KEY, ON SIZE ERROR, respuestas CICS), diccionario de datos (niveles, PIC, REDEFINES, OCCURS, 78 y 88), flujo de datos (MOVE, COMPUTE, INITIALIZE, USING, COMMAREA), SQL (tablas, operación, columnas, predicados, cursores, COMMIT/ROLLBACK), archivos, CICS y huecos de parseo con su ubicación.
- El esquema vive en `src/brdx/ri/` (pydantic) y se exporta como JSON Schema versionado; es el contrato con `jvm/parser`.
- Si un programa falla entero, el escáner léxico tolerante extrae al menos COPY, CALL, LINK y EXEC SQL para no perder dependencias, y sus decisiones quedan pendientes.

## Análisis

- Decisión = cada IF, WHEN, condición de bucle o de nivel 88, predicado SQL que condiciona un resultado y control de excepción. Efecto = mensaje emitido, escritura en DB2 o archivo, campo de salida, llamada a otro aplicativo, código de retorno o ABEND.
- Para cada efecto, condiciones de alcance desde el punto de entrada, cruzando programas y aplicativos con el contexto del llamador. Modela el guardado y la restauración de la COMMAREA alrededor de cada LINK: define qué devuelve de verdad cada llamada.
- Las reglas en SQL son decisiones: un WHERE que filtra una lectura (por ejemplo `STATE='A' AND KYC_UNTIL>=CURRENT DATE` en AI2C1010) y el SQLCODE resultante (100 → mensaje AI0001). Sin DDL, las restricciones se infieren del manejo de SQLCODE (-803 clave duplicada, -530 clave foránea) y se marcan como inferidas.
- Origen de cada valor: `fijo` (literal, constante, 78 u 88), `parametrizable` (tabla y columna, o tabla corporativa y clave si pasa por una rutina TC, como 0563 y 0219 vía TC2C0010), `entrada` o `calculado` (con su fórmula).
- Z3 decide la factibilidad de caminos y calcula valores concretos para los escenarios. Ejemplo del sintético: la rama `IF CX-AMOUNT > 1000000` de AL7C0010 es imposible en el alta porque BG7C0010 exige importe cero; se registra como no aplicable con la prueba del solucionador.
- Patrones deterministas clasifican primero lo técnico (SQLCODE, RESP, estado de archivos, índices); la IA solo clasifica el resto, con confianza, y lo dudoso queda `pendiente`.
- El análisis se guarda por programa y commit y se reutiliza entre funcionalidades; cambia solo el contexto con que se evalúan las condiciones.

## Perímetro y frontera

- Señales: `lexica` (nombres, comentarios, literales, títulos de BMS, con `config/sinonimos.yaml`, sin acentos, mayúsculas ni plurales), `catalogo`, `despacho`, `datos` (programas que insertan en las tablas maestras) y `estructural` (raíces online y pasos batch). El orden sale de las señales; el modelo puede explicar, no decidir.
- El programa de entrada se recorta a la rama de la transacción de la funcionalidad más su procesamiento común (lectura de pantalla, auditoría, SYNCPOINT o ROLLBACK).
- La frontera la marca la funcionalidad, no el aplicativo: análisis completo de lo que valida, restringe, contabiliza o controla en cualquier aplicativo; caja negra solo para rutinas cuyo inventario demuestra que no deciden nada funcional (`config/frontera.yaml`).
