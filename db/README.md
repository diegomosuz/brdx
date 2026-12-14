# Base de datos

PostgreSQL guarda el índice, el grafo, las reglas, las evidencias, la cola de tareas, la caché de IA, las fuentes registradas, el seguimiento y el espacio separado del banco de pruebas. No hay otros servicios de datos (ni Redis, ni bases de grafos, ni colas externas).

## Migraciones

- Archivos en `db/migraciones/` con nombre `NNNN_descripcion.sql` (por ejemplo `0001_esquemas_base.sql`), aplicadas en orden y una sola vez.
- Una migración publicada no se edita: se corrige con otra.
- Cada migración tiene su prueba (`/migracion-db`) y es reversible con un respaldo previo: antes de migrar en el banco se respalda la base.
- `brdx doctor --componente db` informa la versión del esquema y las migraciones pendientes.

## Esquemas previstos

| Esquema | Contenido |
|---|---|
| `nucleo` | Registro de IDs, corridas, configuración y su huella |
| `cola` | Tareas, reintentos y puntos de control (`FOR UPDATE SKIP LOCKED`) |
| `seguimiento` | Pasos, tareas, eventos y llamadas a modelos |
| `indice` | Inventario, representación intermedia, grafo, despacho y familias |
| `analisis` | Decisiones, efectos, orígenes y clasificación por programa y commit |
| `reglas` | Reglas, jerarquía, casos de uso, escenarios y evidencias |
| `fuentes` | Fuentes complementarias registradas |
| `ia` | Caché de llamadas y fichas de modelos |
| `bench` | Espacio separado del banco de pruebas, sin mezclarse con el resto |

El detalle de cada esquema se define en el hito que lo necesita.
