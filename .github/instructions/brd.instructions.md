---
name: BRD en Word, diagramas y entregables
description: Cómo se arma el modelo del BRD, la plantilla Word de ICBC, los diagramas PlantUML y el paquete de entrega
applyTo: "src/brdx/brd/**, src/brdx/informes/**, plantillas/**"
---

# BRD, diagramas y entregables

Referencias: "Mapeo a la plantilla BRD", "Generación del Word y ciclo de revisión" y "Trazabilidad y evidencias" en [docs/diseno.md](../../docs/diseno.md); sección 8.1 de [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md); [docs/plantilla-brd.md](../../docs/plantilla-brd.md); PDF original en `plantillas/fuente/`.

## Del modelo al documento

1. `brdx build` arma primero un **modelo del BRD** (pydantic) con reglas, flujos, escenarios, matrices y diagramas, cada elemento con sus anclas. Ningún texto llega al Word sin pasar por ese modelo.
2. La plantilla Word se reconstruye desde el PDF de ICBC (no hay Word original): estilos, portada, encabezado "Xintiandi – Business Requirements Document (BRD)", pie con número de página, índice y numeración de secciones. La reconstrucción se valida página por página contra el PDF antes del piloto.
3. El documento se llena con **docxtpl** (Jinja dentro del Word) y con **python-docx** para las tablas grandes. El índice queda marcado para actualizarse al abrir el archivo.
4. Los anexos xlsx se generan con **openpyxl**: trazabilidad con anclas completas (ruta, líneas y commit), cobertura, pedidos al banco, revisión.

## Las 25 secciones

- Respeta la numeración y los títulos de la plantilla (1.1 a 1.5, 2.1 a 2.17, 3, 4 y 5) y las columnas mínimas de cada tabla que lista `docs/plantilla-brd.md`. Puedes agregar columnas que den valor; no quites las mínimas.
- Automatización por sección según la tabla "Mapeo a la plantilla BRD" del diseño: 11 salen del análisis sin redacción libre (automáticas o automáticas con revisión), 11 las redacta la IA sobre evidencia anclada con revisión obligatoria y 3 son manuales (1.4, 2.14 y 4). Las manuales salen con un marcador visible para completar.
- 1.1 usa fechas ISO `AAAAMMDD`, como pide la plantilla, y registra la línea base (repositorio, commit y fecha de extracción) y la corrida que generó cada versión.
- 1.3 es la lista taxativa del manifiesto del perímetro, agrupada por aplicativo, con exclusiones y límites aceptados con su motivo.

## Nomenclatura de IDs

- Formato `[PREFIJO]-[SISTEMA]-[Número]-[Descripción]`, por ejemplo `RN-BG-012-EdadMinimaTitular` o `CU-BG-001-AltaCuenta`. Prefijos de la plantilla: CU, RN, DPN, MFI, DJF, DD, ESC, DCF, SM, MT, RNF, RYA y ERR. FUN identifica la unidad de entrega (un BRD).
- El sistema es el aplicativo o módulo **donde vive** el elemento (la regla de KYC de AI es `RN-AI-…` aunque aparezca en el BRD de BG), tomado de `codigo_id` en `config/aplicativos.yaml`. Para los módulos de BG(1) la decisión está pendiente: no lo fijes en el código.
- Los números salen del registro de IDs por huella del elemento; nunca se reutilizan.

## Borrador y cobertura

Si alguna compuerta no se cumple, el BRD sale como **borrador**: lo dicen la portada, el encabezado y el control de versiones (1.1), la primera página muestra la cobertura, y cada pendiente queda marcado en el texto con su ID y listado en la sección 5. Un BRD en borrador nunca puede parecer definitivo.

## Lenguaje

- Cuerpo en español funcional, para el área de negocio: sin nombres COBOL fuera de las referencias al glosario (2.17) y a la matriz de trazabilidad (2.12). Un verificador lo comprueba.
- Las narrativas de 2.1 y 2.2 citan los IDs de las reglas que describen.

## Diagramas

| Sección | Fuente generada | Render |
|---|---|---|
| 2.1 Contexto C4 nivel 1 | C4-PlantUML | servicio `render` |
| 2.2 Proceso y swimlane | Actividades con carriles, más un `.bpmn` editable | servicio `render` |
| 2.3 Decisiones | Tablas DMN en Word y árboles PlantUML, más un `.dmn` editable | Word y servicio `render` |
| 2.5 Jerarquía funcional | WBS de tres niveles | servicio `render` |
| 2.6 Casos de uso | UML de casos de uso con include y extend | servicio `render` |
| 2.7 Secuencia | UML de secuencia | servicio `render` |
| 2.9 Mapa de interacciones | Componentes | servicio `render` |

- PlantUML con el motor Smetana, sin Graphviz. Un diagrama que supera un tamaño legible se divide en maestro y subdiagramas (2.3 lo exige).
- Los valores fijos en el código se distinguen visualmente de los parametrizables en los diagramas de decisión.
- Las fuentes (`.puml`, `.bpmn`, `.dmn`) viajan en un anexo para que se puedan editar.

## Paquete de entrega

Un paquete por corrida con el BRD, los anexos, las fuentes de los diagramas, el informe de cobertura, la lista de pedidos al banco, el informe de corrida y un archivo de sumas SHA-256 verificable con `sha256sum -c` en Linux y `Get-FileHash` en Windows.

## Pruebas

- Genera el docx desde un modelo de prueba y vuelve a abrirlo con python-docx para comprobar secciones, títulos, tablas y columnas mínimas; compara la estructura, no los bytes.
- Prueba el modo borrador (portada, encabezado, 1.1, primera página, marcas y sección 5).
- Prueba que un diagrama inválido no corta el build: queda un pendiente y el BRD sale con el marcador del diagrama faltante.
