# Decisiones

Registro de las decisiones del proyecto. Las nuevas se escriben como un archivo por decisión (`NNNN-titulo-corto.md`, a partir de [0000-plantilla.md](0000-plantilla.md)) y se agregan a la tabla que corresponda. Una decisión no se borra: si cambia, la nueva la reemplaza y la vieja queda marcada.

Quien decide el alcance, el costo, la seguridad o lo que se entrega al banco es Diego. Copilot puede proponer y redactar una decisión, pero no darla por aceptada.

## Tomadas

| ID | Decisión | Fecha | Origen |
|---|---|---|---|
| D-01 | Diseño totalmente nuevo, sin basarse en herramientas ni sesiones anteriores | 2026-12-13 | Diego |
| D-02 | Un BRD por funcionalidad, en español y en `.docx`, para negocio y funcional de ICBC; validan los analistas y los funcionales expertos de cada aplicativo; cobertura alta | 2026-12 | Diego |
| D-03 | Alcance transversal: se siguen las dependencias en otros aplicativos y se extraen todas sus reglas. Los IDs de regla llevan el código del aplicativo donde vive la regla | 2026-12 | Diego |
| D-04 | Plantilla Word reconstruida desde el PDF de ICBC. El BRD sale por la laptop del líder técnico hacia un repositorio de archivos | 2026-12 | Diego |
| D-05 | Nunca falla: la corrida llega al final, el BRD sale como borrador si faltan compuertas y siempre hay informe de cobertura con lo necesario para corregir en desarrollo y volver a ejecutar | 2026-12 | Diego |
| D-06 | Los diagnósticos y los fragmentos de código necesarios pueden salir del servidor del banco en el paquete de mejora | 2026-12-14 | Diego |
| D-07 | Un parser COBOL principal, elegido en la fase 0; el otro solo como respaldo si la medición lo justifica | 2026-12 | Diego |
| D-08 | Seguimiento de todo el pipeline, de la funcionalidad al BRD, solo dentro del servidor, sin herramientas externas | 2026-12-14 | Diego y respuesta del banco |
| D-09 | Conexión a modelos agnóstica por perfiles: `pwc` (gateway de GenAI compatible con OpenAI) y `banco` (LiteLLM). Las URLs reales solo en variables y secretos, nunca en el repositorio | 2026-12 | Diego |
| D-10 | Python 3.14 para todo el proyecto | 2026-12-14 | Diego |
| D-11 | Descubrimiento de funcionalidades por aplicativo antes de extraer, con el procedimiento pedido por el banco (exploración, descubrimiento, contraste, validación, extracción y BRD) | 2026-12-14 | Diego y pedido del banco |
| D-12 | Trivy: cero HIGH y cero CRITICAL, sin exclusiones (propuesta de PwC mientras el banco no defina su política) | 2026-12-14 | Diego |
| D-13 | Imágenes `linux/amd64` (x86_64), con desarrollo compatible con Windows y Docker Desktop | 2026-12-14 | Diego |
| D-14 | Base de pruebas: el repositorio sintético v2, en el GHE de PwC (`pwc-ar-adv-ai/mainframe-legacy-code`), con BG como verdad de base | 2026-12-14 | Diego |
| D-15 | Kit de Copilot en `.github/` (instrucciones, instrucciones por área, prompts y agentes), sin `AGENTS.md` para no duplicar reglas | 2026-12-14 | Kit inicial |
| D-16 | El sintético se clona al lado del repositorio y se monta en solo lectura; no es submódulo | 2026-12-14 | Kit inicial |
| D-17 | El evaluador vive aislado en `src/brdx_bench` y el extractor nunca lo importa | 2026-12-14 | Kit inicial |
| D-18 | Identificadores del dominio en español sin tildes ni ñ; términos técnicos generales en inglés | 2026-12-14 | Kit inicial |

## Pendientes

| ID | Tema | Opciones | Se necesita en | Mientras tanto |
|---|---|---|---|---|
| P-01 | Código del ID de las reglas que viven en un módulo de BG(1) (BL, BO, BP, BQ, BX, PQ, YY) | Código del módulo (`RN-PQ-…`, recomendado) o de la madre (`RN-BG-…`) | Hito 7 | `codigo_id` en `config/aplicativos.yaml`; los documentos usan el código del módulo |
| P-02 | Parser COBOL principal y respaldo | ProLeap o el motor de Che4z | Hito 2 | Contrato propio del servicio `parser` |
| P-03 | Imágenes base | Para Python, candidata Docker Hardened Images (Python 3.14, Debian 13); JRE y PostgreSQL a elegir | Hito 1 | Elegir las que salgan limpias en Trivy y documentar origen y digest |
| P-04 | Gestor de dependencias y lock con hashes | `uv` (propuesto) u otro | Hito 1 | — |
| P-05 | Versiones de Java y PostgreSQL | LTS de Java que pidan los parsers; PostgreSQL vigente con imagen limpia | Hitos 1 y 2 | — |
| P-06 | Modelos del gateway de PwC por alias | Al menos dos familias; DeepSeek no está en PwC | Hito 4 | Alias de ejemplo en `config/modelos.yaml` |
| P-07 | CI en el GHE de PwC | GitHub Actions con runners de la organización, o scripts a mano | Hito 1 | Scripts en `scripts/` |
| P-08 | Umbral de precisión de las reglas | Propuesta 95 % | Piloto (fase 3) | `umbrales.yaml` con la propuesta |
| P-09 | Firma de imágenes | cosign u otra, solo si el banco la pide | Hito 10 | — |
| P-10 | Nombre definitivo de la aplicación | `brdx` es provisional | Antes de v0.1 | `brdx` |

## Supuestos sobre el banco

El banco respondió las consultas de diseño en forma parcial y final: no habrá más instancias de consulta. Lo desconocido es un supuesto configurable con degradación controlada. El detalle está en [diseno.md](../diseno.md), sección "Supuestos y puntos sin confirmar". Lo más relevante para la fase 0:

- Nomenclatura de programas: posiciones 1 y 2 para el sistema o módulo, 3 y 4 para el tipo (1C, 2C, 3C, 4C, 7C, 9C). Solo apoyo: manda el código.
- Despacho, despachadores centrales y llamadas dinámicas: desconocidos. CSD, DDL completo y definiciones VSAM no confirmados.
- COBOL 4.2 mayoritario y 6.x; PL/I, Assembler, Easytrieve, REXX y PROCs externos desconocidos; codificación desconocida.
- Modelos: LiteLLM con DeepSeek como principal previsto; capacidades sin confirmar.
- Infraestructura: SUSE, 16 vCPU, 64 GB, 2 TB NVMe, Docker. Versiones, rootless y permisos se miden con `brdx-preflight`.
- Control-M sin extracción; Jobtrack histórico ofrecido; catálogo de tablas corporativas y documentación de funcionalidades ofrecidos.
