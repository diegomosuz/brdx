---
name: revision-trivy
description: Escanea las imágenes con Trivy, analiza los HIGH y CRITICAL y propone correcciones sin exclusiones
argument-hint: imagen o versión a revisar (brdx-py, brdx-jvm, postgres o todas)
agent: agent
---

Revisa con Trivy **${input:alcance:imagen o versión, por ejemplo todas}** de brdx, siguiendo `.github/instructions/seguridad-ci.instructions.md`.

1. Confirma la versión de Trivy fijada en `scripts/` (nunca `latest` ni v0.69.4, v0.69.5 o v0.69.6) y actualiza su base de vulnerabilidades.
2. Construye las imágenes que correspondan para `linux/amd64`, expórtalas con `docker save` y escanéalas como lo hará el banco: `trivy image --input <archivo>.tar --scanners vuln,secret --severity HIGH,CRITICAL --exit-code 1`. Guarda también el informe completo en JSON y en tabla.
3. Escanea los Dockerfiles y el compose con `trivy config`, y el repositorio con `trivy fs --scanners secret`.
4. Para cada HIGH o CRITICAL: paquete, versión instalada, versión corregida, de dónde viene (base, dependencia de Python o de Java, binario) y por qué está en la imagen.
5. Propón la corrección **sin exclusiones**, en este orden: actualizar la dependencia o la base fijada por digest; quitar el componente si no se usa; cambiar de base o de librería. Nunca `.trivyignore`, `--ignore-unfixed`, VEX ni `--skip-*`. Si no hay versión corregida, propone alternativas y dilo explícitamente: la versión no se puede publicar así.
6. Aplica las correcciones acordadas, reconstruye y vuelve a escanear hasta llegar a cero HIGH y CRITICAL.
7. Genera los SBOM (CycloneDX y SPDX) y guarda informes y SBOM en `docs/seguridad/<version>/`, con la versión de Trivy y la fecha de la base.

Al final, muestra una tabla por imagen con los hallazgos antes y después, y los cambios hechos.
