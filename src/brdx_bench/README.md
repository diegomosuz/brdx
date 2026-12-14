# Evaluador (`brdx_bench`)

Mide brdx contra la verdad de base del repositorio sintético. Es el **único** código que lee `docs/` del sintético, y la aplicación nunca lo importa (una prueba de importaciones lo verifica).

- Corre el extractor como caja negra y compara sus salidas con la verdad de base: inventario, grafo, despacho, familias, descubrimiento, contraste, perímetro, reglas y rendimiento.
- Lee la verdad de base del clon del sintético (montado en `/fuente/sintetico`), nunca de copias dentro de este repositorio.
- Excluye las variantes de carga por ruta (listas de `scale_inventory.csv` y `scale_extra_inventory.csv`) solo para medir precisión funcional.
- Las diferencias explicadas por errores de la verdad de base se registran en `bench/esperados/ajustes.yaml`, con su justificación.
- En desarrollo se usa como comando (por ejemplo `python -m brdx_bench indice`); en el hito 10 se empaqueta como `brdx bench`.

Detalle en `.github/instructions/bench-evaluador.instructions.md` y en `docs/sintetico.md`.
