---
name: prompt-modelo
description: Crea o ajusta un prompt versionado para los modelos (config/prompts) con su esquema de salida, pruebas y medición en el bench
argument-hint: tarea del modelo (interpretar regla, clasificar decisión, describir funcionalidad, normalizar catálogo, proponer correspondencia, verificar fidelidad, redactar narrativa)
agent: agent
---

Crea o ajusta el prompt de la tarea **${input:tarea:tarea del modelo}** siguiendo `.github/instructions/ia.instructions.md`.

1. Define o revisa el **esquema de salida** (modelo pydantic en `src/brdx/ia/` o en el módulo que lo usa): campos, tipos, valores permitidos y la lista de líneas citadas, que deben pertenecer al paquete de evidencia.
2. Define el **paquete de evidencia** de entrada: qué datos entran, en qué orden y con qué límite de tamaño según la ficha del modelo (ventana conservadora si no se conoce).
3. Escribe el prompt en `config/prompts/<tarea>/<version>.md` con encabezado YAML (`tarea`, `version`, `familia`, `esquema`, `descripcion`), en español, con instrucciones concretas, la regla de responder solo en español, la regla de citar solo líneas del paquete y uno o dos ejemplos sintéticos (nunca código del banco).
4. Si cambias un prompt existente, sube su versión; no edites la versión publicada.
5. Pruebas con el servidor falso de modelos: respuesta válida, JSON inválido, otro idioma, citas fuera del paquete y los tres niveles de salida estructurada.
6. Mide el cambio con `brdx bench --conjunto extraccion --casos bg_open,BG-V2-01` (o los casos que correspondan) contra la referencia y muestra la diferencia. Si la calidad baja, no lo adoptes.
