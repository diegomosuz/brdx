---
name: comparativa-parsers
description: Arma y corre la comparativa ProLeap vs Che4z del hito 2 y redacta el ADR con la elección del parser principal
argument-hint: parte a trabajar (arnés, corpus, métricas, informe o ADR)
agent: agent
---

Trabaja en la comparativa de parsers del **hito 2** (ver [docs/plan.md](../../docs/plan.md)), en la parte: **${input:parte:arnés, corpus, métricas, informe o ADR}**.

Contexto: el diseño propone comparar [ProLeap](https://github.com/uwol/proleap-cobol-parser) con el motor de [Che4z COBOL Language Support](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol) (que también usa cobol-rekt). Uno queda como principal; el otro entra como respaldo solo si recupera programas que el principal no parsea.

1. **Arnés** (`jvm/comparativa/`): corre ambos parsers con la misma entrada (programa más copybooks resueltos por miembro en todo el repositorio) y registra por programa: éxito, huecos (construcción, línea, mensaje), tiempo, memoria y qué información devuelve para la representación intermedia (párrafos, flujo de control, referencias a datos, EXEC SQL, EXEC CICS).
2. **Corpus**: el núcleo del sintético (370 programas); una muestra de las variantes de carga que cubra todas las formas estructurales y todos los aplicativos; los paquetes de `tests/casos_cobol/` (GO TO intenso, PERFORM THRU, ALTER, REDEFINES, OCCURS, 88, COPY REPLACING, XCTL, START, COBOL 6.x, nivel 78, columnas 73-80); y un corpus público con licencia abierta como AWS CardDemo (Apache 2.0), descargado en la VM fuera del repositorio y fijado a un commit.
3. **Métricas**: porcentaje de programas sin errores, huecos por construcción, tolerancia al dialecto, COPY entre aplicativos y REPLACING, calidad de lo que devuelve para la RI, tiempo y memoria por 1.000 líneas con proyección a 60 M de líneas, versión de Java requerida, licencia, actividad del proyecto y resultado de Trivy de una imagen mínima con cada parser.
4. **Informe**: tabla por parser, por construcción y por aplicativo, con los programas que solo uno de los dos parsea.
5. **ADR** en `docs/decisiones/`: decisión, datos que la respaldan, condición medida para sumar el otro como respaldo y consecuencias para el hito 3.

No elijas por preferencia: la decisión sale de los datos del informe.
