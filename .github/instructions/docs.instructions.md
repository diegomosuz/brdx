---
name: Documentación
description: Estilo y reglas para la documentación del proyecto (plan, decisiones, informes de hito, README)
applyTo: "docs/**/*.md, **/README.md, CHANGELOG.md"
---

# Documentación

- Español neutro, tratando al lector de «tú», sin voseo ni regionalismos. Frases completas, claras y breves; tablas cuando ayudan a comparar.
- `docs/diseno.md` y `docs/brdx-cli-modulos.md` son copias de los documentos oficiales: no los reescribas salvo pedido explícito. Si algo tiene que cambiar, regístralo en `docs/decisiones/` y avísalo.
- `docs/plan.md` es el estado vivo de la fase 0: al cerrar una tarea marca el criterio, agrega la evidencia (comando, resultado, archivo) y actualiza el estado del hito.
- Decisiones en `docs/decisiones/` con la plantilla `0000-plantilla.md`: contexto, opciones, decisión, consecuencias y fecha; las pendientes quedan listadas en `docs/decisiones/README.md`.
- Informe de cierre de cada hito en `docs/hitos/hito-NN.md`, con cada criterio de aceptación y su evidencia.
- `CHANGELOG.md` con el formato de Keep a Changelog, en español.
- Nunca incluyas secretos, URLs internas, hostnames ni código del banco. Las cifras del sintético se citan como del sintético, no como del banco.
