---
url: https://docs.comfy.org/es/agent-tools/in-app-agent-data-privacy/
title: Datos y privacidad de Comfy Agent - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:06.742473+00:00
---

# Datos y privacidad de Comfy Agent - ComfyUI

> Source: https://docs.comfy.org/es/agent-tools/in-app-agent-data-privacy/

## En esta página

Volver arriba

  * En resumen
  * Consentimiento
  * Qué usa el Agente
  * Flujo de datos en Cloud y en local
  * Rastreos del Agente local
  * Historial de chat y sincronización
  * Habilidades y orientación
  * Retención y eliminación



Comfy Agent

# Datos y privacidad de Comfy Agent

Copiar páginaCopiar página

Qué envía Comfy Agent al servicio de Comfy, dónde se guarda el historial en ComfyUI local y en Comfy Cloud, y cómo solicitar la eliminación.

Copiar páginaCopiar página

## En resumen

Comfy Agent usa tu mensaje, el flujo de trabajo seleccionado, los nodos seleccionados y los archivos adjuntos. Cuando trabajas con una instalación local de ComfyUI, el historial de chat se guarda en esa máquina. Tu mensaje y la información necesaria para responderlo se envían a través del servicio en línea de Comfy. ![Flujo de datos de Comfy Agent: 1 mensaje, flujo de trabajo, adjuntos y texto de habilidades personales, 2 servicio en línea de Comfy, 3 ejecución en GPUs en la nube o en tu GPU, 4 almacenamiento, 5 rastreos del Agente local, 6 sin sincronización entre Cloud y una instalación local](https://mintcdn.com/dripart/PhnRjO6sjGdGlLA6/images/agent_tools/agent_data_flow.png?fit=max&auto=format&n=PhnRjO6sjGdGlLA6&q=85&s=d5239159da84273408fd93bf1936e4f7)

  1. **Lo que recibe el Agente** : tu mensaje, el flujo de trabajo y los nodos seleccionados, los archivos adjuntos y texto de habilidades personales. La línea «Cuándo usar» de cada habilidad viaja con cada mensaje; las instrucciones de una habilidad se envían cuando tu solicitud coincide con ella o la nombras.
  2. **El servicio en línea de Comfy** : redacta la respuesta a partir de ese mensaje y de la información del flujo de trabajo.
  3. **Dónde se ejecuta el flujo de trabajo** : GPUs en la nube en Comfy Cloud, tu GPU en Comfy Desktop. En ambos casos los nodos de socio llaman a sus propios proveedores en línea.
  4. **Dónde viven los datos** : Comfy Cloud guarda conversaciones, flujos de trabajo y recursos. Una instalación local conserva el historial de chat, los flujos de trabajo y los archivos en tu máquina.
  5. **Rastreos del Agente local** : los rastreos de turnos, llamadas al modelo y llamadas a herramientas van a Comfy, sin texto de prompt ni de herramientas por defecto.
  6. **Sin sincronización** : las conversaciones y las habilidades personales se quedan donde se ejecutó el Agente, y las dos partes nunca se fusionan.



## Consentimiento

Comfy Agent muestra un aviso **Conoce a Comfy Agent** antes del primer uso. El Agente no se ejecuta hasta que lo aceptas.

## Qué usa el Agente

Datos| Cómo ayudan  
---|---  
Tu mensaje| Le indica al Agente lo que quieres hacer.  
Flujo de trabajo y nodos seleccionados| Muestran qué flujo de trabajo y nodos quieres que se expliquen o se modifiquen.  
Archivo adjunto de imagen| Permite que el Agente inspeccione la imagen y la use en un flujo de trabajo.  
Archivo adjunto de video o audio| Permite que el Agente lea las propiedades del contenido multimedia y extraiga o convierta el contenido.  
Errores de flujo de trabajo y de ejecución| Ayudan al Agente a explicar y corregir un flujo de trabajo fallido.  
Habilidad personal| Proporciona instrucciones reutilizables.  
  
La [Política de privacidad](https://www.comfy.org/privacy-policy?utm_source=docs) y los [Términos de servicio](https://www.comfy.org/terms-of-service?utm_source=docs) rigen tu uso de Comfy.

## Flujo de datos en Cloud y en local

Dónde usas Comfy Agent| Qué sucede  
---|---  
**Comfy Cloud**|  Comfy Cloud guarda conversaciones, flujos de trabajo y recursos. Tus mensajes se procesan mediante el servicio en línea de Comfy y los flujos de trabajo se ejecutan en GPU en la nube.  
**ComfyUI local en Desktop**|  La instalación local guarda el historial de chat, los flujos de trabajo y los archivos. Tus mensajes y la información relevante del flujo de trabajo se procesan mediante el servicio en línea de Comfy. Los nodos del flujo de trabajo local se ejecutan en tu hardware; los Nodos asociados usan sus proveedores en línea.  
  
## Rastreos del Agente local

Después de que aceptas el aviso, el Agente local envía a Comfy rastreos de sus turnos, llamadas al modelo y llamadas a herramientas. Esto es independiente del ajuste de telemetría de Comfy Desktop. De forma predeterminada, estos rastreos no incluyen el texto del prompt ni el de las herramientas.

## Historial de chat y sincronización

Las conversaciones con el Agente de Cloud se guardan en Comfy Cloud. Las conversaciones con el Agente local se guardan en la máquina que ejecuta ComfyUI. Los dos historiales no se sincronizan. Esto depende de si usas Cloud o una instalación local, no de la ventana de la aplicación en la que lo abras.

## Habilidades y orientación

Las habilidades personales contienen instrucciones que creas para el Agente. En Comfy Cloud se guardan en tu cuenta. Con un Agente local, se guardan como archivos en la máquina que ejecuta ComfyUI. Las dos no se sincronizan. El Agente usa una habilidad cuando tu solicitud coincide con ella o cuando la nombras, y sus instrucciones se envían entonces al servicio de Comfy junto con tu solicitud. La línea «Cuándo usar» de cada habilidad personal viaja con cada mensaje, se use la habilidad o no. La orientación y las habilidades integradas del Agente para agentes de programación externos son independientes de tus habilidades personales del Agente.

## Retención y eliminación

Para obtener detalles sobre la retención, consulta la [Política de privacidad](https://www.comfy.org/privacy-policy?utm_source=docs) y la [Retención de datos](https://docs.comfy.org/es/support/data-retention). En Comfy Cloud puedes eliminar tu cuenta tú mismo en **Configuraciones** → **Usuario** → **Eliminar cuenta** ; consulta [Eliminar una cuenta de Comfy](https://docs.comfy.org/es/account/delete-account). Si el botón o el cuadro de diálogo no están disponibles, o solo quieres eliminar tus datos, escribe a [support@comfy.org](mailto:support@comfy.org); las demás versiones también solicitan la eliminación en esa dirección.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/agent-tools/in-app-agent-data-privacy.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/agent-tools/in-app-agent-data-privacy)

[Habilidades del Agente](https://docs.comfy.org/es/agent-tools/in-app-agent-skills)[Habilidades para agentes de programación](https://docs.comfy.org/es/agent-tools/skills)
