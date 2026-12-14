---
name: diagnosticar-pendiente
description: Diagnostica un pendiente del informe de cobertura o del paquete de mejora, lo reproduce con un caso anonimizado y lo corrige
argument-hint: ID del pendiente (PEN-XX-NNNN) o ruta del paquete de mejora
agent: agent
---

Diagnostica y corrige el pendiente **${input:pendiente:ID del pendiente o ruta del paquete de mejora}**.

1. Lee el pendiente: categoría, causa técnica, impacto, acción sugerida, reproducción (comando y versiones) e historial. Trabaja con la **reproducción anonimizada**; no copies fragmentos reales del banco a este repositorio, a las pruebas ni al chat.
2. Decide quién lo resuelve según su categoría (apéndice A.2 de la guía de la CLI): desarrollo, configuración en el banco, información del banco o revisión funcional. Si se resuelve con configuración (sinónimos, convenciones, resoluciones, página de códigos, prompts, umbrales, alias), propón el cambio de configuración y no toques el código.
3. Si es de desarrollo, reprodúcelo primero: crea `tests/casos_cobol/regresiones/<ID>/` con la reproducción y su resultado esperado, y comprueba que la prueba falla.
4. Corrige la causa raíz, no el síntoma; no agregues casos especiales por nombre de programa.
5. Verifica que la prueba de regresión pase, que no se rompa nada más y que el bench no baje.
6. Estima cuánto sube la cobertura al resolverlo y deja la nota para el informe de la versión (`CHANGELOG.md`).
