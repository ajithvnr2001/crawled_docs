---
url: https://docs.comfy.org/es/tutorials/audio/ace-music/ace-music-v1-flash/
title: ACE Music V1 Flash en ComfyUI: texto a m\u00fasica - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:57.698041+00:00
---

# ACE Music V1 Flash en ComfyUI: texto a música - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/audio/ace-music/ace-music-v1-flash/

## En esta página

Volver arriba

  * Flujo de trabajo de ACE Music V1 Flash
  * Descargas de modelos
  * Recursos relacionados



ACE Music

# ACE Music V1 Flash en ComfyUI: texto a música

Copiar páginaCopiar página

Genera canciones de hasta 10 minutos en ComfyUI con ACE Music V1 Flash, desde un caption y letras opcionales, en estéreo a 48 kHz y 30 idiomas.

Copiar páginaCopiar página

ACE Music V1 Flash es el modelo de música de pesos abiertos de ACE para inferencia local. Está construido sobre Qwen3.5 2B, modificado como un transformer en bucle que transmite una canción completa más rápido de lo que tarda en reproducirse. Le das una descripción de la música y letras opcionales, y primero escribe la partitura y después el audio. Una ejecución produce hasta 10 minutos de audio estéreo a 48 kHz, cantado en 30 idiomas. Si dejas las letras vacías, la pista vuelve como instrumental.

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

El modelo se publica bajo la [ACE Music v1 Flash Community License](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE). Se permite el uso comercial. Si los ingresos anuales superan los 500.000 USD, avisa por escrito al licenciante en un plazo de 30 días. El uso existente puede continuar durante 90 días desde ese aviso y, después, continuar requiere una licencia por escrito aparte. Ofrecerlo como servicio de generación de música para otros requiere siempre una licencia aparte.

## Flujo de trabajo de ACE Music V1 Flash

La plantilla es **ACE Music V1 Flash: Text to Music**. Escribe una partitura y un plan, genera los códigos de audio a partir de tu caption y tu letra, y luego muestrea la forma de onda. ![Flujo de trabajo de texto a música de ACE Music V1 Flash](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash-1.webp)

## Descargar flujo de trabajo

Descarga el JSON o busca “ACE Music V1 Flash” en la Biblioteca de plantillas

Completa cuatro entradas:

  * **Caption** : describe el sonido, no las palabras. Indica el idioma cuando la letra no esté en inglés
  * **Lyrics** : usa las etiquetas `[Verse]` y `[Chorus]` en sus propias líneas. Una caja vacía significa instrumental
  * **Maximum duration** : un límite máximo en segundos, hasta 600. La duración real vuelve en la salida `seconds` del nodo Generate Music y alimenta el latente vacío
  * **Seed** : define la melodía y el plan. El KSampler tiene su propia semilla para la forma de onda

El caption y la letra juntos están limitados a 4096 caracteres. El nodo **ACE Music Flash Generate ABC** escribe la partitura y un plan YAML (bpm, tonalidad, compás, idioma) y pasa ambos a **ACE Music Flash Generate Music**. Para ejecutar sin la partitura, desconecta los enlaces `abc` y `plan` de Generate Music y pon su `plan_mode` en `generate`; entonces `generate missing ABC` decide si escribe su propia partitura (`true`) o se ejecuta sin ninguna (`false`, la opción más rápida). Mantén `plan_mode` en `use supplied plan` mientras el enlace del plan esté conectado. No omitas el nodo ABC con `Ctrl+B`: la omisión reenvía su entrada caption a las dos salidas de texto, así que Generate Music falla al leer el caption como plan. Este gráfico no admite audio de referencia ni clonación de voz, cantar con el timbre de una pista de referencia, repintado de secciones, retoma de prefijo, streaming, stems ni transcripción.

## Descargas de modelos

## Checkpoint (INT8)

ace_music_v1_flash_int8_convrot.safetensors (6.92 GB) → ComfyUI/models/checkpoints/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ace_music_v1_flash_int8_convrot.safetensors
    

El checkpoint listo para ComfyUI está reempaquetado en [Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash). Los pesos originales están en [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash).

## Recursos relacionados

  * [Página del proyecto](https://acemusic.ai/acemusic-v1-flash/)
  * [GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash)



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/audio/ace-music/ace-music-v1-flash.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/audio/ace-music/ace-music-v1-flash)

[Stable Audio 3](https://docs.comfy.org/es/tutorials/audio/stable-audio/stable-audio-3)[ACE-Step 1.0](https://docs.comfy.org/es/tutorials/audio/ace-step/ace-step-v1)
