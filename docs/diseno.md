# Diseño de arquitectura: extracción de reglas de negocio y BRD desde Altamira

13 de diciembre de 2026 · Diego Mosquera

> **Copia de trabajo en Markdown del documento de diseño v3.** Fuente: el Claude Doc "Diseño de arquitectura: extracción de reglas de negocio y BRD desde Altamira" (<https://claude.ai/artifact/Hgw3V12EMZmk1WT4U2jzHe>), revisión 207, exportada el 2026-12-14.
>
> Cambios respecto del original: los cuatro diagramas se transcribieron a Mermaid; el enlace al repositorio sintético apunta a la copia del GitHub Enterprise de PwC (`pwc-ar-adv-ai/mainframe-legacy-code`); en el diagrama de arquitectura la carpeta de salidas se llama `/salidas`, como en la guía de la CLI. El resto del texto no cambió.
>
> No edites este archivo salvo pedido explícito. Si algo del diseño debe cambiar, regístralo en [decisiones/](decisiones/README.md) y se actualiza el documento original.

## Resumen ejecutivo

La propuesta es una aplicación de línea de comandos, empaquetada en Docker y operada on-premise, que deriva las reglas de negocio de las decisiones del código y genera el BRD en Word con trazabilidad completa hasta el código. Tiene dos capacidades sobre el mismo índice: descubrir las funcionalidades de un aplicativo y extraer cada funcionalidad hasta su BRD.

- **Qué hace:** a partir de un aplicativo y una funcionalidad, por ejemplo BG y alta de cuentas, delimita el código que participa, también en los otros aplicativos a los que llama, extrae cada regla con su evidencia y genera el BRD con las 25 secciones de la plantilla de ICBC: un BRD por funcionalidad.
- **Descubrimiento:** antes de extraer, un barrido por aplicativo arma un inventario de funcionalidades derivado del código y lo contrasta con el catálogo de ICBC: coincidencias, omisiones y funcionalidades adicionales. Las funcionalidades que acuerdan los analistas del banco son las que después se extraen.
- **Cómo asegura la cobertura:** inventaría cada decisión y cada efecto del perímetro, incluidas las condiciones escritas en SQL, y nunca falla: la corrida llega al final, el BRD sale como borrador mientras quede algo sin cubrir, y el informe de cobertura dice qué falta, por qué y cómo cubrirlo.
- **Cómo asegura la calidad:** el parseo, el grafo, las condiciones y los escenarios son deterministas. Los modelos solo traducen a lenguaje funcional sobre evidencia acotada, con verificación independiente, y cada versión se mide contra la verdad de base del repositorio sintético.
- **Trazabilidad:** cada regla, escenario y diagrama apunta a commit, archivo y líneas, con IDs estables que llevan el código del aplicativo donde vive la regla.
- **Seguimiento:** un componente registra cada corrida desde que se lanza hasta el BRD final: pasos, tareas, llamadas a modelos, compuertas, revisiones y artefactos, consultables por CLI y exportables con el BRD. Todo queda en el servidor.
- **Operación:** siete pasos de CLI reanudables por SSH, revisión por excepción a cargo de los funcionales expertos de cada aplicativo y registro de las validaciones.
- **Modelos:** una sola conexión compatible con la API de OpenAI, configurable por perfil: el gateway de GenAI de PwC en desarrollo y LiteLLM con DeepSeek en el banco, sin cambiar código ni imágenes. No da por sentados JSON Schema, tool calling ni embeddings: mide lo que ofrece cada modelo y usa lo que haya.
- **Lo que el banco no pudo confirmar:** el despacho de transacciones, las llamadas dinámicas, las fuentes fuera del repositorio, las capacidades de los modelos y parte de la infraestructura son supuestos configurables. La aplicación los contrasta con el código cuando puede, degrada de forma definida cuando faltan y lo informa en la cobertura.
- **Despliegue:** cinco servicios en docker compose, sobre dos imágenes propias, una de Python 3.14 y otra de Java, y PostgreSQL, en el servidor SUSE del banco y sin Internet. Las imágenes se construyen en la VM de PwC y solo se publican por SFTP si Trivy no encuentra vulnerabilidades HIGH ni CRITICAL, sin depender de exclusiones.
- **Próximo paso:** la fase 0 construye la aplicación en PwC con el repositorio sintético v2, que replica la escala del real con 60 millones de líneas, y con su verdad de base de BG; después vienen la instalación en el banco, el descubrimiento de BG y el piloto BG + alta de cuentas.

## Contexto y restricciones

La aplicación debe convertir código productivo de Altamira en un BRD que el área de negocio y funcional del banco pueda validar sin leer código. El repositorio suma unos 60 millones de líneas, y BG (cuentas) supera los 2 millones. El BRD documenta el comportamiento actual del sistema (AS-IS) como base para diseñar la solución futura. El banco ya respondió las consultas de diseño, en su mayoría de forma parcial, y no habrá nuevas instancias de consulta: lo que sigue sin confirmar se trata como un supuesto configurable con una degradación definida, como se resume al final del documento.

### Estructura del repositorio

El repositorio se organiza por aplicativo, identificado con un código de dos letras, y dentro de cada uno por tipo de artefacto. La raíz tiene además un catálogo común. El repositorio vive en el GitLab interno del banco (proyecto Xintiandi, repositorio mainframe-source). El banco congela una extracción del mainframe a una fecha y la identifica por commit; la rama dev que muestran las capturas no está confirmada como la versión productiva.

| Ruta | Contenido | Ejemplo | Uso en el análisis |
| --- | --- | --- | --- |
| `00_catalog/error_list.xlsx` | Catálogo de errores | — | Mensajería y tramas (BRD 2.11) |
| `00_catalog/formatos.xlsx` | Formatos de mensajes de transacción; en el sintético, la COMMAREA y los campos de pantalla | — | Entradas y salidas por transacción (BRD 2.8 y 2.10) |
| `00_catalog/preformatos.xlsx` | Preformatos; en el sintético, el catálogo de operaciones con transacción, servicio y campos | — | Punto de partida del perímetro; el contenido real se determina al indexar |
| `<APP>/src/cobol_artifacts/programs/` | Programas COBOL online y batch | `AC2C0010.cbl` | Fuente principal de reglas |
| `<APP>/src/cobol_artifacts/copybooks/` | Estructuras de datos y áreas de comunicación | `ACNC0100.cpy` | Diccionario de datos, valores de nivel 88, interfaces |
| `<APP>/src/cics_artifacts/bms_mapsets/` | Pantallas BMS | `ACM140.bms` | Datos capturados, navegación, story map |
| `<APP>/src/db2_artifacts/dclgen_structures/` | Estructuras DCLGEN de tablas DB2 | `ACDTAPE.txt` | Modelo de datos persistente |
| `<APP>/src/jcl/` | JCL de procesos batch | `ACJ0FU00.jcl` | Cadenas batch, archivos de intercambio |

Aplicativos visibles en la captura: AC, AI, AL, AM, AP, AS, BA, BA(1), BE, BG y BK; la lista continúa.

### Convenciones y mecanismos de Altamira

- Los nombres tienen como máximo 8 caracteres, lo que indica una exportación de bibliotecas del mainframe. Según el banco, las dos primeras posiciones identifican el sistema o módulo y las dos siguientes el tipo de programa: 1C online (presumiblemente sin DB2), 2C online con DB2, 3C batch sin DB2, 4C batch con DB2, 7C rutina online y 9C rutina batch. El sintético v2 adopta esa convención, con matices que el índice tiene que tolerar: un 2C que orquesta no tiene SQL propio y llega a DB2 por los programas de persistencia que llama, como BG2C0010 con BG2C1010, y hay nombres fuera del patrón, como BG4CTR10. Por eso la convención sigue siendo configuración por entorno: el índice clasifica cada programa por lo que hace su código (EXEC CICS, EXEC SQL propio o de lo que llama, si lo ejecuta un JCL), usa el nombre solo como apoyo e informa dónde nombre y código no coinciden.
- Las carpetas `BA` y `BA(1)` pueden ser un duplicado de exportación o dos aplicativos distintos; el índice lo determina comparando contenido y prefijos. En el sintético, BA(1) es otro aplicativo, con prefijo B1, y BT(1) usa el prefijo BT.
- Muchos programas declaran en sus comentarios las transacciones que atienden. Hay invocaciones entre módulos y aplicativos, aparentemente con EXEC CICS LINK PROGRAM, llamadas a rutinas del sistema TC (Tablas Corporativas) y rutinas de arquitectura compartidas para errores, cancelaciones y auditoría. El banco no conoce todavía el mecanismo exacto de despacho de transacciones, si hay un despachador central o tablas de despacho, ni cómo se resuelven los nombres de programa dinámicos: el diseño lo resuelve por capas, como se explica en la delimitación de la funcionalidad.
- Según lo registrado de la reunión del 14/12 con el banco, BG(1) es una aplicación madre con siete módulos (BL, BO, BP, BQ, BX, PQ e YY), las DCLGEN pueden venir divididas en declaración y estructura o juntas en un solo miembro, los fuentes llevan numeración y marcas de modificación en las columnas 73 a 80, y VSAM se usaría en la conversión entre sistemas heredados y Altamira. El diseño lo toma como supuestos configurables: `aplicativos.yaml` agrupa los módulos bajo su madre, el descubrimiento de BG barre también sus módulos y cada regla lleva el código del módulo donde vive.

### Tecnologías del repositorio real

| Tecnología o artefacto | Estado según el banco | Tratamiento en el diseño |
| --- | --- | --- |
| COBOL | 4.2 mayoritario; 6.x confirmado, versión menor desconocida | El parser elegido en la fase 0 debe cubrir los dos; la comparativa incluye construcciones de ambos |
| Copybooks, JCL, CICS y BMS, SQL embebido, DB2 y DCLGEN | Confirmados | Alcance inicial del análisis |
| Sistemas antiguos con uso intensivo de GO TO | Confirmados por el experto del banco | El flujo de control modela GO TO, PERFORM THRU y ALTER, y la fase 0 lo prueba con paquetes propios |
| VSAM | Probable | Los archivos entran al inventario de efectos: SELECT y FD, lecturas y escrituras, y EXEC CICS READ o WRITE FILE |
| PL/I, Assembler, Easytrieve y REXX | Desconocidos | El índice detecta el lenguaje de cada archivo; lo no soportado se inventaría y queda como frontera documentada |
| PROCs de JCL y miembros SYSIN externos | Hay referencias; su disponibilidad es desconocida | Se resuelven si están en el repositorio; si no, el paso batch queda con fuente faltante en el informe |
| Codificación de los archivos | Desconocida; puede no ser UTF-8 | El índice detecta la codificación, con página de códigos configurable, y conserva el mapeo de líneas para las anclas |

El inventario de lenguajes no se da por cerrado. El informe de indexación cuenta cuántos archivos hay de cada lenguaje y cuántos perímetros los tocan, y con esa medida se decide si conviene agregar soporte.

### Fuentes fuera del repositorio

| Fuente | Estado según el banco | Sin ella | Con ella |
| --- | --- | --- | --- |
| DCLGEN y declaraciones de tablas DB2 | Confirmada | — | Tablas y columnas del modelo de datos |
| DDL completo, restricciones, triggers y procedimientos almacenados | No confirmada | Restricciones inferidas del manejo de SQLCODE, por ejemplo -803 por clave duplicada, y marcadas como inferidas | Claves, foráneas y controles como evidencia directa |
| Definiciones CICS (CSD o RDO) y mapeo oficial de transacción a programa | No confirmada | Despacho resuelto por capas, cada vínculo con su confianza | Vínculo oficial entre transacción y programa |
| Planificación de Control-M | Pendiente de extracción; PwC investiga cómo obtenerla | Orden batch inferido de JCL y archivos de intercambio, marcado como no confirmado | Cadenas y dependencias vigentes |
| Cadenas históricas de Jobtrack | Ofrecidas por el banco | — | Referencia para proponer el orden batch, no para afirmarlo, porque pueden no reflejar lo vigente |
| Catálogo de tablas corporativas (TC) | Ofrecido por el banco | Se documentan la rutina y la clave consultadas | Nombre y significado funcional de cada tabla |
| Valores de tablas corporativas y parametrizaciones de productos y subproductos | Según necesidad | La regla dice qué parámetro decide y el valor queda en la lista de pedidos | Valor vigente, con su fecha, en el diagrama de decisión (2.3) |
| Definiciones de archivos VSAM | No confirmada | Registro desde FD y copybooks; archivo físico desde el DD del JCL | Claves y organización del archivo |
| Acceso directo a DB2 productivo | No confirmado | No hace falta: el diseño no lo usa | — |
| Catálogo de aplicativos y módulos | Existe | Nombres tomados del código y de la configuración | Nombres oficiales en el BRD y en el mapa de interacciones |
| Documentación de funcionalidades de cuentas | El banco la va a compartir | El descubrimiento entrega su inventario y el contraste se hace cuando llegue | Contraste y validación del catálogo de funcionalidades |

Las fuentes complementarias entran a medida que el banco las entrega. `brdx sources add` registra cada una con su tipo, origen, fecha, huella y vigencia, y todo lo que se deriva de ella la cita como evidencia, igual que a una reunión. Al sumar una fuente, el sistema marca lo que depende de ella y `brdx run --solo-pendientes` reprocesa solo eso. Los valores paramétricos no se piden en bloque: el informe de cobertura arma la lista exacta de tablas, claves y reglas que los necesitan, porque el banco los entrega cuando hacen falta para interpretar una regla y no da acceso general a las tablas productivas.

### Qué implica la escala

Ningún análisis profundo puede leer los 2 millones de líneas de BG por cada funcionalidad. Primero hay que aislar el código que participa en la funcionalidad. Para eso hace falta un mapa de dependencias de todo el repositorio, porque una funcionalidad cruza aplicativos: alta de cuentas valida facultades, clientes y restricciones en otros aplicativos, y esas reglas también van al BRD. Tampoco se conoce el volumen: cuántos aplicativos hay, cuántos programas y funcionalidades tiene BG ni cuántos BRD se esperan. El índice y el descubrimiento lo miden en la instalación, y con esas cifras se dimensiona el plan. El sintético v2 reproduce esa escala, con 60 millones de líneas en 40.756 programas, así que el rendimiento del índice se mide a volumen real desde la fase 0.

### Repositorio sintético para desarrollo

En la VM de PwC no estará el repositorio del banco; solo llegan los fragmentos de los paquetes de mejora. El desarrollo usa un [repositorio sintético](https://github.com/pwc-ar-adv-ai/mainframe-legacy-code), generado con IA a partir de la estructura del real y de la reunión del 14/12 con el banco, y congelado en el commit 329c914. Replica la escala del real: 24 carpetas entre aplicativos, módulos e infraestructura, 40.756 programas, 6.742 copybooks, 635 JCL y 60.024.210 líneas COBOL. BG tiene 1.458 programas y 1.997.130 líneas; con sus siete módulos suma 3,5 millones.

Tiene dos capas. El núcleo funcional son 370 programas y 17.906 líneas, y en BG trae una referencia funcional que sirve como verdad de base. La carga son 39.822 variantes generadas por plantilla y 564 programas batch que las ejecutan: cambian constantes, destinos y segmentos, y no representan funcionalidades independientes. Sirven para medir el índice a volumen real y para probar que el descubrimiento no las confunda con funcionalidades.

| Qué trae | Cómo lo usa el diseño |
| --- | --- |
| Referencia funcional de BG: los 29 servicios y 6 procesos batch originales, con validaciones, flujo, SQL y cierre transitivo, y 13 casos nuevos, como el alta ampliada hasta cuenta activa | Medir el perímetro propuesto para cada caso |
| Evidencias de reglas por programa y líneas: 239 de los servicios originales, con condición y código de error, y 492 de los casos nuevos | Medir cobertura y precisión de las reglas extraídas |
| 6.634 aristas del núcleo con archivo y línea (COPY, CALL, LINK, SQL, tablas y JCL), el cierre transitivo de 81 programas raíz de BG y 1.608 dependencias tipificadas de los servicios originales | Medir el grafo del paso 1, arista por arista |
| Inventario de las variantes de carga, con huella SHA-256, líneas y destinos | Medir el índice a volumen real y excluir las variantes de la muestra funcional |
| Catálogos: operaciones (preformatos), COMMAREA y campos de pantalla (formatos) y textos de error de los servicios originales; aplicativos y módulos con su aplicación madre; tablas corporativas 0563 y 0219 sin significado confirmado; códigos de error nuevos sin texto | Probar el perfilado de catálogos, la propuesta de perímetro y la lista de pedidos al banco |
| DDL, definiciones CICS, un archivo VSAM con su definición IDCAMS y la planificación batch simulada en dos versiones: la vigente y una histórica desactualizada | Probar el análisis con esas fuentes y sin ellas, y cuando dos fuentes no coinciden |
| Lista de casos de BG: 29 operaciones, 6 procesos batch y 13 casos nuevos, con su título | Simular el catálogo del banco para medir el descubrimiento y el contraste, también con versiones alteradas a propósito |

La documentación, los inventarios y las pruebas del sintético nunca entran al análisis: el extractor lee solo lo que tendría en el banco, el código de `*/src/` y los catálogos, y un evaluador aparte compara. Para medir precisión, el evaluador excluye por ruta las variantes de carga; para medir volumen, el índice procesa todo. Las anclas de la referencia coinciden con el commit, pero el sintético puede tener errores: su documentación nombra programas de persistencia que no existen, como BG4D0170. Por eso cada diferencia se revisa contra el código antes de contarla como falla del extractor.

El sintético también trae patrones que el diseño tiene que resolver:

- **Nomenclatura:** sigue la del banco, con 1C, 2C, 3C, 4C, 7C y 9C en las posiciones 3 y 4. Un 2C que solo orquesta llega a DB2 a través de un programa de persistencia, así que la comparación entre nombre y código cuenta también el acceso indirecto.
- **Aplicación madre y módulos:** BG(1) agrupa a BG y a siete módulos en carpetas propias: BL, BO, BP, BQ, BX, PQ y YY. El alta ampliada cruza BG, AC, AI, AL, AS, TC, QG, PQ, YY y AR.
- **Despacho en dos estilos:** las transacciones de los servicios originales llegan a un programa de entrada que lee la pantalla, elige el servicio con un EVALUATE sobre EIBTRNID, lo llama por LINK y confirma o revierte con SYNCPOINT; tienen definición CICS. Los programas de entrada nuevos, como BG1C0510, y varios servicios reciben la COMMAREA de un canal que no está en el repositorio y no tienen transacción.
- **Parámetros y reglas en SQL:** el alta ampliada consulta las tablas corporativas 0563 y 0219 por TC2C0010 y compara el valor con un literal; esos valores solo están en datos de prueba. Otras condiciones viven en el WHERE, como el KYC vigente o el segmento activo, y el rechazo sale de un SQLCODE 100.
- **Contratos compartidos:** los servicios originales comparten una COMMAREA de 181 bytes y los nuevos un área común. Sus copybooks viven en el aplicativo que los define, AC y AR, así que COPY se resuelve por miembro en todo el repositorio. El llamador guarda y restaura la COMMAREA después de cada LINK.
- **Batch, archivos y unidad de trabajo:** cursor DB2, archivo de 128 bytes por DD, validación batch sin DB2, unload con DSNTIAUL, condiciones entre pasos y una lectura VSAM por CICS. El error de la frontera se registra en otra unidad de trabajo (AR2C0999), y los JCL de compilación usan PROCs que no están en el repositorio.
- **Llamadas dinámicas y GO TO:** 880 CALL y un LINK toman el programa de una variable, siempre cargada con un literal justo antes, así que la propagación de constantes los resuelve. 1.266 variantes de AC, AI, AL, BA(1) y BK saltan con GO TO a un párrafo de salida; ni el núcleo ni BG lo usan.
- **Formato y dialecto:** formato fijo, con numeración en las columnas 73 a 80 en unos 10.000 archivos, UTF-8 con acentos en comentarios, constantes de nivel 78 (una extensión que IBM Enterprise COBOL no define) y DCLGEN divididas en declaración y estructura. 5.712 variantes se declaran COBOL 6.x en un comentario, sin sintaxis propia de esa versión.
- **Ausencias:** no trae REDEFINES, OCCURS, niveles 88, COPY REPLACING, PERFORM THRU, ALTER, XCTL, START, GO TO intenso, llamadas dinámicas que la propagación de constantes no resuelva, comentarios que declaren transacciones ni archivos en EBCDIC. Esos casos se prueban con paquetes propios y con código público; el GO TO intenso tiene prioridad, porque el banco confirmó que existe.

### Restricciones de operación

El sistema se desarrolla en una VM de PwC sin el repositorio del banco, se entrega por SFTP y corre en un servidor del banco aislado de Internet. Lo opera el equipo del proveedor, no analistas del banco.

| Restricción | Consecuencia de diseño |
| --- | --- |
| Servidor SUSE on-premise (16 vCPU, 64 GB de RAM, 2 TB NVMe), sin salida a Internet; x86\_64 según lo informado, pero el banco aún no confirmó la arquitectura ni las versiones de SUSE, Docker Engine y docker compose | Imágenes Docker autocontenidas, construidas fuera y cargadas en el servidor; nada se descarga en ejecución; CPU y memoria repartidas por servicio; una verificación previa mide el servidor antes de instalar |
| En el banco, solo modelos vía LiteLLM, con DeepSeek como modelo principal previsto; en desarrollo, el gateway de GenAI de PwC, que no ofrece DeepSeek. Ventana de contexto, salida máxima, JSON Schema, tool calling y embeddings sin confirmar en ninguno de los dos | Un único adaptador compatible con la API de OpenAI, perfiles por configuración y una ficha de cada modelo que mide sus capacidades; el diseño no depende de un modelo concreto, de su ventana ni de capacidades opcionales |
| GitLab interno (proyecto Xintiandi, repositorio mainframe-source), congelado a una fecha e identificado por commit; falta confirmar el commit definitivo, su correspondencia con producción y si se autoriza clonar | El análisis trabaja sobre una copia local fijada a un commit, que el BRD informa; si no se autoriza clonar, se usa un archivo del commit que entregue el banco |
| Acceso por SSH, solo línea de comandos | CLI con pasos reanudables que corren desatendidos; la revisión se hace con archivos, sin interfaz web |
| Docker y docker compose; modo rootless, permisos del usuario SSH y restricciones de volúmenes y redes sin confirmar | Un servicio por responsabilidad y un único archivo compose; contenedores sin root ni privilegios; el paquete trae un script equivalente por si docker compose v2 no está disponible |
| Desarrollo en una VM de PwC, también en Windows con Docker Desktop, sin el repositorio del banco | Pruebas con el repositorio sintético y su verdad de base; imágenes linux/amd64; lo que depende del banco se ajusta por configuración, sin reconstruir imágenes |
| Python 3.14 acordado para todo el proyecto | La imagen brdx-py, las pruebas y las herramientas de desarrollo usan Python 3.14, con dependencias que publican ruedas para esa versión |
| Imágenes entregadas por SFTP, con el procedimiento pendiente de ratificar por infraestructura de ICBC, y escaneadas con Trivy por PwC y por el banco; versión, configuración y política de excepciones del banco desconocidas | Imágenes mínimas, versionadas, con SBOM, y cero vulnerabilidades HIGH y CRITICAL sin depender de exclusiones; PwC conserva los informes de cada versión y los entrega cuando el banco los pide |
| Alcance transversal entre aplicativos | El perímetro sigue las dependencias a cualquier aplicativo y sus reglas entran al BRD |
| Un BRD por funcionalidad; el banco pide explorar el aplicativo, descubrir sus funcionalidades y contrastarlas con su catálogo antes de extraer | Dos capacidades sobre el mismo índice: descubrimiento por aplicativo y extracción por funcionalidad, con un catálogo validado entre ambas |
| Volumen sin dimensionar: cantidad de aplicativos, de programas y funcionalidades de BG y de BRD, plazos y tiempo máximo de proceso desconocidos | El índice y el descubrimiento miden el volumen real, y lo analizado para una funcionalidad se reutiliza en las siguientes |
| Opera el equipo del proveedor; validan los analistas y funcionales expertos de cada aplicativo | Automatización máxima y revisión por excepción repartida según el aplicativo donde vive cada regla |
| BRD en español, formato .docx, sin Word original de la plantilla | Plantilla Word reconstruida desde el PDF y redacción en español funcional |
| El BRD sale del servidor por la laptop del líder técnico hacia un repositorio de archivos | Un paquete de entrega por corrida, con sumas de verificación, listo para copiar por SSH |
| Seguimiento de todo el pipeline, desde la ejecución hasta el BRD final, sin envío a herramientas del banco | Componente de seguimiento que registra corrida, pasos, tareas, llamadas a modelos y artefactos, consultable por CLI y exportable con el BRD; todo queda en el servidor |

### Lo que exige la plantilla BRD

La plantilla de ICBC (Xintiandi, Anexo 1, 13 páginas) fija exigencias que condicionan el diseño:

- **Alcance taxativo:** listar cada módulo, programa, copybook y rutina analizados (1.3).
- **Nomenclatura estricta:** IDs `[PREFIJO]-[SISTEMA]-[Número]-[Descripción]` para 13 tipos de artefacto, como `CU-CC-001-ConsultaSaldo` (1.5).
- **Cobertura total:** escenarios para "la totalidad de las casuísticas" y diagramas con todos los caminos: feliz, alterno y de error (2.3 y 2.4).
- **Origen de los valores:** distinguir valores fijos en el código de valores parametrizables (2.3).
- **Trazabilidad biunívoca:** regla, programa, diagrama de decisión, caso de uso y escenario (2.12).
- **Notaciones estándar:** C4 nivel 1, BPMN 2.0, DMN, UML de casos de uso y de secuencia, y jerarquía funcional de 3 niveles (2.1 a 2.7).
- **Lenguaje funcional:** narrativa y glosario que traducen los mnemónicos de Altamira a terminología de negocio (2.2 y 2.17).
- **Validación registrada:** cada diagrama, matriz y flujo respaldado por al menos un evento de validación con negocio (sección 4).

En consecuencia, la aplicación no puede ser un resumidor de código. Tiene que ser un sistema de extracción basado en evidencia, con inventario exhaustivo, registro de cada punto de decisión del código y un circuito de validación con negocio.

## Principios de diseño

Diez reglas deciden cada compromiso técnico del sistema:

1. **Sin evidencia no hay regla.** Toda regla y todo comportamiento que describe el BRD apunta a commit, archivo y líneas; lo que aportan reuniones, documentos o fuentes complementarias cita esa fuente. Lo que no se puede anclar no entra al BRD y queda como pregunta abierta.
2. **Determinista primero, IA después.** El parseo, el grafo, el perímetro, las condiciones y los escenarios se calculan sin IA. El modelo traduce a lenguaje funcional, clasifica lo que los patrones no resuelven, agrupa y nombra, siempre sobre fragmentos acotados.
3. **Cobertura contable.** Cada decisión y cada efecto del perímetro termina clasificado como regla de negocio, lógica técnica, código inalcanzable o pendiente. Un BRD solo se declara completo con cero pendientes; mientras tanto sale como borrador, con los pendientes a la vista.
4. **Nunca falla, siempre explica.** Una falla afecta solo a la tarea donde ocurre, nunca a la corrida. El pipeline llega al final, genera el BRD con lo que pudo cubrir y un informe de cobertura que dice qué faltó, por qué y qué hace falta para cubrirlo, con detalle suficiente para corregirlo en desarrollo y volver a ejecutar.
5. **Lo desconocido es un supuesto explícito.** Lo que el banco no confirmó, como el despacho de transacciones, las convenciones, las fuentes fuera del repositorio o las capacidades de los modelos, se declara en configuración. La aplicación lo contrasta con el código cuando puede, degrada de forma definida cuando falta y lo informa en la cobertura; corregir un supuesto es cambiar configuración, no código.
6. **La funcionalidad manda, no el aplicativo.** El perímetro es el de la funcionalidad: se siguen las dependencias hacia cualquier aplicativo, y sus reglas entran al BRD con la misma profundidad que las del aplicativo de partida.
7. **Independiente del modelo y del gateway.** El sistema funciona con los modelos del gateway configurado, el de GenAI de PwC en desarrollo o LiteLLM en el banco, sea cual sea su ventana de contexto y sin suponer capacidades opcionales como JSON Schema, tool calling o embeddings. La calidad no depende de tener un modelo fuerte.
8. **Reproducible.** El mismo commit, la misma configuración y los mismos modelos producen el mismo BRD con los mismos IDs. Cada corrida queda registrada de punta a punta en el seguimiento, con prompts, respuestas y versiones para auditoría.
9. **Autocontenido, mínimo y limpio.** Todo viaja en imágenes Docker que solo contienen lo que ejecutan, y ninguna sale de PwC con vulnerabilidades HIGH o CRITICAL; ese resultado no depende de exclusiones. En ejecución solo hay tráfico hacia el servidor Git y hacia el gateway de modelos.
10. **Revisión humana por excepción.** Los funcionales expertos de cada aplicativo revisan solo lo que el sistema marca: baja confianza, conflictos y pendientes. Sus correcciones se guardan y sobreviven a nuevas corridas.

## Arquitectura general

La aplicación es un conjunto de servicios Docker en el servidor SUSE del banco, operado por SSH, cuya única salida es hacia Git y LiteLLM.

```mermaid
---
title: Todo corre en el servidor del banco; solo habla con Git y LiteLLM
---
flowchart LR
  equipo["Equipo del proveedor<br/>Opera solo por SSH"]:::externo
  llm["LiteLLM del banco<br/>Único acceso a modelos"]:::externo
  git["Git del banco<br/>Código fuente productivo"]:::externo
  subgraph servidor["Servidor SUSE del banco · docker compose · sin salida a Internet"]
    cli["CLI brdx<br/>Orquesta pasos reanudables"]
    workers["Workers × N<br/>Análisis y llamadas a IA"]
    copia["Copia del repositorio<br/>Solo lectura, commit fijo"]
    parser["Analizador COBOL (JVM)<br/>Sintaxis, control y datos"]
    gen["Generador BRD<br/>docx y diagramas PlantUML"]
    salidas["Salidas en /salidas<br/>BRD, revisión y bitácoras"]
    db[("PostgreSQL<br/>grafo, reglas, evidencias, cobertura,<br/>caché de IA y eventos de seguimiento")]
  end
  equipo <-->|SSH| cli
  llm <-->|"API compatible con OpenAI"| workers
  git -->|"git fetch"| copia
  cli -->|tareas| workers
  copia -->|código| workers
  workers -->|parseo| parser
  cli -->|construye| gen
  gen -->|escribe| salidas
  cli & workers & parser & gen -.-> db
  classDef externo stroke-dasharray: 5 5
```

*Seguimiento de corridas: cada servicio registra sus eventos en PostgreSQL, desde `brdx run` hasta el BRD final.*

Los recuadros punteados están fuera del servidor y solo tres conexiones cruzan su borde. La CLI reparte tareas a los workers, que leen la copia del repositorio, usan el analizador COBOL y consultan a LiteLLM; todos los servicios comparten PostgreSQL y registran sus eventos en el seguimiento de corridas. En la VM de PwC el esquema es el mismo, pero los modelos llegan por el gateway de GenAI de PwC.

## Descubrimiento de funcionalidades

El banco pidió empezar por un barrido: que la aplicación detecte las funcionalidades de BG en el código, las contraste con la documentación que ICBC va a compartir y, recién con las funcionalidades acordadas, extraiga cada una y genere un BRD por funcionalidad. La documentación del banco es la referencia de validación, no la fuente: no hay un catálogo formal y exhaustivo de casos de uso, no hay BRD previos y los límites de cada funcionalidad no están definidos. Por eso el descubrimiento es una capacidad aparte, que corre sobre el mismo índice que la extracción y no la reemplaza.

```mermaid
---
title: Primero el catálogo validado de funcionalidades, después un BRD por cada una
---
flowchart LR
  subgraph descubrimiento["Descubrimiento · una vez por aplicativo"]
    e1["1. Exploración<br/>brdx index<br/>inventario, grafo y dependencias"]
    e2["2. Descubrimiento · IA<br/>brdx discover<br/>funcionalidades desde el código"]:::ia
    e3["3. Contraste · IA<br/>brdx discover compare<br/>coincidencias, omisiones y adicionales"]:::ia
    e4["4. Validación<br/>libro xlsx con los analistas<br/>nombres y límites"]
    doc["Documentación de ICBC"]:::externo
    e1 --> e2 --> e3 --> e4
    doc --> e3
  end
  catalogo[("Catálogo confirmado de BG<br/>funcionalidades con ID y límites")]
  subgraph extraccion["Extracción · por funcionalidad"]
    e5["5. Extracción detallada · IA<br/>brdx run --caso FUN-BG-001<br/>pipeline de siete pasos"]:::ia
    e6["6. BRD por funcionalidad<br/>brdx build<br/>completo o borrador"]
    e5 --> e6
    e6 -->|"siguiente funcionalidad, reutilizando lo ya analizado"| e5
  end
  e4 --> catalogo --> e5
  classDef ia fill:#efe7ff,stroke:#7a5af8
  classDef externo stroke-dasharray: 5 5
```

*Las etapas marcadas con IA usan modelos sobre evidencia acotada; el resto es determinista.*

El descubrimiento corre una vez por aplicativo y deja un catálogo validado; desde ahí, cada funcionalidad recorre la extracción y reutiliza lo ya analizado para las anteriores. La tabla dice qué comando cubre cada etapa y qué produce.

| Etapa que pidió el banco | Qué hace la aplicación | Comando | Resultado |
| --- | --- | --- | --- |
| 1. Exploración del aplicativo | Indexa todo el repositorio y perfila BG y los aplicativos que llama | `brdx index` (paso 1 del pipeline) | Programas por tipo, líneas, transacciones, pantallas, tablas, jobs, lenguajes y dependencias con otros aplicativos |
| 2. Descubrimiento de funcionalidades | Agrupa los puntos de entrada en funcionalidades, que la IA nombra y describe sobre evidencia | `brdx discover --app BG` | Inventario de funcionalidades derivado del código, con evidencia y confianza |
| 3. Contraste con el catálogo de ICBC | Busca la correspondencia entre el inventario y la documentación del banco | `brdx discover compare` | Matriz de contraste: coincidencias, omisiones y funcionalidades adicionales |
| 4. Validación con analistas | Arma el libro de revisión para acordar funcionalidades y límites | `brdx discover review export` e `import` | Catálogo confirmado y versionado de BG |
| 5. Extracción detallada | Corre el pipeline de siete pasos para una funcionalidad del catálogo | `brdx run --app BG --caso FUN-BG-001` | Reglas con evidencia e informe de cobertura |
| 6. Generación del BRD | Genera el documento en el paso 6 del pipeline | `brdx build` | Un BRD .docx por funcionalidad |

### Cómo se detectan las funcionalidades

- **Puntos de entrada:** todo lo que puede iniciar un comportamiento observable: transacciones CICS, resueltas por las capas de despacho; programas online que reciben una pantalla o una COMMAREA y que ningún programa del repositorio llama; ramas de un programa que atiende varias operaciones; jobs JCL y sus pasos; y servicios que otros aplicativos invocan.
- **Agrupación:** los puntos de entrada se agrupan en funcionalidades candidatas por lo que comparten en el grafo: el servicio que llaman, las tablas que escriben con su operación (alta, modificación, baja o consulta), la pantalla o la operación de catálogo que los une y sus nombres. Una funcionalidad puede tener varios puntos de entrada, como una consulta previa y una confirmación, y un programa que atiende muchas operaciones se recorta por rama.
- **Familias de variantes:** los programas generados desde una misma plantilla, que solo cambian literales y nombres, se agrupan por una huella estructural del código. La familia aparece una sola vez, con su cantidad de miembros y sus diferencias, y los analistas deciden si es una funcionalidad, varias o ninguna. En el sintético v2, las 39.822 variantes de carga se reducen a 221 formas estructurales.
- **Descripción con IA:** por cada candidata, el modelo recibe un paquete acotado con títulos de pantalla, comentarios de cabecera, operación de catálogo, tablas con su operación, mensajes que emite y aplicativos que llama, y devuelve nombre funcional, descripción breve, tipo y las evidencias que usó. Es una llamada por candidata, no por programa: el costo crece con las funcionalidades, no con las líneas.
- **Tipos:** online, batch, servicio para otros aplicativos y validación compartida. Las rutinas de arquitectura (errores, cancelaciones y auditoría) y las técnicas no son funcionalidades: se listan aparte, con quién las usa.
- **Identificación:** cada funcionalidad recibe un ID estable con la estructura de la plantilla, como FUN-BG-001-AltaCuenta. FUN no es uno de los prefijos de la plantilla, sino el de la unidad de entrega, y aparece en el control de versiones y en el alcance de su BRD.

### Contraste con el catálogo del banco

`brdx discover compare --catalogo <archivo>` acepta la documentación del banco en el formato en que llegue: Word, PDF o Excel. Primero la normaliza a una lista con el ID del banco si existe, nombre, descripción, módulo y las transacciones o programas que mencione, cada ítem con su página o celda de origen. Las tablas se leen de forma determinista y la prosa con ayuda del modelo; el equipo revisa esa lista antes de contrastar, porque es la referencia.

La correspondencia se busca de lo más firme a lo más débil: primero transacciones, programas u operaciones que el catálogo nombra; después los nombres, con el diccionario de sinónimos; y al final una propuesta del modelo sobre nombre y descripción, con su confianza, que nunca se acepta sin evidencia.

| Resultado | Significado | Qué se hace |
| --- | --- | --- |
| Coincide | Una funcionalidad del barrido corresponde a una del catálogo | Pasa a validación con la evidencia de la correspondencia |
| Parcial | El catálogo agrupa varias del barrido o al revés, o los límites difieren | Los analistas acuerdan el límite y la aplicación une o separa |
| Solo en el catálogo | El barrido no la encontró | Búsqueda dirigida con sus términos y transacciones; si no aparece, se explica: vive en otro aplicativo, está fuera del repositorio, fue dada de baja o es lógica que el barrido no reconoce, y esto último es un pendiente para desarrollo |
| Solo en el código | El barrido la encontró y el catálogo no la menciona | Funcionalidad adicional: no documentada, técnica o código sin uso; deciden los analistas |

El barrido se mide con tres cifras: puntos de entrada asignados a una funcionalidad o descartados con motivo (meta, 100 %), ítems del catálogo con correspondencia o con explicación (meta, 100 %) y recuperación, que es la proporción de funcionalidades del catálogo que el barrido encontró sin búsqueda dirigida. Esa última responde lo que pregunta el banco: si el barrido deja algo afuera.

### Validación y catálogo confirmado

`brdx discover review export` genera un libro xlsx para los analistas con la matriz de contraste: cada funcionalidad con su evidencia, su correspondencia y columnas para confirmar, renombrar, unir, separar, descartar y fijar sus límites, es decir, los puntos de entrada incluidos y excluidos. `brdx discover review import` guarda el catálogo confirmado y versionado. Desde ahí, la extracción de una funcionalidad parte de sus puntos de entrada ya acordados, y la compuerta del perímetro se cumple sin otra confirmación mientras esos límites no cambien. Sin catálogo validado, la extracción funciona igual, con un nombre de funcionalidad libre.

El descubrimiento sigue los mismos principios que la extracción: siempre termina, registra su corrida en el seguimiento y lista lo que no pudo agrupar o describir, con su motivo. Tampoco repite trabajo: usa el índice, y lo que calcula, como puntos de entrada, cierres en el grafo y análisis por programa, queda disponible para todas las extracciones.

### Medición con el sintético

En el sintético v2, el barrido de BG y sus módulos debe encontrar las 29 operaciones originales, 26 con transacción y 3 servicios internos (validar cuenta operativa, validar titularidad y bloquear fila para mantenimiento), sus 6 procesos batch y los 13 casos nuevos; los que entran por BE, BT o BS se miden en el barrido de esos aplicativos. Entre los casos nuevos hay entradas sin transacción definida, como el alta ampliada de BG1C0510, la cadena batch que arranca en BGJE0020 y 14 consultas especializadas que la verdad de base reúne en un solo caso. Las 1.326 variantes de carga de BG tienen que aparecer agrupadas en familias y nunca como funcionalidades. Para medir el contraste, el banco de pruebas arma catálogos simulados a partir de esa lista, con alteraciones conocidas: funcionalidades quitadas, renombradas con sinónimos, unidas, separadas y una que no existe. El evaluador comprueba que cada alteración caiga en la categoría correcta. Como en la extracción, la lista de referencia nunca entra al análisis.

## Pipeline de punta a punta

Para cada funcionalidad, siete pasos de CLI llevan del repositorio al BRD, y dos compuertas deciden si el BRD sale completo o como borrador, sin detener la corrida.

```mermaid
---
title: La corrida siempre llega al BRD; las compuertas deciden si sale completo o como borrador
---
flowchart TB
  p1["1. Sincronizar e indexar<br/>brdx sync, index · todo el repositorio, por commit"]
  p2["2. Proponer el perímetro<br/>brdx scope · del catálogo confirmado o con evidencia"]
  g1{"¿Perímetro<br/>confirmado?"}
  n1["Sigue con el propuesto<br/>Marcado como no confirmado"]
  p3["3. Analizar<br/>brdx analyze · decisiones, efectos y orígenes"]
  p4["4. Extraer e interpretar · IA<br/>brdx extract · reglas, casos de uso y escenarios"]:::ia
  p5["5. Verificar y medir cobertura · IA<br/>brdx verify · fidelidad, anclas y cobertura"]:::ia
  g2{"¿Cumple las<br/>compuertas?"}
  n2["BRD en borrador<br/>Con pendientes e informe de cobertura"]
  p6["6. Generar el BRD<br/>brdx build · docx, diagramas y anexos"]
  p7["7. Registrar validaciones<br/>brdx validate · bitácora de la sección 4"]
  p1 --> p2 --> g1
  g1 -->|sí| p3
  g1 -->|no| n1
  n1 -->|continúa| p3
  p3 --> p4 --> p5 --> g2
  g2 -->|"sí: completo"| p6
  g2 -->|no| n2
  n2 -->|continúa| p6
  p6 --> p7
  p7 -->|regenera| p6
  classDef ia fill:#efe7ff,stroke:#7a5af8
```

Si una compuerta no se cumple, la corrida sigue: usa el perímetro propuesto o deja los pendientes marcados, y el BRD sale como borrador. Cuando el equipo confirma el perímetro o resuelve los pendientes, el sistema reprocesa solo lo afectado y el BRD pasa a completo. El paso 1 corre una vez por commit sobre todo el repositorio; los pasos 2 a 7 corren por funcionalidad y reutilizan lo ya analizado para otras, y `brdx run` los encadena.

| Paso | Salida principal |
| --- | --- |
| 1. Sincronizar e indexar | Inventario, grafo de dependencias entre todos los aplicativos, catálogos perfilados, lenguajes y codificación detectados, vínculos de despacho con su confianza, familias de variantes e informe de salud del parseo |
| 2. Proponer el perímetro | `scope.yaml` con candidatos y evidencia, o los puntos de entrada acordados si la funcionalidad viene del catálogo confirmado; al confirmarse, el manifiesto del perímetro |
| 3. Analizar el perímetro | Representación intermedia e inventarios de decisiones, efectos y orígenes de valores |
| 4. Extraer e interpretar | Reglas, jerarquía, casos de uso, escenarios, matrices y narrativas |
| 5. Verificar y medir cobertura | Informe de cobertura con cada pendiente y su acción, estado de las compuertas y cola de revisión |
| 6. Generar el BRD | BRD .docx, completo o borrador según las compuertas, anexos y fuentes de los diagramas |
| 7. Registrar validaciones | Bitácora de la sección 4 y nueva versión del BRD |

## Seguimiento de corridas

El componente de seguimiento registra todo lo que pasa desde que se lanza `brdx run` con un aplicativo y una funcionalidad hasta que sale el BRD final, y también las corridas de descubrimiento. Responde tres preguntas: qué está pasando ahora, qué pasó en cada paso y de dónde sale cada parte del BRD. La trazabilidad, más abajo, une cada regla con el código; el seguimiento une cada resultado con la corrida, el paso y la llamada al modelo que lo produjeron.

### Qué registra

| Nivel | Qué se registra |
| --- | --- |
| Corrida | Identificador, aplicativo y funcionalidad, operador, versión de la aplicación y digest de cada imagen, commit, perfil de modelos, huella de la configuración y de los prompts, inicio, fin y estado |
| Paso | Inicio, fin y duración de cada uno de los siete pasos, cantidades de entrada y salida, y resultado de las compuertas |
| Tarea | Cada unidad de trabajo de la cola, como parsear un programa, interpretar una regla o dibujar un diagrama: servicio que la ejecutó, duración, reintentos y errores |
| Llamada a modelo | Perfil, gateway, alias y modelo, versión del prompt, paquete de evidencia, prompt y respuesta, tokens, latencia, reintentos, uso de la caché y resultado de las validaciones de esquema, idioma y verificador |
| Artefacto | Cada archivo producido, del manifiesto del perímetro al BRD, con su hash y el paso que lo generó |
| Intervención humana | Confirmación del perímetro, paquetes de revisión exportados e importados, decisiones de los funcionales expertos y validaciones registradas |

### Cómo funciona

- **Un solo modelo de eventos:** cada nivel es un tramo (span) con su identificador y el de su padre, de la corrida a la llamada al modelo, con identificadores de traza y tramo como los de OpenTelemetry. Los eventos solo se agregan y se escriben en la misma transacción que el resultado que registran, así que no hay resultado sin registro.
- **Sin servicios nuevos:** es un módulo de la imagen `brdx-py` que usan la CLI y los workers, con sus tablas en PostgreSQL. Los servicios parser y render devuelven tiempos y errores en cada respuesta, y el worker que los llamó los registra. No suma imágenes que escanear, y los mismos eventos salen como JSON en los logs de cada contenedor.
- **En vivo:** `brdx status` muestra el avance por paso, las tareas pendientes, los errores, el tiempo estimado y el consumo de tokens. `brdx track --follow` muestra los eventos a medida que ocurren, en la misma sesión SSH.
- **Después:** `brdx track` muestra la línea de tiempo de una corrida, y con `--regla` reconstruye la historia de una regla: programas y líneas, llamadas al modelo, revisiones y versiones del BRD donde aparece. `brdx diff` suma a la comparación de reglas lo que cambió en el proceso: versiones, configuración, prompts, modelos, tiempos y métricas.
- **Informe de corrida:** `brdx track export` genera un xlsx y un JSON con la línea de tiempo, las compuertas, las métricas, el consumo de modelos y el origen de cada artefacto. Viaja en el paquete de entrega y no necesita llevar código.
- **Vínculo con el BRD:** el control de versiones (1.1) registra la corrida que generó cada versión, así que desde el documento se llega a todo su proceso.
- **Retención:** el resumen de cada corrida se conserva siempre, y el detalle, el tiempo que fije la configuración. Los prompts y las respuestas con código nunca salen del servidor.

Ejemplo ilustrativo de `brdx track` sobre el repositorio sintético:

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

No se agrega una plataforma de observabilidad aparte. [Langfuse](https://langfuse.com/docs/self-hosting) autoalojado, por ejemplo, pide servicios web y worker, PostgreSQL, ClickHouse, Redis o Valkey y almacenamiento S3: más imágenes que pasar por Trivy y una interfaz web que por SSH no se usa. El banco confirmó que el seguimiento no se envía a ninguna herramienta suya: todo queda en el servidor.

## Delimitación de la funcionalidad

El perímetro se fija en dos pasos: el sistema propone puntos de entrada con evidencia y los funcionales expertos los confirman. Desde ahí, el grafo calcula todo el código alcanzado, en el aplicativo de partida o en cualquier otro, y lo congela en un manifiesto.

### Puntos de entrada candidatos

`brdx scope propose --app BG --caso "alta de cuentas"` combina señales independientes y ordena los candidatos por puntaje.

| Señal | Dónde se busca | Ejemplo de evidencia |
| --- | --- | --- |
| Léxica | Nombres, comentarios, literales, párrafos, textos de pantallas BMS y catálogos | Pantalla titulada "ALTA DE CUENTA" |
| Catálogos | Catálogos de 00\_catalog, perfilados al indexar | En el sintético, la operación BG01 "Alta de cuenta" de preformatos.xlsx, con su servicio BG2C0010 |
| Despacho | Capas de despacho: definiciones CICS si llegan, comentarios que declaran transacciones y la rama del programa que atiende cada una | BG01 → BG1C0000 → WHEN OP-BG01 → LINK BG2C0010 |
| De datos | Programas que insertan en las tablas maestras de la entidad | INSERT sobre la tabla de cuentas |
| Estructural | Programas raíz online y pasos batch | Programa que recibe un mapa o una COMMAREA y no es llamado por otro, como BG1C0510 en el alta ampliada |

La búsqueda léxica usa un diccionario de sinónimos funcionales y técnicos, por ejemplo alta, apertura y creación, o cuenta, CTA y caja de ahorro. El modelo puede explicar por qué un candidato es relevante, pero no decide: el orden sale de las señales. La comparación ignora acentos, mayúsculas y plurales, así que "alta de cuentas" encuentra la operación "Alta de cuenta".

Los catálogos se perfilan al indexar, sin suponer su contenido: cada columna se compara con el inventario del código para reconocer códigos de transacción, programas, copybooks, campos de la COMMAREA o códigos de error. El informe de indexación dice qué es cada catálogo, con qué evidencia y para qué se usa; así se determina el contenido real de formatos.xlsx y preformatos.xlsx. La carpeta BA(1) se compara con BA por contenido y por prefijos de miembros para saber si es un duplicado, una variante o un aplicativo distinto.

El resultado es `scope.yaml`, con cada candidato, su puntaje, su evidencia y su tipo propuesto: online, batch o rutina. El equipo marca los puntos de entrada y las exclusiones, y ejecuta `brdx scope confirm`.

Si la corrida sigue sin esa confirmación, usa los candidatos de mayor puntaje, marca el perímetro como no confirmado y el BRD sale como borrador.

Cuando la funcionalidad viene del catálogo confirmado en el descubrimiento, `--caso` recibe su ID, por ejemplo FUN-BG-001, y la propuesta parte de los puntos de entrada y las exclusiones que acordaron los analistas; las señales solo completan lo que falte.

### Expansión desde los puntos de entrada

Desde los puntos confirmados, el grafo sigue estos vínculos, crucen o no a otro aplicativo:

- Llamadas estáticas (`CALL 'PGM'`) y dinámicas (`CALL WS-PGM`), estas últimas resueltas por capas, como se explica más abajo.
- Transferencias CICS (LINK, XCTL, START, RETURN TRANSID) y la navegación entre mapas.
- El programa de entrada, recortado a la rama que atiende la transacción de la funcionalidad y a su procesamiento común: lectura de pantalla, auditoría y SYNCPOINT o ROLLBACK.
- Copybooks incluidos, con REPLACING aplicado.
- Tablas DB2 y archivos leídos o escritos, con su operación (lectura, alta, modificación o baja) y las claves foráneas del DDL cuando existe; los archivos VSAM se describen desde el FD, el copybook y el DD del JCL.
- Pasos JCL, PROCs y archivos de intercambio, para la parte batch, con el orden que dé la planificación disponible.

La resolución de transacciones online depende de cómo Altamira despacha cada transacción a su programa, algo que el banco no pudo confirmar. El sintético v2 trae los dos casos: sus entradas originales tienen definiciones CICS y un EVALUATE sobre EIBTRNID, y las nuevas, como BG1C0510, no tienen transacción definida y reciben la COMMAREA desde fuera del repositorio. En el real se resuelve por capas.

### Despacho y llamadas dinámicas

Ninguna fuente resuelve sola el despacho del repositorio real, así que cada vínculo entre transacción, operación y programa se arma con la mejor evidencia disponible y guarda su confianza:

| Capa | Qué aporta | Confianza |
| --- | --- | --- |
| Definiciones CICS (CSD o RDO), si el banco las entrega | Programa que atiende cada transacción | Oficial |
| Despacho en el código: EVALUATE o tablas en memoria sobre EIBTRNID, códigos de operación o constantes | Rama y programa que atiende cada transacción u operación | Alta: evidencia directa en el código |
| Comentarios de los programas que declaran sus transacciones | Transacciones asociadas a cada programa | Media: el comentario puede estar desactualizado y se contrasta con el código |
| Literales de RETURN TRANSID, START, XCTL y SEND o RECEIVE MAP, y catálogos de 00\_catalog | Navegación entre transacciones y vínculo con pantallas y operaciones | Media |
| Convención de nombres | Tipo esperado del programa | Solo apoyo |
| Mapeos en `config/resoluciones.yaml`, cada uno con su justificación | Lo que ninguna capa resuelve | La que declara quien lo carga, que queda registrado |

Una llamada dinámica, con el nombre del programa en una variable, se resuelve por propagación de constantes dentro del programa y a través de la COMMAREA; así se resuelven las 881 del sintético v2, que cargan el nombre con un literal justo antes de llamar. Si el nombre sale de una tabla en memoria, de una tabla DB2 o de una tabla corporativa, la aplicación lista los valores candidatos que encuentra en el código y los programas del repositorio que siguen ese patrón. Si no queda un único destino, el perímetro incluye a todos los candidatos marcados como no confirmados, una sobreaproximación declarada, y la llamada queda pendiente con sus candidatos. El equipo confirma el destino en `config/resoluciones.yaml` y `brdx run --solo-pendientes` reprocesa.

Si Altamira tiene un despachador central o tablas de despacho, el índice los delata: un programa con muchos llamadores y muchas llamadas dinámicas salientes, o una tabla cuyos valores coinciden con nombres de programa. El informe de indexación los señala para documentar su lógica de despacho una sola vez, en configuración, y tratarlos como frontera de arquitectura.

### Política de frontera

La frontera no la marca el aplicativo, sino la funcionalidad: se analiza todo lo que decide el resultado de la funcionalidad, esté donde esté, y solo se corta lo que se demuestra técnico. Sin esa regla, el perímetro crecería a través de las rutinas compartidas hasta abarcar medio repositorio.

| Caso | Tratamiento |
| --- | --- |
| Programa de otro aplicativo que valida, restringe, contabiliza o controla, como facultades, clientes o restricciones | Análisis completo, igual que en el aplicativo de partida. Sus reglas entran al BRD con el aplicativo donde viven, y la llamada se documenta como interacción (2.9) |
| Rutina técnica común (fechas, conversión, log) o rutina de arquitectura para errores, cancelaciones y auditoría | Caja negra solo si su inventario de decisiones demuestra que no decide nada funcional; se documentan su contrato de entrada y salida y su efecto visible, como el rechazo con un mensaje, la cancelación o el registro de auditoría |
| Rutina común con lógica de negocio, como un dígito verificador | Entra al perímetro con su motivo |
| Rutina del sistema TC (Tablas Corporativas) | Consulta de parámetros: se documentan la tabla corporativa y la clave, y el valor se resuelve solo si el banco entregó el catálogo o los valores; si no, la regla dice qué parámetro decide y el valor queda en la lista de pedidos |
| Rama de un programa compartido que el contexto de la funcionalidad hace imposible | Se documenta como no aplicable a esta funcionalidad, con la prueba del solucionador |
| Programa que lee o completa lo que escribe la funcionalidad, por ejemplo un batch posterior | Candidato por flujo de datos: el equipo confirma si forma parte de la funcionalidad; si no, se lista como impacto en otros sistemas |
| Llamada dinámica sin resolver | Los candidatos entran al perímetro como no confirmados; el BRD sale como borrador y el informe de cobertura muestra dónde se arma el nombre, los candidatos y el mapeo que falta en configuración |
| Programa en un lenguaje no soportado, como PL/I, Assembler, Easytrieve o REXX, si aparecen | Frontera no analizable: se documentan la llamada y su interfaz, y queda un pendiente de lenguaje no soportado |

Una rutina se declara técnica por evidencia: ninguna de sus decisiones cambia un resultado funcional y el equipo lo confirma. Cuántos aplicativos la llaman o su convención de nombre solo sirven para proponerla. Cada decisión de frontera queda registrada.

El análisis profundo se guarda por programa y commit. Un programa compartido, como la validación de facultades de AC, se analiza una sola vez y lo reutilizan todas las funcionalidades que lo llaman; en cada caso cambia solo el contexto con que se evalúan sus condiciones. Lo mismo vale entre funcionalidades, como espera el banco: el índice, el análisis por programa, la caché de IA y las reglas ya revisadas, con su ID y su revisión, se reutilizan en las siguientes.

### Manifiesto del perímetro

`brdx scope confirm` congela el manifiesto: cada programa, copybook, rutina, mapa, tabla y JCL, agrupado por aplicativo, con su motivo de inclusión y el camino desde el punto de entrada. Esa lista es el alcance taxativo de la sección 1.3 del BRD, y las cajas negras con su motivo alimentan las exclusiones.

## Extracción de reglas de negocio

Las reglas se derivan de las decisiones del código, no de resúmenes. El sistema enumera cada decisión del perímetro, calcula qué condiciones llevan a cada efecto y solo después pide al modelo que lo exprese en lenguaje funcional.

### Representación intermedia

El analizador convierte cada programa en una representación intermedia propia, independiente del parser elegido:

- **Estructura:** divisiones, secciones, párrafos y su orden de ejecución (PERFORM, PERFORM THRU, GO TO y ALTER), también en el código antiguo con uso intensivo de GO TO.
- **Flujo de control:** bloques básicos y bifurcaciones de IF, EVALUATE, SEARCH, AT END, INVALID KEY, ON SIZE ERROR y respuestas CICS.
- **Diccionario de datos:** niveles, PIC, REDEFINES, OCCURS, constantes y condiciones de nivel 88, tomados de copybooks, DCLGEN y DDL cuando existe.
- **Flujo de datos:** qué sentencia define cada campo y cuál lo usa (MOVE, COMPUTE, INITIALIZE, USING, COMMAREA), también entre programas y entre aplicativos. Modela el guardado y la restauración de la COMMAREA, que define qué devuelve de verdad cada llamada.
- **SQL embebido:** tablas, operación, columnas y predicados de cada sentencia. Un WHERE que filtra una lectura o condiciona una escritura es una decisión, y el SQLCODE que produce se enlaza con el código de error que emite el programa.
- **Archivos:** SELECT y FD, lecturas y escrituras con su clave, y EXEC CICS READ, WRITE, REWRITE o DELETE sobre archivos VSAM. Un INVALID KEY o un estado de archivo que cambia el resultado es una decisión, igual que un SQLCODE.
- **Huecos de parseo:** una construcción que el parser no reconoce se aísla y se registra con su ubicación, sin perder el resto del programa, y cuenta en la métrica de parseo. El flujo de datos trata el hueco como desconocido: los campos que toca quedan sin origen y las reglas que dependen de ellos van a revisión. Si un programa falla entero, un escáner léxico tolerante extrae al menos COPY, CALL, LINK y EXEC SQL, para que el grafo no pierda dependencias, y sus decisiones quedan pendientes. Los archivos que no se pueden decodificar y los programas en lenguajes no soportados se inventarían y quedan como pendientes con su categoría.

### Decisiones, efectos y condiciones

El sistema mantiene dos inventarios. Una **decisión** es cada punto condicional: cada `IF`, cada `WHEN`, cada condición de bucle o de nivel 88, cada predicado SQL que condiciona un resultado y cada control de excepción. Un **efecto** es cada resultado observable: un código de mensaje emitido, una escritura en DB2 o en archivo, un campo de salida, una llamada a otro aplicativo, un código de retorno o un ABEND.

Para cada efecto se calculan sus condiciones de alcance: lo que debe cumplirse en el camino desde el punto de entrada, aun cruzando programas y aplicativos por sus parámetros. Así se construye cada regla, como en este ejemplo ilustrativo:

| Paso | Ejemplo ilustrativo |
| --- | --- |
| Código | `IF CLI-EDAD < 18 AND NOT CTA-CAJA-AHORRO MOVE 'BG0457' TO W-COD-ERROR` |
| Condición normalizada | edad del titular < 18 y tipo de cuenta ≠ caja de ahorro → mensaje BG0457 |
| Origen de los valores | 18: fijo en el código · caja de ahorro: fijo (nivel 88) · edad: calculada desde la tabla de clientes |
| Regla funcional | RN-BG-012-EdadMinimaTitular: un menor de 18 años solo puede ser titular de una caja de ahorro; otro tipo de cuenta se rechaza con el mensaje BG0457 |

El cálculo lleva el contexto del llamador a cada programa compartido. En el sintético, la validación de AL rechaza importes mayores a 1.000.000, pero el alta de cuenta exige importe cero antes de llamarla: el solucionador demuestra que esa rama es imposible en el alta, y la regla se registra como no aplicable a esta funcionalidad en lugar de generar un escenario que no puede ocurrir.

Las reglas que viven en SQL siguen el mismo camino. En el sintético, el KYC vigente no está en un IF sino en el WHERE de AI2C1010 (`KYC_UNTIL >= CURRENT DATE`): si no hay fila, el SQLCODE 100 se traduce en el mensaje AI0001, "Cliente no habilitado o KYC no vigente". La regla resultante dice que el titular debe estar activo y con KYC vigente al día de la apertura.

Sin DDL completo, las restricciones de DB2 no se ven. Cuando un programa trata un SQLCODE de violación, como -803 por clave duplicada o -530 por clave foránea, la aplicación registra la restricción como inferida, con ese manejo como evidencia, y la regla que la usa lo aclara.

### Origen de cada valor

El flujo de datos clasifica cada valor que interviene en una condición. La plantilla exige esta distinción en los diagramas de decisión (2.3).

- **Fijo en el código:** literal, constante o valor de nivel 88; por ejemplo, el umbral AML de 1.000.000 en AL7C0010 del sintético.
- **Parametrizable:** leído de una tabla o archivo de parámetros, con su tabla y columna; por ejemplo, el sobregiro de una cuenta nueva sale de AS\_PRODUCT.OD\_LIMIT según producto y moneda. Si la lectura pasa por una rutina del sistema TC, se registran la tabla corporativa y la clave; en el alta ampliada del sintético, las tablas 0563 y 0219 deciden si la operación está habilitada y si el producto es elegible. El valor vigente aparece cuando el banco lo entrega, a pedido y con su fecha; la aplicación arma la lista exacta de valores que hacen falta.
- **Dato de entrada:** recibido de la pantalla, del formato o de la COMMAREA.
- **Calculado:** derivado de otros valores, con su fórmula documentada.

### Clasificación de cada decisión

| Clase | Criterio | Destino |
| --- | --- | --- |
| Negocio | Cambia el resultado funcional: aceptar, rechazar, calcular, derivar o cambiar un estado | Regla RN del BRD |
| Técnica | Controla SQLCODE, respuestas CICS, estado de archivos, índices o buffers | Fuera del cuerpo; alimenta el comportamiento en falla (sección 3) |
| Inalcanzable | No hay camino factible desde los puntos de entrada, por estructura o por las condiciones del llamador | Hallazgo en información adicional (sección 5); si está en un programa compartido, nota de no aplicable al caso |
| Pendiente | No se pudo clasificar con confianza | Revisión del equipo; mientras tanto, el BRD sale como borrador |

Patrones deterministas clasifican primero las decisiones técnicas evidentes. El modelo clasifica el resto con evidencia y un nivel de confianza, y lo dudoso pasa a pendiente.

### Interpretación funcional con IA

Para cada decisión de negocio se arma un paquete de evidencia acotado: la condición normalizada, el fragmento de código con líneas, la definición de los campos con sus comentarios, el efecto con el texto de `error_list.xlsx` y el glosario acumulado. El tamaño del paquete se ajusta a la ventana del modelo disponible; la unidad de trabajo es una decisión, no un programa.

El modelo devuelve JSON validado contra un esquema: nombre, enunciado en español, tipo de regla, entradas, resultado, valores con su origen, términos de glosario y las líneas en las que se apoya. Esas líneas deben pertenecer al paquete; si la respuesta no valida, se reintenta con el error y, si vuelve a fallar, va a revisión.

### Consolidación y jerarquía

La misma regla implementada en varios programas, por ejemplo online y batch, se fusiona y conserva todas sus anclas. La jerarquía de tres niveles (2.5) sale del flujo: el nivel 1 es el proceso, el nivel 2 agrupa reglas por etapa y el nivel 3 son las reglas. Las reglas de otros aplicativos se ubican en la etapa que las invoca, por ejemplo validar al cliente, y conservan el aplicativo donde viven. El modelo propone los nombres de etapa y el equipo los confirma.

### Artefactos derivados

A partir de la representación y las reglas, el sistema deriva sin texto libre:

- **Casos de uso:** el flujo básico es el camino feliz por etapas; los alternos y las excepciones son los caminos que terminan en rechazo o error.
- **Escenarios:** uno por clase de camino, con valores concretos de entrada calculados por un solucionador de restricciones (Z3).
- **Diagramas de decisión:** tablas DMN y árboles desde la estructura de condiciones, con diagrama maestro y subdiagramas cuando crecen.
- **Secuencia e interacciones:** orden de llamadas entre capacidades, aplicativos, tablas y archivos.
- **Mensajes, datos, roles y controles:** desde los efectos, el flujo de datos y las decisiones sobre perfil, sucursal o nivel de autorización.

Las narrativas de las secciones 2.1 y 2.2 las redacta el modelo sobre estos artefactos y deben citar los IDs de las reglas que describen.

## Cobertura y calidad

La cobertura se mide contra el inventario del propio perímetro, no contra una lista esperada. El BRD se genera siempre, pero solo se declara completo cuando cada decisión y cada efecto tiene destino.

### Métricas y compuertas

`brdx verify` calcula estas métricas. Si alguna compuerta no se cumple, `brdx build` genera igual el BRD, como borrador y con los pendientes marcados; cuando todas se cumplen, el BRD pasa a completo. Se pide cobertura alta, y estos umbrales la convierten en compuertas verificables; se confirman en el piloto.

| Métrica | Qué mide | Compuerta |
| --- | --- | --- |
| Parseo | Archivos del perímetro analizados sin errores | 100 %; los que fallen se corrigen o se analizan a mano y quedan listados |
| Llamadas resueltas | Llamadas estáticas, dinámicas y CICS con destino conocido por el código, por una fuente o por un mapeo justificado en configuración | 100 % |
| Dependencias externas | Programas de otros aplicativos alcanzados por la funcionalidad, con análisis completo o frontera justificada | 100 % |
| Decisiones clasificadas | Decisiones con clase negocio, técnica o inalcanzable | 100 % |
| Decisiones con regla | Decisiones de negocio vinculadas al menos a una RN | 100 % |
| Efectos explicados | Mensajes, escrituras y salidas cubiertos por una regla o un flujo | 100 % |
| Ramas con escenario | Resultados factibles de cada decisión de negocio ejercitados por al menos un ESC | 100 % |
| Mensajes documentados | Códigos emitidos en el perímetro presentes en 2.11 con su causa funcional | 100 % |
| Anclas válidas | Elementos del BRD con commit, archivo y líneas verificados | 100 % |
| Glosario | Términos técnicos del BRD definidos en 2.17 | 100 % |
| Precisión | Reglas correctas en la muestra revisada por los funcionales expertos | A acordar; propuesta: 95 % o más |

Un elemento solo puede quedar fuera con un motivo explícito. Ese motivo aparece en las exclusiones del BRD.

### Controles de calidad

1. **Anclas:** se comprueba que las líneas citadas existen en el commit y contienen los campos y valores que menciona la regla.
2. **Fidelidad:** una pasada independiente, con otro prompt y, si el banco lo ofrece, un modelo de otra familia, contrasta el enunciado funcional con la evidencia. Las discrepancias van a revisión.
3. **Contraste simbólico:** los campos estructurados de la regla (entradas, operadores, valores) se comparan con la condición normalizada. Un valor u operador distinto es una discrepancia, aunque la redacción parezca correcta.
4. **Consistencia:** reglas con las mismas entradas y resultados distintos se marcan como contradicción; las equivalentes se fusionan.
5. **Estilo funcional:** un verificador comprueba que el cuerpo del BRD no use nombres COBOL fuera de las referencias al glosario, y que todo el texto esté en español, porque los modelos del banco pueden cambiar de idioma.

### Medición de la calidad

- **Banco de pruebas sintético:** cada versión de la aplicación corre sobre el repositorio sintético v2 y se compara con la verdad de base de BG: el perímetro contra el cierre transitivo de cada caso, las reglas contra las 731 evidencias por programa y línea (239 de los casos originales y 492 de los nuevos), el grafo contra las 6.634 aristas del núcleo, y el índice contra el volumen completo de 60 millones de líneas, con su tiempo y sus recursos. Una caída de cobertura, de precisión o de rendimiento impide publicar la versión. El banco de pruebas viaja con cada versión y se repite en el servidor del banco con sus modelos.
- **Descubrimiento:** el barrido de BG del sintético se mide contra sus 29 operaciones, 6 procesos batch y 13 casos nuevos, sin que las variantes de carga aparezcan como funcionalidades, y el contraste contra catálogos simulados con alteraciones conocidas.
- **Muestra estratificada:** los funcionales expertos de cada aplicativo revisan todas las reglas de baja confianza de su aplicativo y una muestra aleatoria del resto. La precisión medida se informa en cada entrega.
- **Conjunto de referencia del piloto:** en las sesiones con negocio sobre alta de cuentas se listan las reglas que el área conoce. Esa lista mide cuántas encontró el sistema en el código real y sirve para ajustar sinónimos, patrones y prompts por configuración.
- **Informe de cobertura:** cada corrida lo publica, aun con fallas, con las métricas, los pendientes y las excepciones; viaja como anexo del BRD y su contenido se detalla a continuación.

### Informe de cobertura y ciclo de mejora

Cada corrida termina con un informe de cobertura, aunque haya fallas. Su objetivo es que el equipo corrija en desarrollo, publique una versión y vuelva a ejecutar para subir la cobertura. Cada pendiente trae:

| Campo | Contenido |
| --- | --- |
| Identificación | ID estable del pendiente, corrida, commit, aplicativo, programa y líneas |
| Causa | Categoría y causa técnica: mensaje del parser y regla de la gramática, excepción o respuesta del modelo |
| Evidencia | Fragmento de código con su contexto y los copybooks que intervienen |
| Impacto | Decisiones, reglas y secciones del BRD afectadas, y cuánto sube la cobertura si se resuelve |
| Acción | Qué hay que hacer y quién lo hace: desarrollo, configuración en el banco, información del banco o revisión funcional |
| Reproducción | Comando, versiones de la aplicación, del parser y de la configuración, y un caso de prueba anonimizado cuando corresponde |
| Historial | Corrida en que apareció, intentos y estado |

| Categoría | Ejemplo | Quién lo resuelve |
| --- | --- | --- |
| Parseo | Construcción del dialecto que el parser no reconoce, incluidas las diferencias entre COBOL 4.2 y 6.x | Desarrollo: regla de preprocesamiento o ajuste del parser |
| Referencia sin resolver | Copybook ausente, llamada dinámica, transacción sin programa o PROC que no está en el repositorio | Configuración: mapeo con su justificación |
| Fuente faltante | DDL, definición CICS, planificación batch o valor de una tabla corporativa | Fuente complementaria a pedido; si no llega, límite aceptado |
| Lenguaje no soportado | Programa en PL/I, Assembler, Easytrieve o REXX dentro del perímetro | Desarrollo, si su peso lo justifica; mientras tanto, frontera documentada |
| Codificación | Archivo que no se pudo decodificar | Configuración: página de códigos |
| Clasificación dudosa | Decisión sin clase con confianza suficiente | Revisión funcional |
| Falla de IA | JSON inválido, otro idioma o desacuerdo del verificador | Configuración: prompts, alias, tamaño de paquete o modo de salida |
| Falla externa | Gateway caído, cuota agotada o tiempo agotado | Reintentos en la corrida y, si persiste, en la siguiente |
| Error interno | Excepción de la propia aplicación | Desarrollo: corrección y versión nueva |

Un pendiente que no se puede resolver, porque la fuente no existe o no se va a entregar, se cierra como límite aceptado: el equipo lo justifica, el funcional experto lo aprueba y el BRD lo declara en sus exclusiones y en la sección 5. Así un BRD puede quedar completo sin ocultar lo que no se pudo ver.

Está confirmado que los diagnósticos y los fragmentos de código pueden salir del servidor, así que el paquete de mejora lleva el fragmento real de cada pendiente con su contexto: es lo que permite diagnosticar rápido. Para no guardar código del banco en el repositorio de la aplicación, el caso de regresión es una reproducción anonimizada: un fragmento mínimo con la misma estructura sintáctica, pero con nombres y literales neutros, que la aplicación genera y verifica en el servidor antes de exportarlo. En PwC, los fragmentos reales se guardan fuera de ese repositorio y se borran al cerrar el pendiente. Si el banco restringe la salida de código, una opción genera el paquete sin fragmentos.

El ciclo de mejora tiene cuatro pasos:

1. La corrida en el banco termina y genera el informe y el paquete de mejora.
2. El líder técnico lo revisa y lo lleva a PwC por el mismo camino que el BRD.
3. En desarrollo se diagnostica con el fragmento real, la reproducción anonimizada entra al banco de pruebas como caso de regresión y se publica una versión nueva por SFTP, con Trivy.
4. En el banco, `brdx run --solo-pendientes` reprocesa solo lo afectado, y el informe compara la cobertura con la corrida anterior.

Lo que se resuelve por configuración, como sinónimos, convenciones, mapeos de despacho y de llamadas dinámicas, página de códigos o prompts, se corrige directamente en el banco, sin versión nueva.

## Trazabilidad y evidencias

Cada elemento del BRD extraído del código guarda su cadena completa de evidencia, desde el ID funcional hasta el commit, el archivo y las líneas que lo originan.

### IDs estables con la nomenclatura de la plantilla

Los IDs siguen el formato `[PREFIJO]-[SISTEMA]-[Número]-[Descripción]`, por ejemplo `RN-BG-012-EdadMinimaTitular` o `CU-BG-001-AltaCuenta`. Un registro asigna cada número a partir de una huella del elemento: condición normalizada, efecto y anclas. Una nueva corrida conserva los IDs; una regla nueva recibe un número nuevo y una regla eliminada se retira sin reutilizar su número.

El sistema del ID es el aplicativo donde vive el elemento, según lo acordado: la regla que exige KYC vigente es RN-AI-…, aunque aparezca en el BRD de BG, y conserva ese ID en todos los BRD que la usan. El registro de IDs es único para todo el repositorio. El código de cada aplicativo sale de un catálogo configurable, porque no siempre coincide con la carpeta: en el sintético, BA(1) usa el prefijo B1 y BT(1) el prefijo BT. Los módulos de una aplicación madre conservan su propio código: en el sintético v2, BG(1) agrupa los módulos BL, BO, BP, BQ, BX, PQ e YY, y una regla que vive en PQ2C0010 es RN-PQ-…, aunque el BRD sea de BG. Según el banco, las dos primeras posiciones del nombre de cada programa identifican su sistema o módulo, y el catálogo de aplicativos y módulos de ICBC aporta sus nombres oficiales.

### Registro de evidencia

| Campo | Contenido |
| --- | --- |
| Origen | Commit, aplicativo, ruta, programa, párrafo y rango de líneas; o la fuente complementaria, con su tipo, archivo, fecha y huella, cuando el dato no sale del código |
| Lógica | Condición normalizada, efecto y valores con su origen |
| Método | Determinista o IA; alias y versión del modelo, versión del prompt, huella del paquete de evidencia, y la corrida y la llamada que lo produjeron |
| Revisión | Decisión del equipo, autor, fecha y comentario |
| Validación | Eventos de validación con negocio que cubren el elemento |

### Cadenas que exige la plantilla

- Regla, programa o rutina, diagrama de decisión, caso de uso y escenario (2.12).
- Regla y mensaje (2.11), regla y atribución por rol (2.15), y regla y control de riesgo (sección 3).
- Todos los vínculos se recorren en ambos sentidos: de un programa a sus reglas y de una regla a sus programas.

### Cómo se ve en el entregable

- El cuerpo del BRD queda en lenguaje funcional, y la matriz 2.12 indica el aplicativo y el programa o la rutina de cada regla.
- Un anexo Excel lleva las anclas completas (ruta, líneas y commit) para auditoría técnica.
- `brdx diff` compara dos corridas o dos commits y lista reglas nuevas, modificadas y retiradas, con las secciones del BRD afectadas. Ese resultado alimenta el control de versiones (1.1).
- Cada llamada al modelo (prompt, respuesta, modelo y tokens) queda en el seguimiento de corridas, dentro del servidor, para auditoría.

## Mapeo a la plantilla BRD

De las 25 secciones de la plantilla, 11 salen del análisis sin redacción libre, 11 las redacta la IA sobre evidencia anclada con revisión obligatoria y 3 requieren datos que el código no contiene.

| Sección BRD | Fuente | Cómo se obtiene | Automatización |
| --- | --- | --- | --- |
| 1.1 Control de versiones | Registro de corridas y entregas | Versión, fecha ISO, línea base analizada (repositorio, commit y fecha de extracción) y resumen de cambios desde `brdx diff` | Automática |
| 1.2 Resumen ejecutivo | Reglas, flujos e interacciones extraídos | Problema, solución y valor redactados sobre el modelo del BRD | Asistida por IA |
| 1.3 Alcance y exclusiones | Manifiesto del perímetro | Lista taxativa, agrupada por aplicativo, de programas, copybooks, rutinas, mapas, tablas y JCL; exclusiones y límites aceptados con su motivo | Automática |
| 1.4 Stakeholders y roles | Configuración del proyecto | Datos cargados por el equipo | Manual |
| 1.5 Nomenclatura | Registro de IDs | IDs con el formato de la plantilla, estables entre corridas | Automática |
| 2.1 Introducción funcional | Puntos de entrada y grafo entre aplicativos | Disparador y resultado desde los puntos de entrada; mapa C4 nivel 1 desde las interacciones | Asistida por IA |
| 2.2 Descripción del proceso | Etapas del flujo y reglas | Narrativa por etapas que cita cada RN; BPMN y swimlane generados del modelo de proceso | Asistida por IA |
| 2.3 Diagrama de decisiones | Condiciones y origen de valores | Tablas DMN y árboles con todos los caminos, valores fijos y parametrizables diferenciados, y diccionario de reglas | Automática con revisión |
| 2.4 Escenarios de negocio | Caminos de decisión | Un escenario por clase de camino, con valores concretos calculados por el solucionador | Automática con revisión |
| 2.5 Jerarquía funcional | Reglas agrupadas por etapa | Tres niveles; nombres de etapa propuestos por IA y confirmados | Asistida por IA |
| 2.6 Casos de uso | Caminos feliz, alternos y de error | Tabla de casos de uso y diagrama UML con include y extend | Asistida por IA |
| 2.7 Diagramas de secuencia | Orden de llamadas e interacciones | Programas agrupados en capacidades; diagrama UML generado | Automática con revisión |
| 2.8 Acciones funcionales | Transacciones, formatos y jobs | Catálogo con entrada, salida, pre y poscondiciones y tipo de impacto | Automática con revisión |
| 2.9 Mapa de interacciones | Llamadas entre aplicativos, archivos de JCL, tablas compartidas y colas | Interfaces con origen, destino y método de comunicación; los nombres de aplicativos y módulos salen del catálogo de ICBC, y los sistemas externos se nombran con lo que muestra el código | Asistida por IA |
| 2.10 Datos de entrada y salida | Pantallas, formatos, DCLGEN y flujo de datos | Campo técnico, definición funcional y transformación por proceso | Automática con revisión |
| 2.11 Mensajería y tramas | `error_list.xlsx` y puntos de emisión | Código, texto, causa funcional, severidad y programa que lo emite | Automática con revisión |
| 2.12 Trazabilidad integral | Registro de evidencia | Matriz de regla, programa, diagrama, caso de uso y escenario | Automática |
| 2.13 Story map | Navegación entre pantallas BMS | Recorrido por pantallas y teclas; sin interacción de usuario, se justifica la omisión | Asistida por IA |
| 2.14 Atributos de calidad | JCL, reinicio, frecuencia de commit, cifrado | El código aporta controles; el orden batch sale de Control-M cuando se extraiga o, como referencia, de las cadenas de Jobtrack; tiempos y ventanas salen de operación o de reuniones | Manual |
| 2.15 Roles y atribuciones | Decisiones sobre perfil, sucursal y nivel de autorización | Reglas de control por perfil de negocio | Asistida por IA |
| 2.16 Seguridad y compliance | Rutinas de seguridad, cifrado, auditoría y log | Llamadas y escrituras de auditoría descritas en lenguaje funcional | Asistida por IA |
| 2.17 Glosario funcional | Copybooks, DCLGEN, BMS y catálogos | Mnemónico, definición funcional y contexto en Altamira | Asistida por IA |
| 3 Controles de riesgo | Autorizaciones, validaciones, auditoría y manejo de fallas (`ROLLBACK`, `SYNCPOINT`, ABEND) | Un registro por regla de nivel 3 | Asistida por IA |
| 4 Bitácora de validación | Sesiones con negocio | `brdx validate` registra fecha, interlocutor, artefacto, tipo y resultado | Manual |
| 5 Información adicional | Hallazgos del análisis | Código inalcanzable, duplicados e inconsistencias | Automática |

**Automática:** se genera sin intervención. **Automática con revisión:** sale del análisis y el equipo revisa por excepción. **Asistida por IA:** la IA redacta sobre artefactos anclados y la revisión es obligatoria. **Manual:** dato que el código no contiene.

## Generación del Word y ciclo de revisión

El BRD se arma desde un modelo de datos validado, no desde texto libre: la plantilla Word solo da formato.

### Del modelo al documento

1. `brdx build` reúne reglas, flujos, escenarios, matrices y diagramas en un modelo del BRD validado por esquema, donde cada elemento conserva sus anclas.
2. La plantilla de ICBC se reconstruye como .docx con estilos, portada, encabezado, pie y numeración. No hay Word original: la reconstrucción desde el PDF se valida una vez, página por página, antes del piloto.
3. El documento se llena con plantillas Jinja dentro del Word (docxtpl) y con python-docx para las tablas grandes. El índice queda marcado para actualizarse al abrir el archivo.
4. Los diagramas se generan como texto fuente y se dibujan dentro del contenedor, sin servicios externos.
5. Si alguna compuerta no se cumple, el BRD sale como borrador: lo indican la portada, el encabezado y el control de versiones (1.1), la primera página muestra la cobertura, y cada pendiente queda marcado en el texto con su ID y listado en la sección 5.

### Diagramas

| Diagrama del BRD | Fuente generada | Render |
| --- | --- | --- |
| Contexto C4 nivel 1 (2.1) | C4-PlantUML | PlantUML |
| Proceso y swimlane (2.2) | Actividades con carriles, más un archivo BPMN 2.0 editable | PlantUML |
| Decisiones (2.3) | Tablas DMN y árboles de decisión, más un archivo DMN editable | Tablas Word y PlantUML |
| Jerarquía funcional (2.5) | Árbol de tres niveles | PlantUML (WBS) |
| Casos de uso (2.6) | Diagrama UML de casos de uso | PlantUML |
| Secuencia (2.7) | Diagrama UML de secuencia | PlantUML |
| Mapa de interacciones (2.9) | Grafo de aplicativos, sistemas e interfaces | PlantUML (componentes) |

Un diagrama que supera un tamaño legible se divide en un maestro y subdiagramas, como pide la plantilla en 2.3. Todo se dibuja con PlantUML y su motor de diseño en Java (Smetana), sin Graphviz nativo: una dependencia menos que escanear y parchear. Las fuentes (.puml, .bpmn, .dmn) viajan en un anexo para que se puedan editar.

### Revisión por excepción

Como no hay interfaz web, la revisión se hace con archivos:

- `brdx review export` genera un libro xlsx por aplicativo, para su funcional experto, con una fila por elemento marcado: enunciado, condiciones en lenguaje funcional, escenarios, motivo de la marca y columnas para aceptar, corregir o rechazar. Incluye, en una columna aparte, el fragmento de código de cada elemento con sus líneas, porque se acordó que puede salir del servidor.
- `brdx review import` aplica las decisiones. Cada corrección queda asociada a la huella del elemento y se reaplica en las corridas siguientes.
- Los paquetes salen y vuelven por la laptop del líder técnico, igual que el BRD. Como los fragmentos pueden salir del servidor, no hace falta una interfaz de texto para revisar dentro de la sesión SSH.

### Validación con negocio

- `brdx validate add` registra cada sesión: fecha, interlocutores, artefacto validado, tipo de interacción y resultado. Ese registro llena la bitácora de la sección 4.
- El informe de cobertura marca los artefactos sin validación, porque la plantilla exige al menos un evento por artefacto.
- Las observaciones de negocio entran como correcciones, y el BRD se regenera con una nueva versión en 1.1.

### Entregables de cada corrida

- BRD en .docx según la plantilla.
- Anexo xlsx de trazabilidad con anclas completas.
- Informe de cobertura y calidad, con cada pendiente, su causa, su impacto y la acción para cubrirlo.
- Lista de pedidos al banco: valores paramétricos y fuentes que faltan, con las reglas que dependen de cada uno.
- Paquete de mejora para desarrollo, con los fragmentos de código y las reproducciones anonimizadas de cada pendiente.
- Fuentes editables de los diagramas.
- Paquetes de revisión por aplicativo, cuando hay elementos marcados.
- Informe de corrida del seguimiento: línea de tiempo, compuertas, métricas y consumo de modelos.
- En las corridas de descubrimiento: inventario de funcionalidades, matriz de contraste con el catálogo del banco y libro de validación para los analistas.
- Un paquete de entrega que reúne todo con sumas SHA-256; el líder técnico lo copia por SSH a su laptop y lo sube al repositorio de archivos.

## Stack tecnológico, despliegue y seguridad

Todo se empaqueta en dos imágenes propias, una de Python 3.14 y otra de Java, más una imagen mínima de PostgreSQL, y se levanta con un solo docker compose en el servidor SUSE. Cada imagen lleva solo lo que ejecuta, para que Trivy no encuentre vulnerabilidades HIGH ni CRITICAL ni en PwC ni en el banco. En ejecución, el sistema solo se comunica con el servidor Git y con el gateway de modelos: LiteLLM en el banco o el gateway de GenAI de PwC en desarrollo.

### Servicios de docker compose

| Servicio | Imagen | Rol | Réplicas y recursos (propuesta) |
| --- | --- | --- | --- |
| cli | brdx-py | Punto de entrada (`docker compose run --rm cli brdx …`); orquesta los pasos | 1 · 0,5 vCPU · 1 GB |
| worker | brdx-py | Índice, extracción, solucionador y llamadas a IA en paralelo | 4 · 1 vCPU y 3 GB cada una |
| parser | brdx-jvm | Parseo COBOL con COPY, SQL y CICS; devuelve la representación intermedia en JSON | 3 · 2 vCPU y 4 GB cada una |
| render | brdx-jvm | Dibuja los diagramas PlantUML en PNG y SVG | 1 · 1 vCPU · 2 GB |
| db | PostgreSQL mínima y endurecida | Grafo, reglas, evidencias, cola de tareas, caché de IA, auditoría y eventos de seguimiento | 1 · 3 vCPU · 16 GB, volumen persistente |

`brdx` es un nombre provisional. La cola de tareas vive en PostgreSQL, de modo que no hace falta Redis ni otro intermediario. Los límites suman 14,5 vCPU y 43 GB, y dejan unos 21 GB para el sistema operativo y la caché de disco que aprovecha PostgreSQL. Las réplicas se ajustan con `--scale` según lo que se mida en la instalación, y los 2 TB NVMe alcanzan con holgura para la copia del repositorio, la base, las salidas y las versiones de imágenes.

### Contenido de cada imagen

Trivy escanea todo lo que trae una imagen, se use o no. Por eso cada imagen se arma en varias etapas: la de construcción tiene compiladores y herramientas, y la final solo copia lo que ejecuta.

| Imagen | Contiene | Deja fuera |
| --- | --- | --- |
| brdx-py | Python 3.14 sobre una base endurecida con glibc (Debian 13), la aplicación y sus dependencias fijadas por versión y hash, incluido Z3 | Compiladores, gestor de paquetes del sistema, herramientas de desarrollo y, si la base lo permite, la shell |
| brdx-jvm | Un JRE recortado con jlink, el parser elegido, PlantUML con Smetana y fuentes con acentos; dos comandos de entrada, `parser` y `render` | JDK, Maven o Gradle y Graphviz nativo |
| PostgreSQL | Una imagen endurecida y mínima, fijada por digest | Extensiones y utilidades que no se usan |

Las bases se eligen en la fase 0 entre imágenes mínimas o endurecidas, según cuáles salgan limpias en Trivy para linux/amd64; como el banco no publicó una lista de imágenes base autorizadas, se documentan el origen y el digest de cada una. Para Python 3.14, la candidata es la imagen de Docker Hardened Images (gratuitas y de código abierto desde diciembre de 2025) para Python 3.14 sobre Debian 13: la variante de ejecución en la imagen final y la de desarrollo solo en la etapa de construcción. La distroless de Python no sirve tal cual, porque trae el Python de Debian 13, que es 3.13. Las dependencias con partes compiladas, como pydantic-core, lxml, psycopg, PyYAML, jiter, MarkupSafe y RapidFuzz, ya publican ruedas para CPython 3.14 en linux x86\_64, y Z3 publica ruedas manylinux que no dependen de la versión de Python; como son ruedas manylinux, la base debe usar glibc y no Alpine. Se usa la compilación estándar de 3.14, no la variante sin GIL: el paralelismo sale de las réplicas del worker. Una dependencia nueva solo entra si publica ruedas para 3.14 y su escaneo sale limpio, y ese criterio también pesa en la elección del parser.

### Componentes principales

| Necesidad | Elección propuesta | Nota |
| --- | --- | --- |
| Lenguaje | Python 3.14 en la aplicación, las pruebas y las herramientas de desarrollo; Java solo dentro de brdx-jvm, para el parser y PlantUML | Versión acordada para todo el proyecto, con dependencias verificadas para 3.14 |
| Parser COBOL | Comparar en la fase 0 [ProLeap](https://github.com/uwol/proleap-cobol-parser) (Java, MIT, preprocesa COPY y REPLACE) con el motor de [Che4z COBOL Language Support](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Repository-Structure) (IBM Enterprise COBOL, CICS, DB2 y COPY REPLACING), que [cobol-rekt](https://github.com/avishek-sen-gupta/cobol-rekt) usa para grafos de control y dependencias de datos | La representación intermedia propia permite cambiar de parser; también se evalúan COBOL 4.2 y 6.x, el GO TO intenso, la tolerancia al dialecto y un escaneo limpio en Trivy. Uno queda como principal; el otro entra como respaldo solo si recupera programas que el principal no parsea |
| BMS, JCL, DCLGEN, DDL, definiciones CICS, catálogos y fuentes complementarias como Control-M o Jobtrack | Parsers propios, probados contra todo el repositorio | Formatos acotados y regulares |
| Grafo | Tablas de nodos y aristas en PostgreSQL; NetworkX para analizar el perímetro en memoria | Sin base de grafos adicional |
| Búsqueda | Texto completo de PostgreSQL; embeddings solo si el banco publica un modelo de embeddings | Funciona sin embeddings |
| Descubrimiento y contraste | Comunidades del grafo con NetworkX, huella estructural de cada programa para agrupar variantes, comparación de nombres con RapidFuzz y el diccionario de sinónimos, y lectura de la documentación del banco con python-docx, openpyxl y pypdf | Sin servicios nuevos; la IA solo nombra, describe y propone correspondencias |
| Solucionador de restricciones | Z3 | Valores concretos para escenarios y detección de caminos imposibles |
| Cliente de IA | SDK de OpenAI con URL y clave por perfil (gateway de GenAI de PwC o LiteLLM), con pydantic y validación de esquema | Sin dependencia de un proveedor ni de un gateway; sin la librería de LiteLLM en la imagen y sin tool calling |
| Seguimiento de corridas | Módulo propio con tablas en PostgreSQL e identificadores al estilo OpenTelemetry | Sin plataformas de observabilidad que sumen imágenes |
| Documentos | docxtpl, python-docx y openpyxl | Word y Excel sin Office instalado |
| Diagramas | PlantUML con C4-PlantUML y su motor Smetana, sin Graphviz nativo | Render dentro del contenedor |
| Línea de comandos | Typer | Comandos, ayuda y autocompletado |

### Conexión a modelos y capa de IA

La aplicación no depende de un proveedor ni de un gateway. Todas las llamadas pasan por un adaptador que habla la API de OpenAI, `POST /chat/completions` con clave Bearer, que es la que exponen el gateway de GenAI de PwC y LiteLLM. Cambiar de entorno es cambiar de perfil en la configuración, sin tocar código ni reconstruir imágenes.

| Perfil | Dónde se usa | Gateway y modelos | Código que recibe el gateway |
| --- | --- | --- | --- |
| `pwc` | VM de PwC y Windows con Docker Desktop | Gateway de GenAI de PwC, con modelos como `openai.gpt-4o-2024-11-20`, sin DeepSeek | Solo el repositorio sintético |
| `banco` | Servidor SUSE del banco | LiteLLM del banco, con DeepSeek como modelo principal previsto (versión sin confirmar) | El código del perímetro, que no sale del banco |

```yaml
# config/modelos.yaml: se monta en los contenedores, no va dentro de la imagen
perfil: pwc                      # o banco; también con BRDX_PERFIL o --perfil
perfiles:
  pwc:
    url: https://<gateway-genai-pwc>
    clave: llm_api_key           # nombre del secreto de Docker, nunca el valor
    repositorios: [sintetico]    # el perfil pwc no acepta otro código
    alias:
      clasificador: openai.gpt-4o-2024-11-20
      redactor: openai.gpt-4o-2024-11-20
      verificador: <modelo de otra familia>
  banco:
    url: https://<litellm-del-banco>
    clave: llm_api_key
    alias:
      clasificador: <modelo del banco>
      redactor: <modelo del banco>
      verificador: <modelo del banco>
red:
  ca_bundle: /run/secrets/ca_interna   # certificados internos, si el gateway los usa
  proxy: null
  timeout_s: 120
  reintentos: 5
```

El adaptador usa el SDK de OpenAI con la URL y la clave del perfil, y el SDK agrega `/chat/completions`, igual que en la forma de uso del gateway de PwC. La clave es un secreto de Docker en los dos entornos, también en Docker Desktop. La imagen no instala la librería de LiteLLM: en el banco LiteLLM ya es el gateway, y cada dependencia menos es una menos para Trivy.

- **Alias por tarea:** la configuración asigna modelos a clasificador, redactor y verificador. Lo ideal es que el verificador sea de otra familia que el redactor; si el banco solo ofrece una, la verificación cambia de prompt y de formato.
- **Sondeo y ficha de cada modelo:** `brdx models probe` arma una ficha por modelo: ventana de contexto, máximo de salida, soporte de JSON Schema o de modo JSON, si acepta temperatura y si separa el razonamiento. Ni el banco ni PwC confirmaron esas capacidades, así que la ficha se arma midiendo: los datos salen de `/model/info` cuando el gateway lo ofrece, como LiteLLM, y si no, de la configuración; si la ventana no se conoce, se usa un valor conservador configurable. Además prueba la salida con esquema, mide el rendimiento y evalúa el español con un conjunto fijo de reglas del sintético. Con eso se fijan el tamaño de los paquetes, la concurrencia y el presupuesto de tokens, y el adaptador omite los parámetros que un modelo no acepta.
- **Modelos tipo DeepSeek:** si el modelo es de razonamiento, el adaptador separa el razonamiento de la respuesta antes de validar el JSON. El gateway de PwC no ofrece DeepSeek, así que el banco de pruebas corre con varios modelos de familias distintas, y la misma evaluación sintética viaja con cada versión para repetirse en el banco con DeepSeek (`brdx bench`). Sus resultados vuelven en el paquete de mejora, y los prompts admiten variantes por familia como configuración.
- **Salida estructurada:** tres niveles, del mejor al más básico: response\_format con JSON Schema si el modelo lo soporta; modo JSON si no; y, si tampoco, el esquema en el prompt y la extracción del JSON de la respuesta. En los tres casos se valida localmente con pydantic y se reintenta con el error. No se usa tool calling: los paquetes de evidencia ya traen todo lo que el modelo necesita.
- **Idioma:** todo texto generado se verifica en español; si aparece otro idioma, se reintenta con la instrucción reforzada y, si persiste, va a revisión.
- **Caché por huella:** alias, versión del modelo, versión del prompt y paquete de evidencia. Repetir una corrida no consume cuota y da el mismo resultado, aunque el modelo ignore la temperatura 0, como hacen algunos modelos de razonamiento.
- **Control de carga:** reintentos con espera creciente, límite de concurrencia y cuota por corrida. Como no hay cuotas ni límites informados, la concurrencia arranca baja y sube mientras no aparezcan rechazos ni latencias altas. Cada llamada queda en el seguimiento de corridas con perfil, modelo, tokens y latencia.
- **Embeddings:** no hacen falta. La búsqueda funciona con texto completo, y los embeddings solo se suman si el banco publica un modelo para eso.
- **Prompts versionados** y montados como configuración, para ajustarlos en el banco sin una imagen nueva; cada cambio queda registrado.

### Construcción en la VM de PwC y entrega por SFTP

```mermaid
---
title: Solo llegan al banco imágenes que pasan Trivy sin HIGH ni CRITICAL
---
flowchart LR
  subgraph pwc["VM de desarrollo de PwC"]
    b1["Construir y probar<br/>con el banco de pruebas sintético de BG"]
    t1{"Trivy:<br/>¿0 HIGH y 0 CRITICAL?"}
    pub["Publicar versión<br/>imágenes, compose y SBOM,<br/>informes de Trivy y SHA-256"]
    b1 --> t1
    t1 -->|"no: se actualizan bases o dependencias"| b1
    t1 -->|sí| pub
  end
  sftp[("Servidor SFTP")]
  subgraph banco["Servidor SUSE del banco, sin Internet"]
    t2{"¿Escaneo del banco<br/>aprobado?"}
    inst["Instalar o actualizar<br/>docker load y compose up,<br/>migraciones y brdx doctor"]
    op["Operar por SSH<br/>brdx run, status y logs<br/>sobre el código real"]
    t2 -->|sí| inst --> op
  end
  pub --> sftp --> t2
  t2 -->|"no: PwC corrige y publica una nueva versión"| b1
```

Una versión que no pasa Trivy en PwC no se publica. Si el escaneo del banco la rechaza, PwC corrige y publica otra, y el banco sigue operando con la versión que ya tenía instalada.

- Las imágenes se construyen en la VM de PwC para linux/amd64 (x86\_64), con dependencias fijadas por versión y hash; si la verificación previa del servidor muestra otra arquitectura, el mismo proceso genera linux/arm64. También funciona en Windows con Docker Desktop: el repositorio de la aplicación fija finales de línea LF y las pruebas cubren rutas con paréntesis, como BA(1).
- Antes de publicar, cada versión pasa el banco de pruebas sintético y el escaneo Trivy de cada imagen exportada: vulnerabilidades, secretos y configuración.
- El criterio de entrega es cero HIGH y cero CRITICAL sin exclusiones. Mientras el banco no defina su política de excepciones, una versión que solo pasa con exclusiones no se publica: la vulnerabilidad se elimina cambiando la base, la dependencia o el componente. Es una propuesta conservadora de PwC, no una política confirmada por el banco.
- Cada versión se publica en el SFTP como un paquete numerado: imágenes exportadas con docker save, docker-compose.yml y un script equivalente con docker run, migraciones de base de datos, SBOM en CycloneDX y SPDX, firma de las imágenes por si el banco la pide, informes de Trivy con su versión y la fecha de la base usada, notas de versión y un archivo de sumas SHA-256. PwC conserva los informes de cada versión y los entrega cuando el banco los pide.
- Antes de la primera instalación, `brdx-preflight`, un script de shell sin dependencias, mide la versión de SUSE, la arquitectura, Docker Engine, docker compose v2, el modo rootless, los permisos del usuario SSH, el espacio, el acceso a GitLab y a LiteLLM y las restricciones de volúmenes y redes. Su informe vuelve a PwC y ajusta el paquete.
- En el banco se verifican las sumas, el banco escanea con su Trivy y, si aprueba, se instala con docker load, o desde su registro interno si lo tiene, y docker compose up. `brdx doctor` comprueba Git, el gateway de modelos, PostgreSQL, permisos y recursos.
- La versión anterior queda cargada en el servidor y la base se respalda antes de migrar, así que volver atrás es cambiar de versión en el compose.
- El banco puede escanear con una base de vulnerabilidades más nueva que la de PwC, y una vulnerabilidad nueva puede aparecer en una imagen ya aprobada. Por eso se reescanea justo antes de publicar y hay versiones de parche periódicas que solo renuevan las imágenes base.
- Nada se descarga en ejecución y la telemetría de las librerías queda desactivada.

### Desarrollo sin el repositorio del banco

- El repositorio sintético es el banco de pruebas principal y BG su verdad de base. Su núcleo de 370 programas corre en cada cambio, en la VM de PwC y en Windows con Docker Desktop, y el volumen completo de 60 millones de líneas corre en la VM con cada versión, con los modelos del gateway de GenAI de PwC.
- Los casos que el sintético no trae, como XCTL, START, COPY REPLACING, REDEFINES, OCCURS, niveles 88, PERFORM THRU, ALTER, GO TO intenso y llamadas dinámicas que no se resuelven con un literal, se agregan como paquetes de prueba propios con su resultado esperado. Tienen prioridad los que reflejan lo que el banco confirmó o dejó abierto y el sintético no cubre: GO TO intenso, sintaxis propia de COBOL 6.x, transacciones declaradas en comentarios, despachadores centrales y archivos en EBCDIC u otra codificación. VSAM, el despacho sin definiciones CICS y las rutinas TC ya vienen en el sintético v2.
- Un corpus público con licencia abierta, como AWS CardDemo (Apache 2.0), prueba el parser con código COBOL, CICS y BMS escrito por personas.
- Todo lo que depende del banco es configuración montada, no código: sinónimos, convenciones de nombres, mapeos de despacho y de llamadas dinámicas, reglas de frontera, perfiles de catálogos, página de códigos, prompts, umbrales y alias de modelos. Ajustarla en el banco no requiere una imagen nueva ni otro escaneo.
- Las fallas del banco llegan a desarrollo en el paquete de mejora: el fragmento real sirve para diagnosticar, y la reproducción anonimizada entra al banco de pruebas como caso de regresión.
- El entorno de desarrollo usa Python 3.14, igual que la imagen: un contenedor de desarrollo con la misma base corre en la VM y en Windows con Docker Desktop, y las pruebas, el linter y el chequeo de tipos se ejecutan en 3.14.

### Operación por SSH

- Cada paso es idempotente y guarda puntos de control en PostgreSQL. Si se corta la sesión SSH, la corrida sigue y se puede retomar donde quedó. Una falla queda aislada en su tarea y la corrida sigue con el resto; solo se pausa si no puede leer el repositorio o la base, y se retoma sin perder lo hecho.
- `brdx run --detach` lanza la corrida en segundo plano; `brdx status` y `brdx logs` muestran avance, métricas y errores.
- `brdx run` encadena todo el pipeline con sus compuertas, y cada paso también se puede ejecutar por separado. Una corrida nueva puede reprocesar solo lo que quedó pendiente.

### Seguridad

- Por la red, el código solo sale de los contenedores hacia LiteLLM, que es del banco. Los entregables salen por la laptop del líder técnico hacia el repositorio de archivos, y los paquetes de revisión y de mejora llevan fragmentos de código, según lo acordado.
- Las credenciales de Git (solo lectura) y la clave del gateway de modelos son secretos de Docker, nunca parte de las imágenes; Trivy busca secretos en cada versión.
- Los contenedores corren sin root, con sistema de archivos de solo lectura donde se pueda y la copia del repositorio montada en solo lectura.
- Las imágenes no llevan compiladores ni herramientas de desarrollo, y no contienen código ni datos del banco; los fragmentos que llegan a PwC nunca entran a una imagen ni al repositorio de la aplicación.

## Plan por fases

La fase 0 ocurre entera en la VM de PwC con el repositorio sintético. Después de instalar, el descubrimiento de BG sigue el procedimiento que pidió el banco, y el piloto BG + alta de cuentas valida la extracción con el código real antes de escalar. Las duraciones y la cantidad de BRD se estiman con lo que miden el índice y el descubrimiento, porque el banco todavía no conoce el volumen ni los plazos.

| Fase | Objetivo | Entregables | Criterio de salida |
| --- | --- | --- | --- |
| 0. Construcción en PwC | Aplicación de punta a punta en Python 3.14 sobre el repositorio sintético con el gateway de GenAI de PwC: descubrimiento y extracción, parsers comparados, seguimiento de corridas y primera versión limpia en Trivy | Imágenes v0.1 en el SFTP, comparativa de parsers, informe del banco de pruebas de BG, informe de rendimiento del índice a 60 millones de líneas, plantilla Word reconstruida desde el PDF, `brdx-preflight` e informes de Trivy | Índice completo de los 60 millones de líneas del sintético v2, con tiempo y recursos medidos y proyectados al servidor del banco; las 29 operaciones, los 6 procesos batch y los 13 casos nuevos descubiertos sin que las variantes cuenten como funcionalidades; el alta de cuentas, por BG01 y por el alta ampliada, y los demás casos extraídos, con perímetro y reglas medidos contra la verdad de base; y cero HIGH y CRITICAL sin exclusiones |
| 1. Instalación en el banco | Verificación previa del servidor, imágenes aprobadas e instaladas en el SUSE, acceso a GitLab y a LiteLLM e índice de todo el repositorio | Informe de verificación previa, inventario real (aplicativos, programas, líneas, lenguajes y codificación), informe de salud del parseo, catálogos perfilados, ficha de los modelos del banco, evaluación sintética con DeepSeek y convenciones de Altamira contrastadas con el código | Escaneo del banco aprobado, índice completo, modelos caracterizados y despacho resuelto por capas, con sus pendientes listados |
| 2. Descubrimiento de BG | Barrido de BG, contraste con la documentación de ICBC y validación con los analistas | Inventario de funcionalidades, matriz de contraste, catálogo confirmado de BG y dimensionamiento: cantidad de funcionalidades y de BRD y tiempo estimado por BRD | Puntos de entrada asignados o justificados, ítems del catálogo con correspondencia o explicación, y catálogo validado por los analistas |
| 3. Piloto | BG + alta de cuentas de punta a punta, con las reglas de los aplicativos que llama | Manifiesto del perímetro por aplicativo, BRD v0.1, informe de cobertura, lista de pedidos al banco y bitácora de validación | Compuertas al 100 %, con los límites aceptados que haga falta, precisión de la muestra igual o mayor a la acordada y validación de los funcionales expertos registrada |
| 4. Industrialización | Resto de las funcionalidades de BG, en el orden que acuerde el banco, reutilizando lo ya analizado | BRD por funcionalidad, `brdx diff` operativo y guía de operación | Tiempo por BRD y esfuerzo de revisión dentro de lo acordado |
| 5. Escalado | Otros aplicativos, cada uno con su descubrimiento, y mapa de interacciones entre aplicativos | Catálogo de interfaces, catálogos de funcionalidades y BRD por funcionalidad | Según el plan de entregas acordado con el banco |

## Riesgos y mitigaciones

El riesgo principal es depender de la calidad de modelos que todavía no conocemos; por eso lo crítico del análisis es determinista.

| Riesgo | Impacto | Mitigación |
| --- | --- | --- |
| Los modelos del banco, con DeepSeek como principal previsto, tienen ventana pequeña, calidad insuficiente, cambian de idioma o no soportan JSON Schema | Reglas mal redactadas o incompletas | Paquetes de evidencia pequeños, salida estructurada en tres niveles, verificación cruzada, control de idioma y del razonamiento, y caracterización al instalar |
| El gateway de PwC no ofrece DeepSeek, así que los modelos de desarrollo rinden distinto que los del banco | Prompts y umbrales ajustados en desarrollo que fallan en el banco | Banco de pruebas con varios modelos y familias, variantes de prompt por familia y la evaluación sintética repetida con DeepSeek en el banco con cada versión; los ajustes son configuración |
| El escaneo del banco encuentra vulnerabilidades que el de PwC no vio, por una base más nueva o una política distinta | Versión rechazada y despliegue demorado | Imágenes mínimas, criterio sin exclusiones, reescaneo justo antes de publicar y versiones de parche periódicas |
| El repositorio sintético no representa al real o trae errores propios | Métricas optimistas en PwC que no se repiten en el banco | Casos difíciles propios, con prioridad en lo que el banco confirmó, código público, revisión de cada diferencia y medición sobre BG real en la instalación; ajustes por configuración sin imagen nueva |
| El volumen del sintético v2 es en su mayoría código generado desde plantillas, más regular que el real | Rendimiento del índice sobreestimado en PwC y plazos mal dimensionados | Inventario rápido y un índice de BG con prioridad en la instalación, para medir sobre el código real y ajustar réplicas y plazos antes de comprometer fechas |
| Altamira despacha transacciones o programas de forma dinámica, sin definiciones CICS ni tablas de despacho disponibles | Perímetro incompleto | Resolución por capas con su confianza, candidatos como sobreaproximación declarada, mapeos en configuración y pendientes con lo necesario para cerrarlos |
| El alcance transversal multiplica el perímetro | Más tiempo de análisis y BRD extensos | Caché de análisis por programa y commit, frontera técnica demostrada con evidencia y reglas agrupadas por etapa |
| Reglas guardadas en tablas de parámetros o corporativas sin acceso a su contenido | Reglas que solo dicen "según parámetro" | Documentar la tabla y la clave, y pedir al banco solo los valores que hacen falta, con la lista que arma la aplicación |
| El parser no cubre construcciones del dialecto del banco, de COBOL 6.x o del GO TO intenso | Huecos en el análisis | Comparativa en la fase 0 con paquetes propios de esas construcciones, parser intercambiable, tolerancia a errores y tratamiento manual listado |
| Aparecen lenguajes o fuentes no previstos: PL/I, Assembler, Easytrieve, REXX, PROCs o miembros SYSIN externos | Perímetros con huecos | Detección al indexar, frontera documentada, pendientes con su peso y decisión de soporte con esos datos |
| Los archivos están en una codificación inesperada o mezclada | Textos corruptos en reglas y glosario | Detección de la codificación al indexar, página de códigos configurable y control de caracteres en el BRD |
| Las rutinas comunes inflan el perímetro | Costo, tiempo y un BRD ilegible | Política de frontera con cajas negras demostradas y revisión del manifiesto |
| Código muerto o carpetas duplicadas (BA y BA(1)) | Reglas que ya no aplican | Alcanzabilidad desde los puntos de entrada, comparación por contenido y confirmación de los funcionales expertos |
| El código analizado no es el productivo: la rama dev o una extracción vieja | El BRD describe otra versión | Commit fijado e impreso en el BRD, declaración del banco sobre su correspondencia con producción y reproceso incremental con la nueva extracción |
| La planificación batch vigente no está disponible porque Control-M no se extrajo | Orden y ventanas batch inciertos en el BRD | Orden inferido de JCL y archivos, Jobtrack como referencia histórica, todo marcado como no confirmado; Control-M entra como fuente cuando se extraiga |
| El catálogo del banco usa otra granularidad o nombres distintos | Falsas omisiones o falsas coincidencias en el contraste | Correspondencias de una a varias, sinónimos, búsqueda dirigida antes de declarar una omisión y validación de los analistas |
| BG tiene más funcionalidades de las que caben en los plazos | Más tiempo y esfuerzo de revisión | Descubrimiento antes de comprometer plazos, reutilización entre funcionalidades y prioridades acordadas con el banco |
| La infraestructura real difiere de lo supuesto: sin docker compose v2, con Docker rootless, otra arquitectura o sin permiso para clonar | Instalación demorada | Verificación previa con `brdx-preflight`, script equivalente sin compose, imágenes para la arquitectura medida y archivo del commit entregado por el banco |
| Los analistas y funcionales expertos del banco tienen poco tiempo para validar | Errores de interpretación llegan al BRD | Revisión por excepción por aplicativo, libros de revisión acotados, sesiones registradas y precisión medida |
| Cuotas limitadas en LiteLLM o en el gateway de PwC | Corridas lentas | Caché, concurrencia adaptativa y corridas incrementales; el banco no informó restricciones |
| Smetana dibuja peor que Graphviz algunos diagramas | Diagramas menos legibles | Probar en la fase 0 y dividir en maestro y subdiagramas; Graphviz nativo solo si sale limpio en Trivy |
| La plantilla reconstruida desde el PDF no coincide con lo que espera el banco | Formato distinto del esperado | Validar la reconstrucción página por página antes del piloto |
| Un BRD en borrador se toma como definitivo | Reglas faltantes llegan a negocio sin aviso | Estado de borrador en portada, encabezado y control de versiones, cobertura en la primera página y pendientes marcados en el texto |
| Los fragmentos de código que salen del servidor se dispersan | Exposición de código del banco | Solo el fragmento necesario con su contexto, revisión del líder técnico antes de sacarlo, guardado fuera del repositorio de la aplicación y borrado al cerrar el pendiente |

## Supuestos y puntos sin confirmar

El banco respondió las consultas de diseño, en su mayoría de forma parcial, y no habrá nuevas instancias de consulta. Cada punto sin confirmar es un supuesto explícito: tiene un valor por defecto en configuración, la aplicación lo contrasta con el código o lo mide en la instalación cuando puede y, si resulta distinto o falta, degrada de una forma definida y lo informa en la cobertura.

| Tema | Supuesto de diseño | Si resulta distinto o falta |
| --- | --- | --- |
| Despacho de transacciones | Se resuelve por capas: código, comentarios, catálogos y convenciones, cada vínculo con su confianza | Un despachador central o tablas de despacho se documentan una vez en configuración; lo no resuelto queda pendiente con sus candidatos |
| Llamadas dinámicas | Propagación de constantes y candidatos por patrón de nombre | Los candidatos entran como sobreaproximación declarada hasta que se confirma el destino en configuración |
| Convención de nombres | Sistema en las dos primeras posiciones y tipo en las dos siguientes, como informó el banco, solo como apoyo | Si el código la contradice, manda el código y la diferencia se informa |
| Lenguajes | COBOL 4.2 y 6.x, copybooks, JCL, SQL embebido, BMS y DCLGEN | Otros lenguajes se inventarían y quedan como frontera no analizable; su soporte se decide con su peso medido |
| Codificación | Se detecta al indexar, con página de códigos configurable | Los archivos que no se pueden decodificar quedan como pendientes |
| DDL, definiciones CICS, VSAM, Control-M y parámetros | No están en el repositorio; entran como fuentes complementarias cuando llegan | Cada una degrada como dice la tabla de fuentes y, si nunca llega, se cierra como límite aceptado |
| Modelos del banco | LiteLLM con DeepSeek, solo /chat/completions con texto; sin JSON Schema, tool calling ni embeddings garantizados | La ficha mide cada capacidad y el adaptador usa la mejor disponible |
| Modelos de PwC | Gateway de GenAI sin DeepSeek, con modelos de al menos dos familias | Prompts por familia y evaluación sintética repetida con DeepSeek en el banco |
| Servidor | x86\_64, Docker Engine con docker compose v2 y un usuario SSH con permiso para usar Docker | `brdx-preflight` lo mide antes de instalar; hay script sin compose, imágenes linux/arm64 si hacen falta y ajustes para Docker rootless |
| Distribución | SFTP con imágenes exportadas y docker load | Si hay registro interno, las imágenes se cargan en él; si cambia el canal, cambia solo el transporte del paquete |
| Copia del repositorio | Copia local del GitLab fijada a un commit | Si no se autoriza clonar, el banco entrega un archivo del commit, que se monta en solo lectura |
| Versión del código | El commit de la nueva extracción congelada es la línea base | Mientras el banco no declare su correspondencia con producción, el BRD dice que describe ese commit; una extracción nueva se reprocesa de forma incremental |
| Trivy | Cero HIGH y CRITICAL sin exclusiones, con SBOM, firma e informes conservados por PwC | Si el banco publica una política de excepciones o una configuración de escaneo, se aplica en PwC antes de publicar |
| Fragmentos de código | Pueden salir del servidor con las reglas de manejo de PwC: solo lo necesario, revisión del líder técnico, fuera del repositorio de la aplicación y borrado al cerrar el pendiente | Si el banco fija otras reglas, se aplican; si restringe la salida, el paquete de mejora sale sin fragmentos |
| Volumen y plazos | Se miden con el índice y el descubrimiento de BG | El plan y los plazos se acuerdan después del descubrimiento |
| Catálogo de funcionalidades | El banco comparte su documentación, en cualquier formato, sin que sea exhaustiva | Sin documentación, el descubrimiento entrega su inventario y el contraste se hace cuando llegue |
| Aceptación del BRD | Compuertas al 100 %, con límites aceptados; precisión de 95 % o más en la muestra; firma de los funcionales expertos en la sección 4; BPMN y DMN como imagen con su archivo fuente | Los umbrales y los formatos se ajustan por configuración, sin cambiar el método |

### Otros supuestos

- Los copybooks que usan los programas del perímetro están en el repositorio, aunque pertenezcan a otros aplicativos o a la arquitectura.
- Los catálogos de 00\_catalog se pueden relacionar con el código por sus códigos de operación, programas, campos y errores, como en el sintético.
- El repositorio sintético v2 reproduce la estructura, la nomenclatura y la escala del real lo suficiente para desarrollar y dimensionar; las diferencias que queden se corrigen por configuración durante la instalación, y el rendimiento se vuelve a medir sobre el código real.
- El BRD documenta el comportamiento actual (AS-IS) y no propone la solución futura.
- El líder técnico puede copiar el BRD y los paquetes de revisión y de mejora del servidor a su laptop por SSH.
- Los analistas y funcionales expertos de cada aplicativo validan el catálogo de funcionalidades, revisan las reglas y participan en las validaciones de la sección 4.

### Entregas que el diseño espera

El banco y PwC quedaron en entregar información que el diseño incorpora cuando llegue, sin depender de ella:

- Documentación de funcionalidades de cuentas y catálogo de aplicativos y módulos, para el contraste del descubrimiento.
- Commit de la nueva extracción congelada del mainframe y declaración de su correspondencia con producción.
- Catálogo de tablas corporativas y cadenas históricas de Jobtrack, que el banco ofreció.
- Valores de tablas corporativas y parametrizaciones de productos, a pedido, con la lista que arma la aplicación.
- Extracción de la planificación de Control-M, que PwC investiga cómo obtener.
- Versión de DeepSeek y capacidades de los modelos de LiteLLM, que el experto del banco consulta con sus equipos; la ficha de cada modelo las mide igual.
- Ratificación del procedimiento de SFTP por infraestructura de ICBC, y versión y política de Trivy del banco.
