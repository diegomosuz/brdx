---
name: implementar-hito
description: Implementa un hito (o una parte) de la fase 0 en pasos pequeños, con pruebas y evidencia contra sus criterios de aceptación
argument-hint: número del hito (1 a 10) y, opcional, la tarea o parte por la que empezar
agent: agent
---

Implementa el **hito ${input:hito:número del hito, de 1 a 10}** de la fase 0 de brdx, siguiendo [docs/plan.md](../../docs/plan.md) y respetando todas las reglas de [.github/copilot-instructions.md](../copilot-instructions.md).

## Antes de escribir código

1. Lee la sección del hito en el plan y las referencias que cita del diseño y de la guía de la CLI. Si ya hay un plan acordado en esta conversación, úsalo; si no, arma una lista de tareas pequeñas y muéstrala antes de empezar.
2. Comprueba qué existe en el repositorio y qué hitos anteriores están cerrados.
3. Lleva una lista de tareas visible y actualízala a medida que avanzas.

## Para cada tarea

1. Implementa el cambio mínimo que la resuelve, con el idioma, el tipado y las convenciones del área.
2. Escribe las pruebas junto con el código: unitarias, de integración si cruza componentes y de inyección de fallas si agrega un camino que puede fallar.
3. Verifica: `ruff`, `mypy --strict` y `pytest` (solo lo que corresponde mientras corriges). Si cambiaste una imagen o una dependencia, corre Trivy como indica `/revision-trivy`.
4. Si la tarea toca un criterio medible contra la verdad de base, ejecuta la métrica del evaluador y guarda el resultado.
5. Si tomas una decisión que no estaba en el plan, regístrala en `docs/decisiones/`.

## Reglas para este trabajo

- No te adelantes a hitos posteriores: si algo hace falta antes de tiempo, deja una interfaz mínima y anótalo en el plan.
- No hardcodees nada del sintético para pasar la verdad de base; si una métrica no da, investiga la causa y repórtala.
- Si un paso necesita una decisión de Diego (alcance, costo, seguridad, algo irreversible), detente y pregunta.
- Comandos de terminal que funcionen en PowerShell y en bash, de a uno.

## Al terminar (o al cortar en una parte del hito)

1. Actualiza `docs/plan.md`: marca los criterios cumplidos con su evidencia (comando, resultado o archivo) y el estado del hito.
2. Actualiza `CHANGELOG.md` y la documentación que cambió.
3. Resume en el chat: qué quedó hecho, qué criterios faltan, qué decisiones o riesgos aparecieron y cuál es el siguiente paso. Si el hito quedó completo, sugiere `/cerrar-hito`.
