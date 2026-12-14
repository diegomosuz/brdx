---
name: medir-bench
description: Corre el banco de pruebas sintético, compara con la referencia de la versión y explica las diferencias
argument-hint: conjunto (extraccion, descubrimiento, contraste, indice o todo) y casos opcionales
agent: agent
---

Corre el banco de pruebas de brdx para **${input:conjunto:extraccion, descubrimiento, contraste, indice o todo}** y analiza el resultado.

1. Verifica el entorno: servicios de compose arriba, `brdx doctor` en OK, sintético sincronizado al commit de referencia (ver [docs/sintetico.md](../../docs/sintetico.md)) y perfil `pwc`.
2. Ejecuta `brdx bench` con el conjunto pedido (y `--casos` si se indicaron), comparando con la referencia de la versión (`bench/referencias/`).
3. Resume las métricas en una tabla: referencia, resultado y diferencia.
4. Para cada métrica que baja, busca la causa: revisa las diferencias contra el código del sintético, los pendientes de la corrida, los cambios recientes (`git log`) y los cambios de prompts o de modelos.
5. Distingue fallas del extractor de errores de la verdad de base (registrados en `bench/esperados/ajustes.yaml`).
6. Propón correcciones ordenadas por impacto. Si la caída es por un cambio intencional y aceptado, propón actualizar la referencia y explica por qué.

No actualices la referencia sin confirmación del usuario.
