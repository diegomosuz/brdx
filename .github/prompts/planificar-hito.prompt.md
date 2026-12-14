---
name: planificar-hito
description: Arma el plan de trabajo detallado de un hito de la fase 0, sin editar archivos
argument-hint: número del hito (1 a 10) y, opcional, en qué parte enfocarse
agent: agent
---

Vas a planificar el **hito ${input:hito:número del hito, de 1 a 10}** de la fase 0 de brdx. En esta etapa **no modifiques ningún archivo**: solo lees y propones.

1. Lee la sección del hito en [docs/plan.md](../../docs/plan.md): objetivo, alcance, entregables, criterios de aceptación y referencias. Comprueba el estado de los hitos de los que depende; si alguno no está cerrado, dilo y explica qué falta.
2. Lee las secciones de [docs/diseno.md](../../docs/diseno.md) y de [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md) que el hito cita, las instrucciones de `.github/instructions/` de las áreas que toca y [docs/decisiones/README.md](../../docs/decisiones/README.md).
3. Revisa el código que ya existe para no duplicar y para respetar lo construido.
4. Propón el plan:
   - Tareas pequeñas y verificables, en orden, cada una con los archivos que crea o cambia, las pruebas que agrega y el criterio de aceptación que cubre.
   - Cómo se verifica cada criterio (comando y resultado esperado).
   - Decisiones que hay que tomar y tu recomendación, con las que dependen de Diego marcadas como tales.
   - Riesgos y supuestos.
   - Qué queda fuera del hito.
5. Señala cualquier punto donde el plan, el diseño y la guía de la CLI se contradigan, y propón cómo resolverlo.

Termina con el plan y espera la confirmación. Para ejecutarlo, el siguiente paso es `/implementar-hito`.
