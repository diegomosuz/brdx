---
name: PostgreSQL, cola y seguimiento
description: Migraciones, esquemas, cola de tareas, seguimiento de corridas y registro de IDs en PostgreSQL
applyTo: "db/**, src/brdx/db/**, src/brdx/cola/**, src/brdx/seguimiento/**"
---

# PostgreSQL

PostgreSQL es la única base: grafo, reglas, evidencias, cola de tareas, caché de IA, auditoría, fuentes registradas y eventos de seguimiento. No agregues Redis, colas externas ni bases de grafos.

## Migraciones

- Archivos SQL en `db/migraciones/` con nombre `NNNN_descripcion.sql` (`0001_esquema_inicial.sql`), solo hacia adelante, cada una en una transacción y con su registro en una tabla de versión de esquema.
- Una migración nunca se edita después de publicada: los cambios van en una nueva.
- En el banco se respalda la base antes de migrar; volver atrás es cambiar de versión en el compose con la base respaldada. `brdx doctor --componente db` informa la versión del esquema y las migraciones pendientes.
- Cada migración tiene una prueba que la aplica sobre una base vacía y sobre la versión anterior con datos.

## Esquemas sugeridos

`nucleo` (corridas, pasos, tareas, pendientes, registro de IDs), `indice` (archivos, programas, aristas, despacho, familias), `analisis` (decisiones, efectos, origen de valores), `reglas` (reglas, escenarios, casos de uso, evidencias, revisiones), `fuentes`, `ia` (caché y fichas de modelos), `seguimiento` (tramos y eventos), `cola` y `bench` (separado del resto).

## Cola de tareas

- Tabla de tareas con estado, intentos, plazo de arriendo y latido; los workers toman tareas con `SELECT ... FOR UPDATE SKIP LOCKED`.
- Tareas idempotentes: reintentar una tarea no duplica resultados. Los pasos guardan puntos de control para retomar con `--reanudar` después de un corte.
- Una tarea que agota sus intentos no bloquea la corrida: termina con pendiente.

## Seguimiento

- Modelo de tramos: corrida → paso → tarea → llamada a modelo, cada uno con identificador de traza y de tramo al estilo OpenTelemetry y el de su padre; artefactos con su hash y el paso que los generó; intervenciones humanas (confirmaciones, libros importados, validaciones).
- Los eventos solo se agregan (nunca se actualizan ni se borran salvo por retención) y se escriben **en la misma transacción** que el resultado que registran.
- Retención: el resumen de cada corrida se conserva siempre; el detalle, lo que fije `brdx.yaml`.

## Registro de IDs

- Único para todo el repositorio analizado. Asigna el número de cada elemento a partir de su huella (condición normalizada, efecto y anclas); una corrida nueva conserva los IDs; un elemento nuevo recibe un número nuevo y uno retirado conserva el suyo como retirado. Nunca se reutilizan números.

## Consultas

- Siempre parametrizadas con psycopg 3; identificadores dinámicos con `psycopg.sql`.
- Cargas masivas con `COPY`; índices pensados para las consultas del grafo y del perímetro; mide antes de optimizar.
- Búsqueda de texto con el texto completo de PostgreSQL (configuración `spanish`), sin embeddings.
- Solo las extensiones que trae la imagen elegida y que se usan.
