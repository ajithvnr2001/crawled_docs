---
url: https://docs.comfy.org/es/development/comfy-router/models/fishaudio/s2-1-pro/code/
title: Usa S2.1 Pro con Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:32.999234+00:00
---

# Usa S2.1 Pro con Comfy Router - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/models/fishaudio/s2-1-pro/code/

## En esta página

Volver arriba

  * Configurar la solicitud
  * Esquema
    * Entrada
    * Salida
  * Ejemplos
    * Salida
  * Antes de lanzar



Fishaudio

# Usa S2.1 Pro con Comfy Router

Copiar páginaCopiar página

Llama a fishaudio/s2.1-pro con Comfy Router: endpoint, forma de la solicitud y respuesta que devuelve Router.

Copiar páginaCopiar página

Referencia de API para `fishaudio/s2.1-pro`, servida por Comfy Router de Fishaudio. **Entrada:** Texto · **Salida:** Audio

## Configurar la solicitud

Crea una clave en [tu espacio de trabajo de Comfy](https://platform.comfy.org/profile/api-keys?onboarding=router) y expórtala como `COMFY_API_KEY`. Para Python, ejecuta `pip install comfy-sdk`. Para TypeScript, ejecuta `npm install @comfyorg/sdk`. cURL usa HTTP directamente. **ID del modelo:** `fishaudio/s2.1-pro` **Endpoint:** `POST https://api.comfy.org/v2/models/fishaudio/s2.1-pro`

Este modelo no tiene un ejemplo de solicitud ejecutable. Construye el cuerpo a partir de la documentación de entrada que aparece abajo y úsalo con el [inicio rápido del Router](https://docs.comfy.org/es/development/comfy-router/quickstart).

## Esquema

### Entrada

chunk_length

integer

Tamaño del segmento de texto para el procesamiento. Alcance 100-300, valor predeterminado 300.

condition_on_previous_chunks

boolean

Usa el audio anterior como contexto para mantener la consistencia de la voz. Valor predeterminado: verdadero.

early_stop_threshold

number

Umbral de detención temprana para el procesamiento por lotes. Alcance 0-1, valor predeterminado 1.

features

string[]

Indicadores opcionales de funciones de TTS con alcance de solicitud que se reenvían tal cual al backend de inferencia.

format

string

Formato del audio de salida: wav, pcm, mp3 u opus. Valor predeterminado: mp3.

latency

string

Compromiso entre latencia y calidad: normal (mejor calidad), balanced (latencia reducida) o low (latencia mínima). Valor predeterminado: normal.

max_new_tokens

integer

Cantidad máxima de tokens de audio a generar por segmento de texto. Valor predeterminado 1024.

min_chunk_length

integer

Cantidad mínima de caracteres antes de dividir en un nuevo segmento. Alcance 0-100, valor predeterminado 50.

mp3_bitrate

integer

Tasa de bits de MP3 en kbps: 64, 128 o 192. Solo aplica cuando el formato es mp3. Valor predeterminado 128.

normalize

boolean

Normaliza el texto para inglés y chino, mejorando la estabilidad con los números. Valor predeterminado: verdadero.

opus_bitrate

integer

Tasa de bits de Opus en bps: -1000 (automática), 24000, 32000, 48000 o 64000. Solo aplica cuando el formato es opus. Valor predeterminado -1000.

prosody

object

Ajustes de velocidad y volumen para la salida de TTS de Fish Audio.

prosody.normalize_loudness

boolean

Normaliza el volumen de salida para obtener un volumen percibido más consistente. Valor predeterminado: verdadero.

prosody.speed

number

Multiplicador de la velocidad del habla. Alcance 0.5-2.0, valor predeterminado 1.0.

prosody.volume

number

Ajuste de volumen en decibelios. 0 = sin cambio. Valor predeterminado 0.

reference_id

string | string[]

ID(s) del modelo de voz de la biblioteca de Fish Audio o de modelos personalizados. Una cadena para síntesis de un solo hablante; un arreglo de IDs de modelos para diálogo con varios hablantes (solo familias S2 y Drama 3), con etiquetas `<|speaker:N|>` en el texto que marcan los cambios de hablante.

repetition_penalty

number

Penalización por repetir patrones de audio. Los valores superiores a 1.0 reducen la repetición. Valor predeterminado 1.2.

sample_rate

integer

Frecuencia de muestreo del audio en Hz. Cuando es null, usa el valor predeterminado del formato (44100 Hz para la mayoría de los formatos, 48000 Hz para opus).

temperature

number

Controla la expresividad. Un valor más alto es más variado, uno más bajo es más consistente. Alcance 0-1, valor predeterminado 0.7.

text

string

requerido

El texto que se convertirá a voz.

top_p

number

Controla la diversidad mediante muestreo por núcleo. Alcance 0-1, valor predeterminado 0.7.

Generado a partir del esquema que Router publica en `GET /v2/models/fishaudio/s2.1-pro/openapi.json`, el mismo documento con el que valida una llamada antes de que la solicitud llegue al proveedor.

### Salida

*/*

string (binary)

Bytes de audio sin procesar. El Content-Type y la codificación siguen el formato solicitado y se reenvían desde Fish Audio. El ejemplo es un marcador de posición para el cuerpo binario, no JSON ni base64.

## Ejemplos

### Salida

Cuerpo binario: bytes sin procesar en lugar de un documento JSON, devuelto como `*/*`, así que no hay un ejemplo JSON que mostrar. El `Content-Type` y la codificación de la respuesta siguen a los de la solicitud, como describe el esquema de Salida anterior.

## Antes de lanzar

Los SDK crean una `Idempotency-Key` y la reutilizan para los reintentos automáticos. Para los reintentos manuales, reutiliza la clave original. Router puede mantener la conexión abierta hasta 10 minutos. Cuando una solicitud falla, Router envía un encabezado de respuesta `X-Comfy-Error-Type` que explica el motivo. Un `422` significa que Router rechazó la entrada antes de llamar al proveedor, y un `413` significa que el cuerpo de la solicitud era más grande de lo que Router acepta. Descarga los recursos generados de inmediato, porque [las URL de resultados pueden caducar](https://docs.comfy.org/es/development/comfy-router/reference#recursos-del-resultado). Cualquier límite de tamaño mencionado en la descripción de un campo más arriba es el límite propio del proveedor para ese campo, citado de la especificación del proveedor. Router aplica un tope aparte al cuerpo completo de la solicitud, con el que cuentan los medios codificados en base64: consulta [tamaño del cuerpo de la solicitud](https://docs.comfy.org/es/development/comfy-router/limitations#los-cuerpos-de-las-solicitudes-tienen-un-l%C3%ADmite). Esta página documenta un modelo socio al que se llama a través de Comfy Router. El mismo paquete `comfy-sdk` / `@comfyorg/sdk` también incluye un segundo cliente, para ejecutar todo un gráfico de flujo de trabajo de ComfyUI en Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, con `client.workflows`, `client.assets` y `client.jobs`. Consulta [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Para consultar el precio de este modelo y cómo se compara con otros modelos, consulta [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Encabezados

Autenticación, idempotencia, IDs de solicitud, agrupaciones de errores, ritmo de reintentos y límites de gasto.

## Uso de la API de Router

Descubrimiento de modelos, errores de validación, reintentos y facturación.

## Limitaciones

Lo que Router no hace hoy y qué usar en su lugar.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/models/fishaudio/s2-1-pro/code.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/models/fishaudio/s2-1-pro/code)

[Recast Pro](https://docs.comfy.org/es/development/comfy-router/models/fal/recast-pro/code)[S3 Pro](https://docs.comfy.org/es/development/comfy-router/models/fishaudio/s3-pro/code)
