---
name: nueva-dependencia
description: "Evalúa una dependencia nueva (Python o Java) antes de agregarla: Python 3.14, licencia, mantenimiento, Trivy e impacto en la imagen"
argument-hint: nombre del paquete y para qué se necesita
agent: agent
---

Evalúa si conviene agregar **${input:paquete:nombre del paquete y para qué se necesita}** a brdx.

1. ¿Hace falta? Busca primero si la biblioteca estándar de Python 3.14, el JDK o una dependencia que ya tenemos resuelve lo mismo. Cada dependencia suma superficie para Trivy.
2. Para Python, verifica que publique **ruedas para CPython 3.14 en manylinux x86_64** (sin compilar en la imagen), que no requiera Alpine ni la variante sin GIL, y qué librerías nativas trae dentro de la rueda.
3. Revisa licencia (compatible con la entrega al banco), mantenimiento (últimas versiones, issues de seguridad), dependencias transitivas y si envía telemetría (debe poder desactivarse).
4. Comprueba que no necesite red en ejecución ni descargue modelos, datos o binarios al usarse.
5. Agrégala en una rama de trabajo con versión fijada y hash en el lock, construye la imagen y escanéala con Trivy: tiene que seguir en cero HIGH y CRITICAL sin exclusiones.
6. Mide el impacto en el tamaño de la imagen y en el tiempo de arranque.
7. Registra la decisión en `docs/decisiones/` (o en la tabla de dependencias de `docs/decisiones/README.md`) con el motivo, la alternativa descartada y el resultado de Trivy.

Si algún punto no se cumple, recomienda no agregarla y propón alternativas.
