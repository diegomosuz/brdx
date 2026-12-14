# Paquete `brdx`

Aplicación Python 3.14 que corre en las imágenes `brdx-py` (servicios `cli` y `worker`). La CLI solo encola y muestra; el trabajo pesado lo hacen los workers, el parser y el render.

| Subpaquete | Responsabilidad | Hito |
|---|---|---|
| `cli/` | Comandos Typer, opciones globales, salida de consola y JSON, códigos de salida. Sin lógica de negocio | 1 en adelante |
| `worker/` | Proceso del worker: toma tareas de la cola, las ejecuta aisladas y registra el resultado | 1 |
| `nucleo/` | Configuración y su huella, rutas, registro de IDs, pendientes y sus categorías, errores, códigos de salida, logs JSON | 1 |
| `cola/` | Cola de tareas en PostgreSQL, reintentos y puntos de control | 1 |
| `seguimiento/` | Corridas, pasos, tareas y eventos de punta a punta; `status`, `track`, `logs`, `cancel` | 1 y 9 |
| `db/` | Conexión (psycopg 3), migraciones y acceso a datos | 1 |
| `repo/` | `brdx sync`: copia, verificación de commit y árbol, lectura del repositorio analizado | 3 |
| `indice/` | Inventario, codificación, grafo, despacho por capas, llamadas dinámicas, familias de variantes y salud del parseo | 3 |
| `ri/` | Modelo de la representación intermedia y su serialización | 3 |
| `fuentes/` | `brdx sources` y lectores de fuentes complementarias (DDL, CSD, Control-M, Jobtrack, catálogos y valores TC) | 3 |
| `analisis/` | Flujo de control y de datos, condiciones, efectos, origen de valores, clasificación y Z3 | 5 |
| `ia/` | Adaptador de modelos, perfiles, fichas, salida estructurada, caché, control de carga y carga de prompts | 4 |
| `descubrimiento/` | `brdx discover`, `compare`, `review` y `show` | 6 |
| `perimetro/` | `brdx scope`, manifiesto y política de frontera | 7 |
| `extraccion/` | Paquetes de evidencia, interpretación, consolidación, jerarquía y artefactos derivados | 7 |
| `verificacion/` | Métricas, compuertas, controles de calidad, cobertura y pedidos al banco | 8 |
| `brd/` | Modelo del BRD, plantilla Word, diagramas, `brdx build` y versiones | 8 |
| `revision/` | Libros de revisión por aplicativo y `brdx validate` | 9 |
| `mejora/` | `brdx improve export` y `brdx diff` | 9 |
| `clientes/` | Clientes de los servicios `parser` y `render` | 2 y 8 |
| `informes/` | Escritura de informes en `.xlsx`, `.json` y `.md` | 3 en adelante |

Reglas: tipado completo con `mypy --strict`, nunca falla (toda falla termina en un pendiente), determinista, sin red salvo Git y el gateway, y nunca importa `brdx_bench`. Detalle en `.github/instructions/python.instructions.md`.
