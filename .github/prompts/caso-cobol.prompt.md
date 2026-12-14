---
name: caso-cobol
description: Crea un paquete COBOL propio con resultado esperado para una construcción que el sintético no cubre
argument-hint: construcción, por ejemplo "GO TO intenso", "PERFORM THRU", "COPY REPLACING", "EBCDIC cp284"
agent: agent
---

Crea un paquete de prueba en `tests/casos_cobol/` para la construcción **${input:construccion:construcción COBOL, CICS, DB2 o de codificación}**, siguiendo `.github/instructions/casos-cobol.instructions.md`.

1. Elige el siguiente número libre y un nombre descriptivo (`NN-go-to-intenso`).
2. Escribe un mini repositorio en `repo/` con la estructura real (`XX/src/cobol_artifacts/programs/`, `copybooks/`, y BMS o JCL si hacen falta), nombres y literales neutros, formato fijo correcto y, si aplica, numeración en las columnas 73-80. Nunca uses código del banco ni copies programas del sintético.
3. Haz que el programa ejercite la construcción en sus variantes relevantes (por ejemplo, para GO TO: saltos hacia adelante y hacia atrás, GO TO DEPENDING ON, salida de un PERFORM THRU y código inalcanzable).
4. Escribe `esperado.yaml` con los hechos que el índice y el análisis tienen que producir: párrafos, aristas de control, decisiones con sus líneas, efectos, llamadas y su resolución, despacho y confianza, codificación y huecos esperados.
5. En el `README.md` del paquete explica la construcción, justifica cada hecho esperado con la regla del lenguaje o del comportamiento de CICS o DB2, y declara en qué etapas se mide (comparativa de parsers, índice, análisis).
6. Agrega la prueba que corre el paquete y compara con `esperado.yaml`. Si hoy no pasa porque la funcionalidad no existe todavía, márcala como `xfail` con el hito que la resuelve.
