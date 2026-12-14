---
name: test-verdad-de-base
description: Implementa o amplía una métrica del evaluador que compara una salida de brdx con la verdad de base del repositorio sintético
argument-hint: métrica (inventario, grafo, cierre, despacho, dinamicas, familias, perimetro, reglas, descubrimiento, contraste)
agent: agent
---

Implementa o amplía la métrica **${input:metrica:inventario, grafo, cierre, despacho, dinamicas, familias, perimetro, reglas, descubrimiento o contraste}** del evaluador de brdx.

Sigue `.github/instructions/bench-evaluador.instructions.md` y [docs/sintetico.md](../../docs/sintetico.md).

1. Identifica el archivo de la verdad de base que corresponde (por ejemplo `docs/reference/v2_core_edges.csv` para el grafo o `bg_rule_evidence.csv` y `bg_v2_rule_evidence.csv` para las reglas) y lee sus columnas reales en el clon del sintético (`BRDX_SINTETICO`).
2. Define y documenta en el código la regla de correspondencia: qué cuenta como encontrado, con qué tolerancia de líneas, cómo se mapean los tipos internos de brdx a los de la verdad de base y cómo se tratan los duplicados.
3. Implementa la métrica en `src/brdx_bench/` (nunca en `src/brdx/`): lee la salida de brdx desde la base o desde sus informes, compara y produce precisión, recuperación y la lista de diferencias con archivo y línea.
4. Para precisión, excluye las variantes de carga por ruta usando `scale_inventory.csv` y `scale_extra_inventory.csv`.
5. Cada diferencia se puede revisar contra el código: incluye el fragmento y la ruta en el informe. Si la verdad de base está mal (por ejemplo cita programas inexistentes como BG4D0170), registra el ajuste en `bench/esperados/ajustes.yaml` con motivo y autor, sin tocar la métrica para esconderlo.
6. Pruebas del evaluador con datos pequeños propios (no copies los CSV del sintético a `tests/`), más una prueba marcada `sintetico` que corre la métrica real.
7. Agrega la métrica al informe de `brdx bench` y, si es la primera vez, su valor de referencia en `bench/referencias/`.

Al final, muestra el resultado actual de la métrica y las diferencias más importantes con su causa probable.
