# Informes de cierre de hito

Cada hito cerrado deja aquí `hito-NN.md` (por ejemplo `hito-01.md`), escrito con `/cerrar-hito`. El hito 2 deja además `hito-02-comparativa.md` con la comparativa de parsers.

Contenido de cada informe:

1. Resumen: qué se construyó y en qué estado queda.
2. Criterios de aceptación, uno por uno, con su evidencia: comando ejecutado, resultado o archivo.
3. Métricas contra la verdad de base, si el hito las tiene, y la explicación de cada diferencia.
4. Seguridad: resultado de Trivy y SBOM, si cambió alguna imagen (los informes completos van en `docs/seguridad/`).
5. Decisiones tomadas (con enlace a `docs/decisiones/`) y riesgos que quedan.
6. Lo que queda para hitos posteriores.
