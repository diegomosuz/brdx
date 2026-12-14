---
name: Pruebas
description: Organización, marcas y reglas de las pruebas de brdx, incluidas las de inyección de fallas
applyTo: "tests/**"
---

# Pruebas

## Organización

| Carpeta | Qué va |
|---|---|
| `tests/unit/` | Pruebas rápidas, sin red, sin Docker y sin el repositorio sintético; fixtures pequeños escritos a mano |
| `tests/integracion/` | Varios componentes juntos: PostgreSQL de prueba, servicio parser, servidor falso de modelos |
| `tests/e2e/` | Corridas completas sobre compose con el núcleo del sintético |
| `tests/fallas/` | Inyección de fallas: cada camino de falla termina en pendiente, nunca en una corrida rota |
| `tests/casos_cobol/` | Paquetes COBOL propios con su resultado esperado (ver sus instrucciones) |

## Marcas de pytest

- `sintetico`: necesita el repositorio sintético; toma la ruta de `BRDX_SINTETICO` y se salta con un motivo claro si no está.
- `volumen`: indexa los 60 M de líneas; solo a pedido y en la VM.
- `docker`: necesita los servicios de compose.
- `red`: llama al gateway real de modelos; solo a pedido, nunca en la CI por defecto.
- `lento`: más de 30 segundos.

Por defecto corren las pruebas sin marcas. Mientras corriges, vuelve a correr solo lo que falló (`pytest --lf` o el nodo puntual).

## Reglas

- Las pruebas son deterministas: sin dependencia del reloj (inyecta la fecha), del orden de `set` ni de la red.
- Nunca copies la verdad de base del sintético (`docs/reference/*.csv`) a `tests/`: el evaluador (`src/brdx_bench`) la lee del repositorio sintético. Las pruebas del extractor usan fixtures propios.
- Las salidas esperadas (golden) van en carpetas `esperado/` junto a la prueba, se generan de forma determinista y solo se actualizan a propósito, explicando el cambio en el commit.
- Cubre rutas con paréntesis y espacios (`BA(1)`), archivos con CRLF, archivos en EBCDIC y nombres de 8 caracteres fuera del patrón.
- Toda opción de la CLI tiene prueba de valor inválido (código 2) y toda clave de configuración, de valor inválido (código 5).
- Los modelos se prueban con el servidor falso compatible con OpenAI; ver `.github/instructions/ia.instructions.md`.

## Inyección de fallas

Cada paso del pipeline tiene al menos una prueba en `tests/fallas/` que fuerza una falla y comprueba que:

1. la corrida termina (`con-pendientes`, código 3), no con error;
2. el pendiente tiene categoría, causa, evidencia, impacto, acción y reproducción;
3. el informe de cobertura se genera y el BRD sale como borrador;
4. el seguimiento registra la falla en la tarea correcta.

Fallas mínimas a cubrir: el parser se cae o devuelve basura, un copybook falta, un archivo no se decodifica, una llamada dinámica no se resuelve, el gateway devuelve 429, 500 o tarda demasiado, el modelo responde JSON inválido o en inglés, falta una fuente complementaria, el servicio render falla, y la base o el repositorio no se pueden leer (este último caso pasa a `en-pausa`, código 4, y se retoma con `--reanudar`).
