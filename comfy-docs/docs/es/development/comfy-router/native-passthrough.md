---
url: https://docs.comfy.org/es/development/comfy-router/native-passthrough/
title: Pass-through nativo (Kling) - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:35.746753+00:00
---

# Pass-through nativo (Kling) - ComfyUI

> Source: https://docs.comfy.org/es/development/comfy-router/native-passthrough/

## En esta página

Volver arriba

  * Qué ofrece hoy
  * Mismos controles, mismo precio
  * Enviar y consultar
  * Límites



Router API

# Pass-through nativo (Kling)

Copiar páginaCopiar página

Llama a Kling 4.0 a través de Comfy Router con la forma de solicitud y respuesta propia de Kling, como alternativa opcional a /v2/models.

Copiar páginaCopiar página

La API documentada de Comfy Router es `/v2/models/{provider}/{model}`: una sola forma de solicitud para todos los modelos, con las rutas propias de cola, estado y resultados de Router. Sin embargo, algunas integraciones ya están escritas contra la API propia de un proveedor y prefieren conservar esa forma de solicitud y respuesta. Para ellas, Router ofrece un pass-through nativo **opcional** en `/v2/native/`: envías el cuerpo de solicitud propio del proveedor y recibes la respuesta de tarea propia del proveedor. El pass-through es una alternativa, no un reemplazo. Si estás empezando desde cero, usa [`/v2/models`](https://docs.comfy.org/es/development/comfy-router/quickstart); la [página del modelo Kling 4.0](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-0/code) muestra esa forma.

## Qué ofrece hoy

Operación| Ruta  
---|---  
Kling 4.0 texto a video| `POST /v2/native/kling/text-to-video/kling-4.0`  
Kling 4.0 imagen a video| `POST /v2/native/kling/image-to-video/kling-4.0`  
Kling 4.0 omni-video| `POST /v2/native/kling/omni-video/kling-4.0`  
Consultar el estado de una tarea| `GET /v2/native/kling/tasks?task_ids=<id>`  
  
El cuerpo de cada solicitud usa la forma de solicitud propia de Kling 4.0, y el envío responde con la respuesta de creación de tarea de Kling. El contrato completo está en la [Referencia de la API del Router](https://docs.comfy.org/es/development/comfy-router/reference).

## Mismos controles, mismo precio

Una llamada nativa no es una vía alternativa. Acepta las mismas credenciales que otras llamadas de Router (`X-API-Key: comfyui-...` o `Authorization: Bearer ...`), ejecuta los mismos controles de contenido, límites por llamador y ranuras de concurrencia, y consume del mismo saldo de créditos del espacio de trabajo. Se factura al mismo precio de lista de Kling 4.0 Router que la llamada equivalente a `/v2/models/kling/kling-4.0`; consulta los [precios de Router](https://docs.comfy.org/es/development/comfy-router/pricing). Los errores que genera el pass-through antes de que la llamada llegue a Kling (límites por llamador, un cuerpo no compatible, un espacio de trabajo donde no está habilitado) se devuelven en el sobre de error habitual de Router, con la categoría en `X-Comfy-Error-Type`. Algunas comprobaciones ocurren antes del propio pass-through: credenciales faltantes o no válidas, disponibilidad del proveedor y gobernanza de proveedores del espacio de trabajo. Esas comprobaciones responden con un cuerpo de error genérico (un campo `message` o un objeto `error`) y sin `X-Comfy-Error-Type`, así que debes basarte en el estado HTTP cuando ese encabezado no esté presente. Una vez que la llamada llega a Kling, la respuesta de Kling se devuelve con la forma propia de Kling, incluidos los errores: un error de Kling, como un `429` o un `5xx`, conserva el cuerpo de error de Kling (`code`, `message`, `request_id`) y no tiene `X-Comfy-Error-Type`. Una consulta de sondeo de una tarea que tu cuenta no envió responde `404` con el cuerpo de error genérico.

## Enviar y consultar

  1. Envía con `POST` un cuerpo de Kling 4.0 como `application/json` a una de las tres rutas de envío. Otros tipos de contenido se rechazan con `415`.
  2. Lee el id de la tarea, `data.id`, de la respuesta.
  3. Consulta `GET /v2/native/kling/tasks?task_ids=<id>` hasta que la tarea finalice. Una tarea enviada aquí solo se puede consultar aquí, por la cuenta que la envió.
  4. Cuando una consulta devuelve la tarea como Finalizado, el encabezado de respuesta `X-Comfy-Credits-Used` informa los créditos cobrados por ella. El encabezado está ausente mientras la tarea sigue en ejecución; un encabezado ausente significa “no informado”, no “Gratis”.



## Límites

  * **Solo Kling.** Kling 4.0 texto a video, imagen a video y omni-video son las únicas operaciones disponibles. Cualquier otro proveedor u operación bajo `/v2/native/` responde `404`.
  * **Solo sondeo.** `callback_url` y `external_task_id` nunca se reenvían a Kling, así que no se envía ningún callback de finalización. Consulta por id de tarea; la ruta de sondeo rechaza `external_task_ids`.
  * **Se habilita por espacio de trabajo.** El pass-through todavía no está activo en todos los espacios de trabajo. Donde no está habilitado, todas las rutas `/v2/native/` responden `404`. Contacta con Comfy si necesitas habilitarlo.



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/comfy-router/native-passthrough.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/comfy-router/native-passthrough)

[Descripción general](https://docs.comfy.org/es/development/comfy-router/api)[Descubrir modelos](https://docs.comfy.org/es/development/comfy-router/discover-models)
