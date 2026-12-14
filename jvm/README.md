# Componentes Java (`brdx-jvm`)

Java solo existe dentro de la imagen `brdx-jvm`. El resto de la aplicación es Python 3.14.

| Carpeta | Contenido | Hito |
|---|---|---|
| `parser/` | Servicio de parseo COBOL: recibe un programa y el acceso a sus copybooks y devuelve la representación intermedia en JSON, con un contrato propio y versionado | 2 y 3 |
| `render/` | Servicio de diagramas: PlantUML con C4-PlantUML y el motor Smetana, sin Graphviz; devuelve PNG y SVG | 1 (salud) y 8 |
| `comparativa/` | Arnés de la comparativa entre ProLeap y el motor de Che4z | 2 |

Reglas (detalle en `.github/instructions/java.instructions.md`): versión LTS de Java que pidan los parsers, herramienta de construcción a decidir en el hito 2, dependencias fijadas, JRE recortado con jlink y Trivy sin HIGH ni CRITICAL.
