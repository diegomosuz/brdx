# Pruebas

| Carpeta | Qué contiene |
|---|---|
| `unit/` | Pruebas rápidas, sin red, sin Docker y sin el sintético |
| `integracion/` | Varios componentes juntos: PostgreSQL de prueba, servicio parser, servidor falso de modelos |
| `e2e/` | Corridas completas sobre compose con el núcleo del sintético |
| `fallas/` | Inyección de fallas: cada camino termina en un pendiente, nunca en una corrida rota |
| `casos_cobol/` | Paquetes COBOL propios con resultado esperado, para lo que el sintético no cubre |

Marcas de pytest: `sintetico` (necesita el clon), `volumen` (los 60 M de líneas), `docker`, `red` (gateway real) y `lento`. Por defecto corren las pruebas sin marcas especiales; la CI y VS Code excluyen `volumen` y `red`.

- Las pruebas corren en Python 3.14 dentro del contenedor de desarrollo, en Windows y en la VM.
- Nunca se copia la verdad de base del sintético a `tests/`: la mide el evaluador (`src/brdx_bench`).
- Mientras corriges, vuelve a correr solo lo que falló (`pytest --lf`).

Detalle en `.github/instructions/pruebas.instructions.md`.
