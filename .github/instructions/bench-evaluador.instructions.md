---
name: Banco de pruebas y evaluador
description: Cómo se mide brdx contra la verdad de base del repositorio sintético, sin contaminar al extractor
applyTo: "bench/**, src/brdx_bench/**"
---

# Banco de pruebas y evaluador

Referencias: "Repositorio sintético para desarrollo" y "Medición de la calidad" en [docs/diseno.md](../../docs/diseno.md); sección 3.4 (`brdx bench`) de [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md); [docs/sintetico.md](../../docs/sintetico.md).

## Aislamiento

- El evaluador (`src/brdx_bench`) es el **único** código que lee la verdad de base del sintético (`docs/reference/`, `docs/02_BG_CUENTAS_GROUND_TRUTH*.md`). Corre el extractor como caja negra y compara sus salidas.
- `brdx` nunca importa `brdx_bench` (hay una prueba de importaciones). Nada de la verdad de base se copia a `config/`, a los prompts ni a las pruebas del extractor.
- El bench corre en un esquema separado de la base (`bench`), sin mezclarse con el índice ni con las reglas de un repositorio real.

## Verdad de base disponible (repositorio sintético v2)

| Archivo | Contenido | Métrica |
|---|---|---|
| `docs/reference/v2_core_edges.csv` | 6.634 aristas del núcleo con `source,target,type,source_path,line,detail` | Grafo, arista por arista |
| `docs/reference/dependencies.csv` | 1.608 dependencias tipificadas de los servicios originales (anexo v1) | Grafo |
| `docs/reference/bg_transitive_program_dependencies.csv` | 944 filas `root,direction,target,distance_class` para 81 raíces de BG | Cierre y perímetro |
| `docs/reference/bg_rule_evidence.csv` | 239 evidencias `case,program,line_start,line_end,kind,condition_or_sql,error` (kind `COBOL_IF` o `SQL`) | Reglas de los servicios originales |
| `docs/reference/bg_v2_rule_evidence.csv` | 492 evidencias `program,path,line,evidence,provenance` | Reglas de los casos nuevos |
| `docs/reference/cases.csv` | 83 operaciones (`app,key,transaction,service,validator,dao,write,terminal,title`); BG tiene 29: 26 con transacción y 3 internas | Descubrimiento |
| `docs/reference/batch_schedule.csv` | 27 jobs (`app,key,job,program,depends_on,description`); BG tiene 6 | Descubrimiento y orden batch |
| `docs/reference/bg_v2_cases.csv` | 13 casos nuevos `case_id,title,entry,dependency_path,expected_behavior` | Descubrimiento y perímetro |
| `docs/reference/scale_inventory.csv` y `scale_extra_inventory.csv` | 39.822 variantes y 564 harness batch, con ruta, líneas, SHA-256 y destinos | Exclusión por ruta y familias |
| `docs/reference/volume_by_application.json`, `file_inventory.csv` | Volumen por aplicativo y huellas de archivos | Inventario |

## Métricas

- **Inventario**: carpetas, programas, copybooks, JCL, BMS y líneas por aplicativo contra las cifras del sintético.
- **Grafo**: aristas encontradas por tipo, comparando `(origen, destino, tipo, archivo, línea)` con un mapeo explícito de los tipos internos del índice a los de la verdad de base.
- **Cierre y perímetro**: programas del perímetro propuesto contra el cierre de cada caso; precisión y recuperación.
- **Reglas**: una evidencia cuenta como encontrada si una regla o decisión extraída del mismo programa tiene anclas que se solapan con sus líneas; además, precisión sobre una muestra revisada.
- **Descubrimiento**: los 48 casos de BG (29 operaciones, 6 batch, 13 nuevos) encontrados, puntos de entrada asignados o descartados con motivo, y 0 variantes como funcionalidad.
- **Contraste**: catálogos simulados generados desde la lista de casos con alteraciones conocidas (funcionalidad quitada, renombrada con sinónimos, unida, separada y una inexistente); cada alteración tiene que caer en su categoría (`coincide`, `parcial`, `solo-catalogo`, `solo-codigo`).
- **Índice a volumen**: tiempo, memoria y disco sobre los 60 M de líneas, con proyección al servidor del banco (16 vCPU, 64 GB, NVMe).

## Precisión vs volumen

Para medir precisión, excluye las variantes de carga **por ruta**, usando las rutas que listan `scale_inventory.csv` y `scale_extra_inventory.csv` (no excluyas carpetas enteras). Para medir volumen, el índice procesa todo.

## Errores conocidos del sintético

El sintético se generó con IA y puede tener errores: su documentación cita programas de persistencia que no existen (`BG4D0170` y `BG4D0250`). Antes de contar una diferencia como falla del extractor, revísala contra el código. Las correcciones a la verdad de base van en `bench/esperados/ajustes.yaml`, cada una con archivo, líneas, motivo y autor; nunca se corrigen en silencio.

## Escenarios

- **Sin fuentes** (simula el banco): DDL y CSD dentro de `src/` ignorados, sin `deployment/` ni `scheduler_fixture/`.
- **Con fuentes**: DDL, CSD, VSAM, planificación vigente simulada y Jobtrack histórico registrados con `brdx sources add`.
- **Fuentes en conflicto**: la planificación vigente y la histórica no coinciden a propósito; el resultado tiene que preferir la vigente y declarar la diferencia.

## Informes y referencias

- `brdx bench` escribe `informe_bench.xlsx` y `.json` con métricas, diferencias contra la referencia, tokens y tiempos.
- La referencia de cada versión y perfil vive en `bench/referencias/<version>/<perfil>.json`. Una caída de cobertura, precisión o rendimiento frente a la referencia impide publicar la versión.
- El bench y su referencia viajan con cada versión para repetirse en el banco con DeepSeek.
