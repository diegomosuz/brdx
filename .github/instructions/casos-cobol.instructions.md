---
name: Paquetes COBOL de prueba
description: Cómo escribir paquetes COBOL propios con resultado esperado para las construcciones que el sintético no cubre
applyTo: "tests/casos_cobol/**"
---

# Paquetes COBOL de prueba

El sintético v2 no trae REDEFINES, OCCURS, niveles 88, COPY REPLACING, PERFORM THRU, ALTER, XCTL, START, GO TO intenso, llamadas dinámicas que no se resuelven con un literal, transacciones declaradas en comentarios ni archivos en EBCDIC. Esos casos se prueban con paquetes propios.

## Prioridad

1. GO TO intenso (el banco confirmó sistemas antiguos que lo usan), incluidos saltos hacia atrás y PERFORM THRU sobre rangos con GO TO.
2. Sintaxis propia de COBOL 6.x junto a la de 4.2.
3. Transacciones declaradas en comentarios de cabecera, incluido un comentario desactualizado que contradice al código.
4. Despachador central: un programa con muchas llamadas dinámicas y una tabla en memoria de nombres de programa.
5. Archivos en EBCDIC (cp037 y cp284) y con caracteres acentuados.
6. ALTER, REDEFINES, OCCURS (con DEPENDING ON), niveles 88 con varios valores y rangos, COPY REPLACING, XCTL, START y RETURN TRANSID.
7. Llamada dinámica irresoluble: nombre que sale de una tabla DB2 o de una tabla corporativa.

## Forma de un paquete

```text
tests/casos_cobol/NN-nombre-de-la-construccion/
├── README.md        qué construcción prueba, qué regla del lenguaje aplica y qué se espera
├── repo/            mini repositorio con la misma estructura que el real
│   └── XX/src/cobol_artifacts/{programs,copybooks}/...
└── esperado.yaml    hechos esperados: párrafos, aristas de control, decisiones, efectos,
                     llamadas y su resolución, despacho y confianza, codificación, huecos
```

## Reglas

- Nombres y literales neutros (aplicativo `XX`, `YY`, programas `XX2C0001`): nunca código del banco ni copias del sintético.
- Formato fijo correcto: columnas 1-6, indicador en la 7, código en 8-72; incluye variantes con y sin numeración en 73-80.
- Cada hecho de `esperado.yaml` se justifica en el README con la regla del lenguaje (IBM Enterprise COBOL Language Reference) o del comportamiento CICS o DB2 que lo respalda.
- Los archivos en EBCDIC se guardan como binarios (`.ebc`), con la página de códigos declarada en el README; `.gitattributes` los marca como binarios.
- Las regresiones que llegan del banco entran como `tests/casos_cobol/regresiones/PEN-<APP>-NNNN/` con la reproducción anonimizada del paquete de mejora: misma estructura sintáctica, nombres y literales neutros.
- Los paquetes se usan en la comparativa de parsers (hito 2), en el índice (hito 3) y en el análisis (hito 5); cada uno declara en su README en qué etapas se mide.
