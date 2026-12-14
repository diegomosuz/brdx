---
name: Adaptador de modelos y prompts
description: Reglas para la capa de IA (adaptador compatible con OpenAI, perfiles, fichas, salida estructurada, caché) y para los prompts versionados
applyTo: "src/brdx/ia/**, config/prompts/**"
---

# Capa de IA

Referencias: "Conexión a modelos y capa de IA" e "Interpretación funcional con IA" en [docs/diseno.md](../../docs/diseno.md); sección 3.3 (`brdx models probe`) de [docs/brdx-cli-modulos.md](../../docs/brdx-cli-modulos.md).

## Principios

- La IA no decide hechos: traduce a lenguaje funcional, clasifica lo que los patrones no resuelven, agrupa y nombra, siempre sobre un **paquete de evidencia acotado** (condición normalizada, fragmento con líneas, definición de campos, efecto con su texto de `error_list.xlsx`, glosario acumulado). La unidad de trabajo es una decisión o una candidata, no un programa.
- La respuesta cita las líneas en las que se apoya, y esas líneas tienen que pertenecer al paquete; si no, la respuesta se rechaza.
- La calidad no puede depender de tener un modelo fuerte ni de una ventana grande.

## Adaptador

- Un solo adaptador con el SDK oficial de OpenAI para Python, con `base_url` y clave del perfil activo (`config/modelos.yaml`). Perfiles `pwc` (gateway de GenAI de PwC, en desarrollo) y `banco` (LiteLLM del banco). La clave se lee del archivo del secreto de Docker (`/run/secrets/llm_api_key`), nunca de la configuración ni de variables con el valor.
- Cliente HTTP con la CA interna opcional (`red.ca_bundle`), proxy, tiempo límite y sin reintentos automáticos del SDK: los reintentos los hace el adaptador, con espera creciente, para registrar cada intento.
- Nada de tool calling, embeddings, streaming obligatorio ni la librería de LiteLLM. No envíes parámetros que la ficha del modelo dice que no acepta (por ejemplo `temperature` en algunos modelos de razonamiento).
- Alias por tarea: `clasificador`, `redactor` y `verificador`. Lo ideal es que el verificador sea de otra familia que el redactor; si no la hay, cambia el prompt y el formato de la verificación.
- Control de carga: concurrencia que arranca baja y sube mientras no haya rechazos ni latencias altas; cuota de tokens por corrida; ante 429, 5xx o tiempo agotado, reintentos y después pendiente `falla-externa`, sin cortar la corrida.
- Guardia de perfil: con `pwc` solo se acepta el repositorio sintético; cualquier otro termina con código 5 antes de enviar nada.

## Salida estructurada en tres niveles

1. `response_format` con JSON Schema (`type: json_schema`), si la ficha dice que lo soporta.
2. Modo JSON (`type: json_object`), si no.
3. Esquema en el prompt y extracción del JSON de la respuesta (quitando bloques de código y razonamiento).

En los tres niveles la respuesta se valida localmente con pydantic. Si no valida, un reintento con el error de validación; si vuelve a fallar, pendiente `falla-ia` y el elemento va a revisión.

## Modelos de razonamiento y modelos del banco

- Si el modelo devuelve razonamiento aparte (`reasoning_content` en el mensaje o bloques `<think>...</think>` en el texto, como los de tipo DeepSeek), sepáralo antes de validar el JSON y guárdalo en el seguimiento.
- En el banco el modelo principal previsto es DeepSeek vía LiteLLM y el gateway de PwC no lo ofrece: diseña y prueba con al menos dos familias de PwC y deja los ajustes por familia como configuración (variantes de prompt), no como código.

## Ficha del modelo (`brdx models probe`)

Campos: `ventana_contexto`, `salida_maxima`, `json_schema`, `modo_json`, `nivel_salida_estructurada`, `acepta_temperatura`, `razonamiento_separado`, `latencia_p50`, `latencia_p95`, `concurrencia_sostenible`, `espanol`, y `tool_calling` y `embeddings` solo informativos. Los datos salen de `/model/info` si el gateway lo ofrece (LiteLLM), si no de la configuración, y si la ventana no se conoce, de un valor conservador configurable. El adaptador usa la ficha vigente para el tamaño de los paquetes, la concurrencia inicial, el presupuesto de tokens y los parámetros que omite.

## Idioma

Todo texto generado se verifica en español con una heurística determinista. Si aparece otro idioma, un reintento con la instrucción reforzada; si persiste, revisión.

## Caché y reproducibilidad

- Clave de caché: SHA-256 de alias, modelo y versión, versión del prompt, huella del paquete de evidencia y parámetros. Repetir una corrida no consume cuota y da el mismo resultado aunque el modelo ignore la temperatura 0.
- Cada llamada queda en el seguimiento: perfil, gateway, alias, modelo, versión del prompt, huella del paquete, prompt y respuesta, tokens, latencia, reintentos, uso de caché y resultado de las validaciones (esquema, idioma, verificador).

## Prompts versionados (`config/prompts/`)

- Nunca escribas prompts dentro del código: viven en `config/prompts/<tarea>/<version>.md`, con encabezado YAML (`tarea`, `version`, `familia`, `esquema`, `descripcion`) y variantes por familia de modelo cuando hace falta. Se montan como configuración y se ajustan en el banco sin imagen nueva.
- Escríbelos en español, con instrucciones concretas, el esquema de salida, uno o dos ejemplos sintéticos (nunca código del banco) y la regla de citar solo líneas del paquete.
- Cada cambio de prompt sube su versión y se mide con `brdx bench --conjunto extraccion` antes de adoptarlo.

## Pruebas

- Nunca llames al gateway real en pruebas unitarias. Usa el servidor falso compatible con OpenAI de `tests/` que puede simular: sin JSON Schema, solo modo JSON, razonamiento separado, `temperature` rechazada, respuesta en inglés, JSON inválido, citas fuera del paquete, 429, 500 y tiempo agotado.
- Las pruebas contra el gateway de PwC llevan la marca `red` y solo corren a pedido; nunca registran la URL ni la clave.
