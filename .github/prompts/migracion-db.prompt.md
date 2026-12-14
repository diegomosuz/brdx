---
name: migracion-db
description: Crea una migración de PostgreSQL con su prueba, siguiendo las reglas de esquemas, cola y seguimiento
argument-hint: cambio de esquema que se necesita
agent: agent
---

Crea la migración de PostgreSQL para: **${input:cambio:cambio de esquema que se necesita}**.

Sigue `.github/instructions/db.instructions.md`.

1. Revisa las migraciones existentes en `db/migraciones/` y el esquema actual para no duplicar tablas ni índices.
2. Crea `db/migraciones/NNNN_descripcion.sql` con el siguiente número libre: solo hacia adelante, en una transacción, sin editar migraciones ya publicadas.
3. Ubica cada tabla en su esquema (`nucleo`, `indice`, `analisis`, `reglas`, `fuentes`, `ia`, `seguimiento`, `cola`, `bench`), con claves, restricciones e índices pensados para las consultas que la usan.
4. Si la tabla registra resultados, prevé su relación con el seguimiento (tramo que la produjo) y con las anclas (commit, ruta y líneas) cuando corresponda.
5. Actualiza el código de acceso en `src/brdx/db/` con consultas parametrizadas.
6. Agrega la prueba que aplica la migración sobre una base vacía y sobre la versión anterior con datos de ejemplo, y verifica que `brdx doctor --componente db` informe el esquema nuevo.
