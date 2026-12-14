# Plantilla BRD de ICBC: qué exige y cómo la cubre brdx

Transcripción estructurada de `plantillas/fuente/ICBC_Xintiandi_ANEXO1_Template_BRD_BusinessRequirements.pdf` (13 páginas). Los nombres de secciones y de columnas se copian tal cual del PDF; las descripciones están resumidas. La columna **Automatización** sale del diseño (sección "Mapeo a la plantilla BRD"). Ante una duda, manda el PDF.

## Formato general

- **Portada:** "Business Requirements Document (BRD)", "Xintiandi" y la fecha ("Enero 2026" en el modelo).
- **Encabezado de página:** "Xintiandi – Business Requirements Document (BRD)" y número de página.
- **Índice** con las secciones 1 a 5 y sus subsecciones numeradas.
- **Idioma:** español. **Formato del entregable:** Word (`.docx`).
- Los ejemplos de las tablas del PDF (préstamos personales, transferencias, etc.) son ilustrativos: en el BRD se reemplazan por el contenido extraído. Varias tablas aclaran que son "la información mínima requerida": se pueden agregar columnas, nunca quitar.
- Cuando el BRD sale como **borrador** (alguna compuerta sin cumplir), el estado se ve en la portada, el encabezado y el control de versiones, y la cobertura va en la primera página (diseño, "Generación del Word y ciclo de revisión").

## Estándar de nomenclatura (1.5)

Formato: `[PREFIJO]-[NOMBRE SISTEMA]-[Número]-[Descripción]`, con la descripción opcional. Ejemplo del PDF: `CU-CC-001-ConsultaSaldo`.

| Artefacto | Prefijo |
|---|---|
| Caso de Uso | CU |
| Regla de Negocio | RN |
| Diagrama Proceso de Negocio | DPN |
| Mapa Funcional de Interacciones | MFI |
| Diagrama de Jerarquía Funcional | DJF |
| Diagrama de decisiones | DD |
| Escenario de Negocio | ESC |
| Diagrama de Control Flow | DCF |
| Story Maps | SM |
| Matriz de Trazabilidad | MT |
| Requerimiento No Funcional | RNF |
| Matriz de Roles y Atribuciones de Operación | RYA |
| Errores | ERR |

En brdx, "NOMBRE SISTEMA" es el código del aplicativo o módulo donde vive el elemento (`RN-AI-…` para una regla de AI que usa el alta de BG). El PDF mezcla formatos en sus ejemplos (`RNF_01`, `RN-PP -001`, `CU-PR-01-…`); brdx aplica siempre el formato del estándar, con número de tres dígitos. El código de los módulos de BG(1) está pendiente de decisión (ver [decisiones/README.md](decisiones/README.md)).

## Secciones

### 1. Información básica

| Sección | Qué exige | Automatización |
|---|---|---|
| 1.1 Control de versiones y documentación | Registrar toda entrega o modificación, con fecha ISO (AAAAMMDD) y versiones secuenciales | Automática: versión, fecha, línea base analizada (repositorio, commit y fecha de extracción) y resumen de cambios desde `brdx diff` |
| 1.2 Resumen ejecutivo de la necesidad | Texto claro sobre el problema, la solución y el valor | Asistida por IA |
| 1.3 Alcance y exclusiones | Lista taxativa de módulos, programas, copybooks y rutinas de Altamira analizados, y las exclusiones tomadas | Automática, desde el manifiesto del perímetro, agrupada por aplicativo; exclusiones y límites aceptados con su motivo |
| 1.4 Stakeholders y roles | Personas involucradas | Manual: datos cargados por el equipo |
| 1.5 Estándar de nomenclatura | IDs jerárquicos con los prefijos de la tabla anterior | Automática, desde el registro de IDs, estables entre corridas |

Columnas de **1.1**: Versión · Fecha (ISO) · Autor y Proveedor · Descripción de cambios / Resumen de Ajustes.

Columnas de **1.4**: Nombre · Cargo / Empresa · Rol.

### 2. Business Process

| Sección | Qué exige | Automatización |
|---|---|---|
| 2.1 Introducción funcional | Por paquete, sistema o proceso: a) objetivo de negocio en lenguaje funcional; b) alcance operativo con disparador (trigger) y resultado final; c) stakeholders; d) mapa de contexto C4 nivel 1 con entradas, proveedores, salidas y clientes; e) interdependencias con otros módulos del core. Debe permitir que un funcional valide que se entiende la operación | Asistida por IA |
| 2.2 Descripción del proceso de negocio | Narrativa detallada en terminología bancaria: a) contexto y propósito operativo; b) flujo de extremo a extremo con etapas (captura, validación, autorización…); c) lógica y políticas en lenguaje natural para todas las reglas, con criterios de aceptación, rechazo o excepción; d) efectos en la situación del cliente o de ICBC. Incluye BPMN 2.0 (o equivalente) y un diagrama swimlane | Asistida por IA |
| 2.3 Diagrama de decisiones | BPMN 2.0 o DMN, visual y jerárquico. Cada nodo identifica los datos de origen que disparan la evaluación; se grafican todos los caminos (felices, alternos y de error); los valores hardcodeados se distinguen visualmente de los parametrizables; las reglas complejas se descomponen en diagrama maestro y subdiagramas; todo termina en acciones finales definidas (por ejemplo, rechazar la transacción). Se complementa con un diccionario de reglas en lenguaje funcional | Automática con revisión |
| 2.4 Escenarios de negocio | Catálogo que cubra la totalidad de las casuísticas, con escenarios positivos y negativos o de excepción | Automática con revisión: un escenario por clase de camino, con valores concretos calculados por Z3 |
| 2.5 Diagrama de jerarquía funcional | Tres niveles: proceso macro, funciones principales y reglas de negocio extraídas | Asistida por IA: nombres de etapa propuestos y confirmados |
| 2.6 Casos de uso funcionales | Disparadores, precondiciones, flujo de eventos y postcondiciones, alineados con las reglas. Diagrama UML de casos de uso con actores, límite del sistema e `include` y `extend` | Asistida por IA |
| 2.7 Diagrama de secuencia | Diagramas UML por caso de uso o proceso, con todas las reglas, validaciones y flujos alternativos | Automática con revisión |
| 2.8 Matriz documental de acciones funcionales disponibles | Catálogo exhaustivo de acciones: inventario de transacciones y procesos, entrada y salida por acción, pre y poscondiciones y clasificación por impacto (registro, modificación, anulación, cierre…) | Automática con revisión |
| 2.9 Mapa funcional de interacciones | Topología de interfaces y dependencias entre el core y sistemas periféricos, canales y reguladores: a) actores (sistemas, no personas); b) interfaces de entrada y salida; c) métodos de comunicación (archivos planos, tablas compartidas, REST/SOAP, colas); d) puntos de integración; y la criticidad de cada interacción | Asistida por IA; los nombres de aplicativos y módulos salen del catálogo de ICBC |
| 2.10 Matriz de especificación de datos de entrada / salida | Por proceso: datos de entrada, validaciones y transformaciones, y productos de salida | Automática con revisión |
| 2.11 Inventario de mensajería y tramas (error handling) | Por mensaje: código de Altamira, texto, causa funcional y acción esperada; no solo errores | Automática con revisión, desde `error_list.xlsx` y los puntos de emisión |
| 2.12 Matriz de trazabilidad integral | Vínculo biunívoco de cada regla de nivel 3 con su programa o rutina, su diagrama de decisión, sus casos de uso y sus escenarios | Automática, desde el registro de evidencia |
| 2.13 Story map | Recorrido del usuario y sus funcionalidades; si no corresponde, justificar por qué | Asistida por IA, desde la navegación entre pantallas BMS |
| 2.14 Matriz de atributos de calidad y restricciones de operación | Requerimientos no funcionales que el negocio exige hoy (seguridad, capacidad, tiempos de respuesta), detectados en el código o en reuniones | Manual: el código aporta controles; tiempos y ventanas salen de operación o de reuniones |
| 2.15 Matriz de roles y atribuciones de operación | Permisos del código traducidos a roles de negocio: facultades y restricciones por perfil | Asistida por IA |
| 2.16 Seguridad y compliance | Aspectos de seguridad y cumplimiento encontrados en el código (MFA, cifrado, auditoría y logging, prevención de fraude) | Asistida por IA |
| 2.17 Glosario funcional | Acrónimos, mnemónicos de campos, tipos de transacción y conceptos financieros, para que cualquier lector interprete las reglas sin ambigüedad | Asistida por IA, desde copybooks, DCLGEN, BMS y catálogos |

**Columnas de las tablas de la sección 2**

| Sección | Columnas (tal cual el PDF) |
|---|---|
| 2.4 | ID y Nombre del escenario · Condiciones Previas · Datos de Entrada (valores específicos que disparan la regla) · Regla de negocio aplicada · Resultado esperado (qué debe devolver el sistema) · Impacto en las interacciones (qué otros sistemas se ven afectados) |
| 2.5 | ID Regla · Nivel 1: Dominio · Nivel 2: Grupo Funcional · Nivel 3: Regla de Negocio |
| 2.6 | ID Caso de Uso · Nombre · Actor Principal · Pre-Cond · Flujo básico (feliz) · Flujos alternos / excepciones · Post Cond · ID Reglas relacionadas |
| 2.8 | Proceso BPMN · Transacción / acción · Input (Entrada de datos) · Lógica de Negocio · Output · Pre / Post condiciones |
| 2.10 | Proceso / Acción · Tipo (E/S) · Fuente / Destino · Campo Técnico · Definición funcional · Transformación / Regla |
| 2.11 | Código de Respuesta · Mensaje del sistema · Descripción funcional · Severidad / Acción · Referencia (programa o rutina que gatilla el mensaje) |
| 2.12 | ID Regla (Nivel 3) · Nombre de la regla · Programa / Rutina Altamira · ID Diagrama de decisión · ID Casos de Uso · ID Escenario de Negocio |
| 2.14 | ID RNF · Categoría · Descripción · Atributo de Calidad |
| 2.15 | ID RYA · Perfil de Negocio (Actor) · Proceso / Acción de Negocio · Facultad / Permiso · Regla de Control (extraída del código) |
| 2.17 | Término o Sigla · Definición Funcional · Contexto en Altamira |

### 3. Risk Control & Safety Requirements

Controles de riesgo y seguridad de cada proceso: puntos de decisión con autorización dual, validaciones de integridad para prevenir fraude o errores, requisitos de auditoría que el código genera hoy. Cada control se asocia a una regla de negocio. Automatización: asistida por IA, desde autorizaciones, validaciones, auditoría y manejo de fallas (`ROLLBACK`, `SYNCPOINT`, ABEND), un registro por regla de nivel 3.

Columnas: ID Regla (Nivel 3) · Control de Autorización (Segregación) · Validación de Integridad · Requisito de Auditoría (Logging) · Comportamiento en Falla.

### 4. Bitácora de gestión y validación

Registro de auditoría de las fuentes: cada diagrama, requerimiento, matriz, mapa y flujo debe estar respaldado por al menos un evento de validación con los responsables o analistas. Automatización: manual, registrada con `brdx validate` (`VAL-NNNN`).

Columnas: Fecha · Interlocutor/es (nombre, apellido y cargo) · Proceso o Diagrama Validado · Tipo de interacción (reunión, workshop, etc.) · Resultado (Validado / No Validado).

### 5. Información adicional

Información funcional relevante que no entró en las secciones anteriores. Automatización: automática (código inalcanzable, duplicados e inconsistencias encontrados en el análisis).

## Resumen de automatización

De las 25 secciones: **11 salen del análisis** sin redacción libre (5 automáticas: 1.1, 1.3, 1.5, 2.12 y 5; 6 automáticas con revisión: 2.3, 2.4, 2.7, 2.8, 2.10 y 2.11), **11 las redacta la IA** sobre evidencia anclada con revisión obligatoria (1.2, 2.1, 2.2, 2.5, 2.6, 2.9, 2.13, 2.15, 2.16, 2.17 y 3) y **3 son manuales** (1.4, 2.14 y 4).

## Diagramas que pide la plantilla

| Sección | Diagrama | Notación |
|---|---|---|
| 2.1 | Mapa de contexto | C4 nivel 1 |
| 2.2 | Proceso de negocio y flujo por responsables | BPMN 2.0 (o equivalente) y swimlane |
| 2.3 | Diagrama de decisiones, maestro y subdiagramas | BPMN 2.0 o DMN |
| 2.5 | Jerarquía funcional de tres niveles | Árbol |
| 2.6 | Casos de uso con `include` y `extend` | UML |
| 2.7 | Secuencia por caso de uso o proceso | UML |
| 2.9 | Mapa funcional de interacciones | Libre (interfaces y dependencias) |
| 2.13 | Story map, si corresponde | Libre |

En brdx se generan con PlantUML (y C4-PlantUML) en el servicio `render`, con el motor Smetana, sin Graphviz.
