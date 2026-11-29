---
url: https://docs.comfy.org/es/development/api-development/quickstart/
title: Ejecuta tu primer flujo de trabajo - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-29T16:04:46.385597+00:00
---

# Ejecuta tu primer flujo de trabajo - ComfyUI

> Source: https://docs.comfy.org/es/development/api-development/quickstart/

## En esta página

Volver arriba

  * Antes de empezar
  * Descargar el ejemplo
  * 2\. Instalar el SDK y configurar tu clave
  * 3\. Ejecutar y ver el resultado
    * Si la solicitud falla
  * 4\. Ejecutar tu propio flujo de trabajo de generación



Ejecutar flujos de trabajo

# Ejecuta tu primer flujo de trabajo

Copiar páginaCopiar página

Ejecuta un flujo de trabajo de ejemplo en Comfy Cloud y descarga su resultado con Python o TypeScript.

Copiar páginaCopiar página

Ejecuta un flujo de trabajo completo desde código y guarda su salida como `first-result.png`. Este ejemplo crea una **imagen azul sólida de 512 × 512** usando dos nodos integrados. Verifica la autenticación, la ejecución del flujo de trabajo y la descarga de la salida sin necesitar un modelo, una imagen de entrada ni nodos personalizados. Para generar una imagen llamando directamente a un modelo alojado, comienza con el [inicio rápido de Comfy Router](https://docs.comfy.org/es/development/comfy-router/quickstart). Este ejemplo se ejecuta en Comfy Cloud. Para otras opciones de alojamiento, incluidas las implementaciones de Comfy API y el autoalojamiento, consulta [Desplegar ComfyUI](https://docs.comfy.org/es/development/deploy/overview).

## Antes de empezar

  * Una [clave API de Comfy](https://docs.comfy.org/es/development/api-development/getting-an-api-key).
  * Una [suscripción de pago a Comfy Cloud](https://docs.comfy.org/es/development/deploy/cloud). El acceso a la API de flujos de trabajo de Cloud no está incluido en el plan gratis.
  * Python 3.10 o posterior, o Node.js 22.18 o posterior para el ejemplo de TypeScript.

Esta guía usa Comfy Cloud, el objetivo predeterminado de los SDK. Si configuraste `COMFY_BASE_URL` anteriormente, elimínala para usar Cloud. Para una implementación existente de la API de Comfy o una instancia autoalojada, consulta [Elegir una URL base](https://docs.comfy.org/es/development/api-development/sdks#elegir-una-url-base).

## 

  1. Descargar el ejemplo



Crea una carpeta para el ejemplo. Descarga [workflow_api.json](https://docs.comfy.org/files/api-first-result/workflow_api.json) y el script para tu idioma dentro de esa carpeta:

  * [Python: first_workflow.py](https://docs.comfy.org/files/api-first-result/first_workflow.py)
  * [TypeScript: first_workflow.mts](https://docs.comfy.org/files/api-first-result/first_workflow.mts)

El flujo de trabajo ya está en formato API. El nodo `"1"` crea la imagen azul y el nodo `"2"` la guarda. Los scripts leen las salidas de ese nodo SaveImage exacto, así que no necesitas buscar ni editar un ID de nodo.

## 2\. Instalar el SDK y configurar tu clave

Abre una terminal en la carpeta donde guardaste los archivos.

Python

TypeScript
    
    
    python -m venv .venv
    source .venv/bin/activate
    python -m pip install comfy-sdk
    
    
    
    npm init -y
    npm install @comfyorg/sdk
    

En Windows, activa el entorno de Python con `.venv\Scripts\Activate.ps1` en PowerShell. Configura tu clave en la misma terminal:

macOS / Linux

Windows PowerShell
    
    
    export COMFY_API_KEY="comfyui-your-key"
    
    
    
    $env:COMFY_API_KEY = "comfyui-your-key"
    

Mantén tu Clave API en el entorno de tu servidor. No la incluyas en código de navegador ni la confirmes en el control de código fuente.

## 3\. Ejecutar y ver el resultado

Python

TypeScript
    
    
    python first_workflow.py
    
    
    
    node first_workflow.mts
    

El script envía el flujo de trabajo, espera a que finalice y descarga la imagen. Cuando imprima `Saved` seguido de una ruta, abre `first-result.png` desde esa ubicación. Deberías ver un cuadrado azul sólido. Al ejecutar el ejemplo de nuevo, se reemplaza ese archivo local.

Esta es una comprobación de conexión del flujo de trabajo. No utiliza un modelo generativo. Los mismos pasos de envío, espera y descarga funcionan con tus propios flujos de trabajo de generación.

### Si la solicitud falla

  * **Clave faltante o no autorizado:** verifica que `COMFY_API_KEY` esté configurada en la terminal que ejecuta el script y que contenga una clave activa.
  * **Error de acceso o de créditos:** revisa tu suscripción de Cloud y los créditos disponibles antes de volver a intentarlo.
  * **Archivo de flujo de trabajo no encontrado:** mantén `workflow_api.json` junto al script descargado.
  * **Endpoint inesperado:** revisa `COMFY_BASE_URL`. Déjala sin establecer para este ejemplo de Cloud.
  * **Una tarea falla en un despliegue de Comfy API:** su error puede incluir una categoría que indica el motivo. Consulta [Categorías de fallo](https://docs.comfy.org/es/development/api-development/sdks#categor%C3%ADas-de-fallo).

Para obtener información sobre el manejo de errores y el progreso de las tareas, consulta la [guía del SDK](https://docs.comfy.org/es/development/api-development/sdks).

## 4\. Ejecutar tu propio flujo de trabajo de generación

Crea o elige un flujo de trabajo en el editor de ComfyUI, ejecútalo correctamente allí y [expórtalo en formato API](https://docs.comfy.org/es/development/api-development/workflow-api-format). Reemplaza `workflow_api.json` con tu exportación y actualiza `get_outputs("2")` en Python o `getOutputs("2")` en TypeScript para usar el ID del nodo SaveImage de tu flujo de trabajo. Comprueba que el entorno objetivo tenga los modelos y los nodos personalizados que usa tu flujo de trabajo. Para ejecutar flujos de trabajo con tus propios modelos y nodos personalizados, consulta [Ejecutar un flujo de trabajo en una Build personalizada](https://docs.comfy.org/es/development/deploy/cloud#ejecutar-un-flujo-de-trabajo-en-un-build-personalizado). Para cambiar las entradas del flujo de trabajo, subir archivos o seguir el progreso, continúa con [Comfy SDKs](https://docs.comfy.org/es/development/api-development/sdks).

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/development/api-development/quickstart.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/development/api-development/quickstart)

[Descripción general](https://docs.comfy.org/es/development/run-workflows/overview)[SDK](https://docs.comfy.org/es/development/api-development/sdks)
