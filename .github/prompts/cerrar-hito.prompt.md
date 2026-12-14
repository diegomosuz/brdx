---
name: cerrar-hito
description: Verifica uno por uno los criterios de aceptación de un hito con evidencia y escribe su informe de cierre
argument-hint: número del hito (1 a 10)
agent: agent
---

Cierra el **hito ${input:hito:número del hito, de 1 a 10}** de la fase 0 de brdx.

1. Lee la sección del hito en [docs/plan.md](../../docs/plan.md) y la definición de terminado común a todos los hitos.
2. Para **cada** criterio de aceptación:
   - ejecuta la verificación (comando, prueba, métrica del evaluador o revisión de un archivo);
   - registra la evidencia concreta: comando, salida resumida, cifras y rutas de los informes;
   - marca el resultado: cumplido, no cumplido o cumplido con observaciones.
   No marques un criterio como cumplido sin evidencia ejecutada en esta sesión o un informe con fecha.
3. Verifica la definición de terminado: `ruff`, `mypy --strict`, `pytest`, Trivy sin HIGH ni CRITICAL y sin exclusiones si cambiaron imágenes o dependencias, ningún secreto ni URL interna en el repositorio, documentación y `CHANGELOG.md` al día.
4. Escribe `docs/hitos/hito-NN.md` (con el número en dos dígitos) con: fecha, resumen, tabla de criterios con su evidencia, métricas contra la verdad de base, decisiones tomadas, pendientes y riesgos que pasan al siguiente hito.
5. Actualiza el estado del hito en `docs/plan.md` y el registro de avance.
6. Si algún criterio no se cumple, no cierres el hito: lista lo que falta y propón cómo resolverlo.
