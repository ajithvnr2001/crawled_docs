---
url: https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-fabric-h3/
title: VEED Fabric H3 en ComfyUI: foto que habla desde una imagen fija - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:15.906015+00:00
---

# VEED Fabric H3 en ComfyUI: foto que habla desde una imagen fija - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-fabric-h3/

## En esta página

Volver arriba

  * Fabric H3: foto que habla
  * Lo que debes saber
  * Controles del nodo
  * Consejos
  * Empezar



VEED

# VEED Fabric H3 en ComfyUI: foto que habla desde una imagen fija

Copiar páginaCopiar página

Anima un retrato con el nodo socio VEED Fabric H3: de 1 a 14 segundos de video sincronizado con los labios desde una foto y una pista de voz, en 768p hasta 2K.

Copiar páginaCopiar página

VEED Fabric H3 convierte una imagen fija y una pista de voz en un video con habla y sincronización labial. Mantiene la expresión y el encuadre de la foto y sigue el audio con la boca, así que un retrato que nunca se filmó puede decir un diálogo. Es un nodo de API en la nube: requiere una cuenta de Comfy con créditos y no descarga ningún archivo de modelo de forma local.

Para usar los Nodos asociados, debes asegurarte de haber iniciado sesión correctamente y de estar utilizando un entorno de red permitido. Consulta la sección [Descripción general de los Nodos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/overview) de la documentación para conocer los requisitos específicos de uso de los Nodos asociados.

  * Usuarios locales

  * Usuarios de Cloud




Asegúrate de que tu ComfyUI esté actualizado.

  * [Descargar ComfyUI](https://www.comfy.org/download)
  * [Guía de actualización](https://docs.comfy.org/es/installation/update_comfyui)

Los flujos de trabajo de esta guía se encuentran en las [Plantillas de flujos de trabajo](https://docs.comfy.org/es/interface/features/template). Si no los encuentras en las plantillas, es posible que tu ComfyUI esté desactualizado.Si faltan nodos al cargar un flujo de trabajo, estas son las posibles razones:

  1. No estás usando la última versión de ComfyUI (versión nocturna)
  2. Algunos nodos fallaron al importarse durante el inicio



  * [Cloud](https://cloud.comfy.org) se actualizará después del lanzamiento estable de ComfyUI.

Por lo tanto, si notas que falta algún nodo central en este documento, puede deberse a que los nuevos nodos centrales aún no se han publicado en la última versión estable. Espera al próximo lanzamiento estable.

## Fabric H3: foto que habla

La plantilla anima un retrato de frente con una narración breve y escribe el resultado directamente en un archivo de video. ![Vista previa del flujo de trabajo de VEED Fabric H3: foto que habla](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_fabric_h3-1.webp)

## Descargar flujo de trabajo

Descarga el JSON o busca “VEED Fabric H3: Talking Photo” en la Biblioteca de plantillas

**Materiales de entrada**

## woman_with_hawk_portrait.png

Carga la imagen en el nodo `LoadImage`. Un rostro claramente visible

## hawk_portrait_narration.mp3

Carga el audio en el nodo `LoadAudio`. Define el movimiento de los labios y la duración del clip

## Lo que debes saber

  * **Dirige la actuación con el prompt, no con las palabras** : el `prompt` opcional indica gestos, manejo de objetos, emoción y un movimiento de cámara, por ejemplo `Lifts the mug, takes a sip, then keeps talking. Static camera.` El audio lleva el diálogo, así que no lo escribas en el prompt. Deja el prompt vacío para que solo el audio impulse la toma.
  * **La duración sigue al audio** : el habla dura de 1 a 14 segundos y el video dura exactamente lo mismo. Divide las narraciones más largas en clips, o usa [Fabric 1.0](https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-video) para una toma de hasta 300 segundos.
  * **Resolución** : `resolution` define el lado corto de la salida: `768p`, `1080p` o `2k`. El modelo renderiza a 768p y las dos opciones superiores se obtienen con upscale a partir de esa resolución. El nodo cobra por segundo, así que el precio sube con la resolución.
  * **Una cara por ejecución** : usa un retrato de frente y con la boca despejada. El video mantiene la relación de aspecto de la imagen, con al menos 128 px en el lado más corto y sin superar una proporción de 4:1.
  * **Semilla** : solo decide si el nodo se vuelve a ejecutar. Los resultados siguen siendo no deterministas, así que la misma semilla da una toma nueva, no una copia.



## Controles del nodo

Control| Valores| Efecto  
---|---|---  
`image`| imagen| La cara que habla. Al menos 128 px en el lado más corto, con una relación de aspecto dentro de 4:1  
`audio`| pista| El habla con la que sincronizar, de 1 a 14 segundos. Define la duración del clip  
`prompt`| texto, opcional| Gestos, objetos, emoción y un movimiento de cámara. No las palabras habladas  
`resolution`| `768p`, `1080p`, `2k`| El lado corto de la salida. 1080p y 2k se escalan a partir del render de 768p  
`seed`| entero| Solo controla la reejecución  
  
## Consejos

  * **Envía un retrato limpio y de frente.** Una boca despejada y una luz uniforme son clave para que la sincronización labial se mantenga; los perfiles y los encuadres recargados pierden detalle.
  * **Limita el prompt a una o dos acciones.** El audio marca el ritmo, así que una descripción larga del movimiento se desincroniza del habla.
  * **Corta el audio antes de ejecutar.** El clip dura exactamente lo que dura el habla y no se puede recortar después dentro del nodo.
  * **Introduce directamente la voz generada.** Conecta un nodo de texto a voz a `audio` y el retrato la sigue sin un paso de exportación.



## Empezar

  1. Actualiza ComfyUI a la última versión
  2. Ve a Template Library y busca `VEED Fabric H3`



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/veed/veed-fabric-h3.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/veed/veed-fabric-h3)

[Astra 2](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/astra-2)[Doblaje](https://docs.comfy.org/es/tutorials/partner-nodes/veed/veed-dubbing)
