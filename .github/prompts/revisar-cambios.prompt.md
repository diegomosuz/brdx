---
name: revisar-cambios
description: Revisa los cambios pendientes contra las reglas no negociables, el diseño, la guía de la CLI y el plan, sin editar archivos
argument-hint: alcance opcional (por defecto, los cambios sin commit)
agent: agent
---

Revisa los cambios **${input:alcance:alcance, por defecto los cambios sin commit}** de brdx. En esta revisión **no edites archivos**: solo informa.

Comprueba, con archivo y línea en cada hallazgo:

1. **Reglas no negociables** de `.github/copilot-instructions.md`: Python 3.14, compose, sin red en ejecución, nunca falla, Trivy sin exclusiones, BRD en español, determinista primero, evidencia, configuración en vez de código, adaptador agnóstico, secretos, perfil `pwc`, aislamiento de la verdad de base, reproducibilidad.
2. **Guía de la CLI**: nombres, opciones, valores, salidas y códigos de salida idénticos a `docs/brdx-cli-modulos.md`.
3. **Plan**: que el cambio corresponda al hito en curso y que sus criterios queden verificados.
4. **Calidad**: tipado, pruebas (incluidas las de fallas), determinismo, rendimiento a 60 M de líneas, rutas con paréntesis, LF, mensajes en español neutro.
5. **Seguridad**: secretos, URLs internas, código del banco, dependencias sin evaluar, imágenes sin digest, scripts con `shell=True` o sin tiempo límite.

Clasifica cada hallazgo como bloqueante, importante o menor, explica por qué y propón la corrección. Termina con un veredicto: listo para commit, listo con observaciones o no listo.
