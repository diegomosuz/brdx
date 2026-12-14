# Prompts versionados

Los prompts para los modelos viven aquí, nunca dentro del código. Se montan como configuración, así que en el banco se pueden ajustar sin una imagen nueva ni otro escaneo de Trivy.

## Estructura

```text
config/prompts/
└── <tarea>/
    ├── v1.md                 versión por defecto
    └── v1.<familia>.md       variante para una familia de modelo, si hace falta
```

Cada archivo empieza con un encabezado YAML:

```yaml
---
tarea: interpretar-regla        # nombre de la tarea
version: 1
familia: todas                  # o la familia de modelo de la variante
esquema: ReglaInterpretada      # modelo pydantic que valida la salida
descripcion: Traduce una decisión con su evidencia a una regla de negocio en español
---
```

## Reglas

- Un cambio de prompt sube su versión y se mide con el banco de pruebas antes de adoptarlo (`/prompt-modelo`, `/medir-bench`).
- La salida siempre se valida con su esquema; el prompt no debe depender de tool calling ni de embeddings.
- Todo texto generado va en español neutro. El prompt lo pide de forma explícita y el adaptador lo verifica.
- Nunca incluyas en un prompt respuestas de la verdad de base del sintético, código real del banco ni secretos.
- La versión del prompt forma parte de la clave de caché y queda registrada en el seguimiento de cada llamada.

Las tareas se crean a partir del hito 4 (`docs/plan.md`).
