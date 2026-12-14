# Paquete de versión para el SFTP

Estructura del paquete que se publica en el SFTP con cada versión (hito 10). Solo se publica si Trivy da cero HIGH y cero CRITICAL sin exclusiones.

```text
brdx-vX.Y.Z/
├── imagenes/              brdx-py, brdx-jvm y PostgreSQL exportadas con docker save
├── docker-compose.yml     imágenes por tag y digest
├── brdx-run.sh            equivalente con docker run, por si no hay docker compose v2
├── migraciones/           migraciones de base de datos
├── config-ejemplo/        configuración de ejemplo para el banco, sin secretos
├── brdx-preflight.sh      verificación del servidor antes de instalar
├── bench/                 repositorio sintético, verdad de base y referencia de la versión, para brdx bench
├── sbom/                  CycloneDX y SPDX de cada imagen
├── trivy/                 informes con la versión de Trivy y la fecha de su base
├── firmas/                firmas de las imágenes, si el banco las pide
├── NOTAS_DE_VERSION.md
└── SHA256SUMS             sumas de todos los archivos
```

Los paquetes generados no se versionan (`entrega/paquetes/` está en `.gitignore`). Ningún paquete contiene código ni datos del banco.
