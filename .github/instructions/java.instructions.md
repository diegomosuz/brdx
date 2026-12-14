---
name: Java de brdx-jvm
description: Convenciones para los servicios Java de la imagen brdx-jvm (parser COBOL, render PlantUML y comparativa de parsers)
applyTo: "jvm/**"
---

# Java en brdx-jvm

Java existe solo dentro de la imagen `brdx-jvm`, con dos comandos de entrada: `parser` y `render`. Todo lo demás es Python.

## Versión y construcción

- Java LTS (21 por defecto; 25 si el parser elegido o el escaneo de Trivy lo favorecen). La versión se fija en el hito 1 y queda en `docs/decisiones/`.
- Maven multimódulo en `jvm/` (`parser`, `render`, `comparativa`), versiones de plugins y dependencias fijadas, construcción reproducible y sumas de verificación de los artefactos descargados.
- La imagen final no lleva JDK, Maven ni Graphviz: un JRE recortado con `jlink` (módulos calculados con `jdeps`), los JAR necesarios y fuentes con acentos para los diagramas.
- Mínimas dependencias: cada una suma superficie para Trivy. Para HTTP usa el servidor del JDK (`com.sun.net.httpserver`), sin frameworks web. Para JSON, una sola librería.

## Servicio `parser`

- Recibe un programa (ruta en `/repo`, montado en solo lectura, o contenido) con sus copybooks ya resueltos por el índice, y devuelve la **representación intermedia** en JSON, conforme al JSON Schema que exporta `src/brdx/ri/` (ese esquema es el contrato; versiónalo y valídalo en pruebas de contrato).
- Nunca se cae por un programa: devuelve la RI parcial con los **huecos de parseo** (construcción, línea, mensaje del parser, regla de la gramática) y, si el programa falla entero, un indicador para que el worker use el escáner léxico tolerante.
- Cada respuesta incluye tiempos y errores, para que el worker que llamó los registre en el seguimiento.
- Tolera el dialecto: formato fijo con columnas 73-80, nivel 78, COPY REPLACING, EXEC SQL y EXEC CICS, COBOL 4.2 y 6.x. Lo que el parser no soporta se aísla como hueco, no se descarta el programa.
- El parser principal se elige en el hito 2 (ProLeap o el motor de Che4z COBOL Language Support) y queda detrás de una interfaz propia, para poder sumar el otro como respaldo solo si la medición lo justifica.

## Servicio `render`

- Recibe fuente PlantUML y devuelve PNG o SVG. Usa el motor **Smetana** (`!pragma layout smetana`), sin Graphviz.
- Perfil de seguridad de PlantUML restringido: sin `!include` de URLs ni lectura de archivos fuera de lo permitido.
- Límites de tamaño y de tiempo por diagrama; un diagrama que falla devuelve un error descriptivo, nunca tumba el servicio.

## Operación

- Logs JSON a stdout; banderas de memoria acordes a los límites del compose (`-XX:MaxRAMPercentage`), sin `-Xmx` fijo.
- `/salud` para el healthcheck, que se invoca con el propio runtime (no hay curl en la imagen).
- Usuario sin privilegios y sistema de archivos de solo lectura, salvo un `tmpfs` para temporales.

## Pruebas

- JUnit 5. Pruebas de contrato de la RI contra el JSON Schema exportado por Python.
- RI esperada (golden) para los paquetes de `tests/casos_cobol/` y para programas del núcleo del sintético (por ejemplo BG1C0000, BG2C0010 y BG7C0010).
- `comparativa/` mide ambos parsers con el mismo corpus y el mismo arnés; sus resultados alimentan el ADR del hito 2.
