---
name: revisar-nunca-falla
description: Audita el código en busca de caminos que puedan cortar una corrida en vez de registrar un pendiente
argument-hint: carpeta o módulo a revisar (por defecto src/brdx)
agent: agent
---

Audita **${input:alcance:carpeta o módulo, por ejemplo src/brdx/indice}** contra el principio "nunca falla, siempre informa" (regla 4 de `.github/copilot-instructions.md` y patrón de `.github/instructions/python.instructions.md`).

Busca y lista, con archivo y línea:

1. Excepciones que pueden escapar de la frontera de una tarea y cortar la corrida o el worker.
2. `except Exception` o `except:` fuera de la frontera de una tarea, o que tragan errores sin registrar un pendiente.
3. `sys.exit`, `os._exit`, `raise SystemExit` o `assert` usados para control de flujo fuera del punto de entrada de la CLI.
4. Pendientes registrados sin alguno de sus campos (categoría, causa, evidencia, impacto, acción, reproducción).
5. Resultados escritos sin su evento de seguimiento en la misma transacción.
6. Pasos que no se ejecutan si uno anterior falló, en especial el informe de cobertura y el BRD.
7. Llamadas a modelos, al parser, al render o a Git sin tiempo límite ni reintentos.
8. Lugares donde un problema del código analizado o de un modelo termina con código 1 en vez de 3.

Ordena los hallazgos por gravedad, propón la corrección de cada uno y, cuando confirme el usuario, aplícalas con una prueba en `tests/fallas/` por cada camino corregido.
