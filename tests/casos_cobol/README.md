# Paquetes COBOL propios

Casos con su resultado esperado para las construcciones que el repositorio sintético no trae. Se crean con `/caso-cobol`.

```text
tests/casos_cobol/
├── NN-nombre-de-la-construccion/
│   ├── README.md        qué prueba y por qué, con la regla del lenguaje que respalda cada hecho esperado
│   ├── repo/            mini repositorio con la misma estructura que el real (<APP>/src/...)
│   └── esperado.yaml    hechos esperados: párrafos, aristas de control, decisiones, efectos, llamadas, pendientes
└── regresiones/
    └── PEN-<APP>-NNNN/  reproducción anonimizada de un pendiente que llegó del banco
```

Prioridad de creación (lo que el banco confirmó o dejó abierto y el sintético no cubre):

1. `GO TO` intenso y `PERFORM THRU`, incluido `ALTER`.
2. Sintaxis propia de COBOL 6.x.
3. Transacciones declaradas en comentarios.
4. Despachador central con tabla de despacho.
5. Archivos en EBCDIC u otra página de códigos.
6. `REDEFINES`, `OCCURS` y niveles 88.
7. `COPY REPLACING`.
8. `XCTL`, `START` y `RETURN TRANSID`.
9. Llamada dinámica que no se resuelve con un literal.
10. Programa corrupto y copybook ausente (para la robustez del índice).

Todo el código es inventado: nunca se copia código real del banco ni del sintético con nombres reales del banco.
