# Glosario del proyecto

Vocabulario que usan el diseño, la guía de la CLI, el código y los prompts. Los valores en `código` se escriben exactamente así en la CLI, la configuración y las salidas.

## Proyecto y entrega

| Término | Significado |
|---|---|
| Altamira | Core bancario de ICBC escrito en COBOL, unos 60 M de líneas organizadas por aplicativo |
| Aplicativo | Sistema de Altamira identificado por dos letras en las posiciones 1 y 2 del nombre de sus programas (BG = cuentas). Su código sale de `config/aplicativos.yaml` y no siempre coincide con la carpeta (`BA(1)` usa `B1`) |
| Módulo | Parte de una aplicación madre con código propio; en el sintético, BL, BO, BP, BQ, BX, PQ e YY son módulos de `BG(1)` |
| BRD | Business Requirements Document: el entregable, un `.docx` en español por funcionalidad, con la plantilla de ICBC |
| Funcionalidad | Unidad de entrega: un BRD. ID `FUN-<APP>-NNN-<Nombre>` |
| Catálogo confirmado | Lista de funcionalidades de un aplicativo validada por los analistas del banco (`vN`) |
| Analista | Persona del banco que valida el catálogo de funcionalidades (módulo 4) |
| Funcional experto | Persona del banco que conoce un aplicativo y revisa sus reglas por excepción |
| Líder técnico | Persona de PwC que opera la aplicación por SSH y lleva los entregables a la laptop |
| Paquete de versión | Lo que se publica en el SFTP: imágenes, compose, migraciones, SBOM, informes de Trivy y sumas SHA-256 |
| Paquete de mejora | Lo que vuelve del banco a desarrollo: pendientes, métricas, configuración sin secretos y, si se piden, fragmentos de código |
| Reproducción anonimizada | Caso de prueba que reproduce un problema del código real sin su contenido; entra a `tests/casos_cobol/regresiones/` |

## Mainframe y COBOL

| Término | Significado |
|---|---|
| CICS | Monitor transaccional online. `LINK` llama a un programa y vuelve; `XCTL` transfiere sin volver; `START` inicia una transacción asíncrona; `RETURN TRANSID` encadena la próxima |
| Transacción | Código de cuatro caracteres que inicia un programa online (BG01). `EIBTRNID` la contiene en tiempo de ejecución |
| CSD / RDO | Definiciones de recursos CICS, por ejemplo qué programa atiende cada transacción |
| COMMAREA | Área de comunicación entre programas CICS. En el sintético, `ACNC001` |
| BMS | Mapas de pantalla de CICS (mapsets) |
| JCL | Lenguaje de control de trabajos batch: pasos, programas y archivos (DD) |
| PROC | Procedimiento JCL reutilizable; si falta su fuente, es un pendiente de fuente faltante |
| SYSIN | Entrada de parámetros de un paso batch; puede estar fuera del repositorio |
| DB2 / SQL embebido | Base relacional y sentencias `EXEC SQL` dentro del COBOL. `SQLCODE` indica el resultado (100 = no encontrado) |
| DCLGEN | Declaración COBOL generada desde una tabla DB2 |
| DDL | Definición de tablas, claves y restricciones |
| VSAM / IDCAMS | Archivos indexados del mainframe y la utilidad que los define |
| Copybook / `COPY` | Fragmento de código incluido en programas; `COPY REPLACING` lo incluye con sustituciones |
| Nivel 78 / nivel 88 | Constante con nombre / nombre de condición sobre un valor de un campo |
| UOW | Unidad de trabajo: se confirma con `SYNCPOINT` o se revierte con `ROLLBACK` |
| Control-M / Jobtrack | Planificadores batch del banco. Control-M es el vigente (sin extracción todavía); Jobtrack es histórico |
| Tablas corporativas (TC) | Tablas de parámetros compartidas del banco, consultadas por rutinas TC (por ejemplo las tablas 0563 y 0219) |
| Rutina de arquitectura | Rutina técnica común (errores, cancelaciones, auditoría); no es una funcionalidad |
| EBCDIC / página de códigos | Codificación del mainframe (`cp284`, `cp1145`, `cp037`) frente a UTF-8 o Windows-1252 |

## Pipeline y modelo

| Término | Significado |
|---|---|
| Corrida | Una ejecución registrada, de cualquier tipo, con ID `C-NNNN` |
| Paso | Cada uno de los siete pasos de la extracción: sync/index, scope, analyze, extract, verify, build, validate |
| Línea base | Commit fijado con `brdx sync --linea-base`; el BRD lo declara en 1.1 |
| Índice | Resultado de `brdx index` para un commit: inventario, representación intermedia, grafo, despacho, familias y salud del parseo |
| Representación intermedia (RI) | Modelo propio, independiente del parser, de cada programa con anclas a archivo y líneas |
| Punto de entrada | Lo que inicia un comportamiento observable: transacción, programa online sin llamador, rama de un programa de varias operaciones, job o servicio invocado desde otro aplicativo |
| Despacho | Cómo se llega de una transacción a un programa y a una rama. Se resuelve por capas con confianza: `oficial`, `alta`, `media`, `apoyo`, `manual` |
| Llamada dinámica | `CALL` o `LINK` cuyo destino está en una variable; se resuelve por propagación de constantes o queda con candidatos |
| Sobreaproximación declarada | Incluir en el perímetro los candidatos de una llamada no resuelta, marcados como tales |
| Perímetro | Programas, copybooks, tablas, archivos y jobs que participan en una funcionalidad. Se propone, se confirma y se congela en el manifiesto |
| Frontera | Hasta dónde se analiza: rutinas técnicas, cajas negras con contrato y decisiones de frontera (`frontera.yaml`) |
| Caja negra | Componente que se documenta por su contrato y no por su lógica interna, con motivo demostrado |
| Decisión | Punto del código donde el flujo depende de una condición. Clases: negocio, técnica, inalcanzable |
| Efecto | Resultado observable: mensaje o código, escritura en tabla o archivo, llamada, confirmación o reversión |
| Origen del valor | De dónde sale cada dato de una condición: entrada, tabla, tabla corporativa, constante, cálculo o parámetro |
| Regla de negocio (RN) | Enunciado funcional de una o más decisiones con sus efectos, anclado a evidencia |
| Evidencia / ancla | Commit, archivo y líneas (o fuente complementaria) que respaldan un elemento del BRD |
| Paquete de evidencia | Fragmento acotado de evidencia que recibe un modelo para interpretar o verificar |
| Fuente complementaria | Información que el banco entrega fuera del repositorio (DDL, CSD, Control-M, valores TC…), registrada con `brdx sources add` como `FTE-NNN` |
| Pendiente | Hueco con su causa, evidencia, impacto, acción, reproducción e historial (`PEN-<APP>-NNNN`). Categorías: `parseo`, `referencia-sin-resolver`, `fuente-faltante`, `lenguaje-no-soportado`, `codificacion`, `clasificacion-dudosa`, `falla-ia`, `falla-externa`, `error-interno` |
| Límite aceptado | Pendiente irresoluble aprobado por el funcional experto y declarado en el BRD |
| Compuerta | Umbral de una métrica de cobertura. Si alguna no se cumple, el BRD sale como borrador |
| Cobertura | Conjunto de métricas de `brdx verify`; el informe de cobertura acompaña a cada BRD |
| Revisión por excepción | Los expertos revisan solo lo marcado: baja confianza, conflictos y pendientes, más una muestra para medir precisión |
| Contraste | Comparación del inventario con la documentación del banco: `coincide`, `parcial`, `solo-catalogo`, `solo-codigo` |
| Variante de carga | Programa generado desde una plantilla en el sintético; no es una funcionalidad |
| Familia / huella estructural | Grupo de programas con la misma forma, calculada ignorando literales y nombres |

## Modelos e IA

| Término | Significado |
|---|---|
| Perfil | Juego de gateway y modelos: `pwc` (gateway de GenAI de PwC, solo con el sintético) o `banco` (LiteLLM del banco) |
| Alias | Rol de un modelo: `clasificador`, `redactor`, `verificador` |
| Ficha del modelo | Capacidades medidas por `brdx models probe`: ventana, salida máxima, nivel de salida estructurada, temperatura, razonamiento, latencias, concurrencia y español |
| Salida estructurada | Nivel 1: JSON Schema; nivel 2: modo JSON; nivel 3: esquema en el prompt. Siempre validada con pydantic |
| LiteLLM | Gateway de modelos del banco, compatible con la API de OpenAI |
| DeepSeek | Modelo principal previsto en el banco; no está en el gateway de PwC |

## Calidad y seguridad

| Término | Significado |
|---|---|
| Verdad de base | Respuestas esperadas del sintético para BG; solo la lee el evaluador |
| Evaluador / bench | `src/brdx_bench` en desarrollo y `brdx bench` en la versión: mide la aplicación contra la verdad de base |
| Trivy | Escáner de vulnerabilidades, secretos y configuración. Criterio: 0 HIGH y 0 CRITICAL sin exclusiones |
| SBOM | Inventario de componentes de cada imagen, en CycloneDX y SPDX |
| `brdx-preflight` | Script de shell que mide el servidor del banco antes de instalar |
| Z3 | Solucionador de restricciones para caminos imposibles y valores de escenarios |
| PlantUML / Smetana | Generador de diagramas y su motor de diseño en Java, sin Graphviz nativo |
| C4 / BPMN / DMN / UML | Notaciones de diagramas que pide la plantilla |
| KYC / AML | Conozca a su cliente / prevención de lavado de dinero; aparecen en reglas del sintético (AI y AL) |
