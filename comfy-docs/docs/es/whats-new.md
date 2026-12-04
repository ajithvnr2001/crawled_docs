---
url: https://docs.comfy.org/es/whats-new/
title: Novedades de Comfy - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:58.707607+00:00
---

# Novedades de Comfy - ComfyUI

> Source: https://docs.comfy.org/es/whats-new/

FiltrosLimpiar

ComfyUIComfy DesktopComfy RouterComfy Cloud

# Novedades de Comfy

Copiar páginaCopiar página

Guías nuevas y actualizadas cada semana en docs.comfy.org, agrupadas por ComfyUI, Comfy Desktop, Comfy Cloud y Comfy Router.

Copiar páginaCopiar página

Esta página reúne las guías que añadimos o actualizamos de forma sustancial cada semana, agrupadas por producto: ComfyUI, Comfy Desktop, Comfy Cloud y Comfy Router. Para las versiones del software ComfyUI, consulta el [registro de cambios](https://docs.comfy.org/es/changelog). Usa las etiquetas del índice para mostrar un solo producto. Suscríbete a las nuevas ediciones con el feed RSS en `https://docs.comfy.org/whats-new/rss.xml`.

Nov 29, 2026 · ComfyUI

ComfyUI

Week of November 29, 2026 (in progress, through December 2)

**Usando ComfyUI**

  * **Nuevo** : [Menú Comfy](https://docs.comfy.org/es/interface/comfy-menu). Una referencia de cada entrada de File, Edit, View y Help en el menú Comfy, incluidas las órdenes que liberan memoria de GPU sin reiniciar.
  * **Actualizado** : [Requisitos del sistema](https://docs.comfy.org/es/installation/system_requirements). Ahora se recomienda usar Python 3.12 a 3.14, y Python 3.15 funciona con algunos problemas de dependencias y de nodos personalizados.
  * **Actualizado** : [Plantillas](https://docs.comfy.org/es/interface/features/template). En la aplicación de escritorio, una vista Requisitos de la plantilla enumera cada modelo faltante y te permite descargarlo antes de que se cargue el flujo de trabajo.
  * **Actualizado** : [Texto a imagen](https://docs.comfy.org/es/tutorials/basic/text-to-image). Una nueva sección Comparar configuraciones muestra un mismo prompt con distintos valores de CFG y cantidades de pasos, con un enlace a la cuadrícula completa de Comfy Hub.

**Nodos asociados**

  * **Nuevo** : [Meshy Image to Relief](https://docs.comfy.org/es/tutorials/partner-nodes/meshy/meshy-image-to-relief). Convierte una foto en un modelo 3D de bajorrelieve y un mapa de profundidad de 16 bits para impresión 3D, grabado láser y tallado CNC.
  * **Nuevo** : [Deprecación de modelos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/deprecations). Consulta la última fecha en la que se ejecuta cada modelo asociado que se retira, el modelo que lo reemplaza y qué ocurre con los flujos de trabajo guardados.

**Modelos abiertos**

  * **Nuevo** : [Idol](https://docs.comfy.org/es/tutorials/3d/idol). Convierte una imagen en un splat gaussiano 3D con Idol, el ajuste fino de TripoSplat de Comfy-Org, y exporta SPZ, GLB o video.
  * **Actualizado** : [FLUX 3 Image Klein](https://docs.comfy.org/es/tutorials/flux/flux-3-klein). Explica cómo los cuadros delimitadores llegan al modelo mediante Flux3LayoutPrompt en cada plantilla, y añade una cuadrícula de Comparar configuraciones.
  * **Actualizado** : [FLUX.1 texto a imagen](https://docs.comfy.org/es/tutorials/flux/flux-1-text-to-image). Las nuevas secciones de Comparar configuraciones muestran Dev con distintos valores de orientación y Schnell con distintos valores de CFG, cada una con cantidades de pasos y una cuadrícula de Comfy Hub.
  * **Actualizado** : [FLUX.2 Dev](https://docs.comfy.org/es/tutorials/flux/flux-2-dev). Una nueva sección de Comparar configuraciones muestra un mismo prompt con distintos valores de orientación y cantidades de pasos, con un enlace a la cuadrícula completa de Comfy Hub.
  * **Actualizado** : [Gemma 4](https://docs.comfy.org/es/tutorials/llm/gemma4/gemma4). Las descargas ahora indican el codificador de texto int8 E4B que carga el flujo de trabajo, con el archivo E2B más pequeño para poca VRAM.
  * **Actualizado** : [Krea-2](https://docs.comfy.org/es/tutorials/image/krea/krea-2). Una nueva sección Resolución indica el rango de píxeles para RAW y Turbo, y las configuraciones de pasos y CFG de RAW, además de una cuadrícula de Comparar configuraciones.
  * **Actualizado** : [LTX-2.5 DFR](https://docs.comfy.org/es/tutorials/video/ltx/ltx-2-5-dfr). Las nuevas secciones cubren cuándo omitir la lenta tercera etapa, el ruido del pase de refinado y cómo corregir el tartamudeo en clips oscuros y de bajo contraste.
  * **Actualizado** : [Ming Image 0.2 Design](https://docs.comfy.org/es/tutorials/image/ming-image/ming-image-0-1-design). La página ahora sigue la plantilla hasta los checkpoints de Ming Image 0.2 Design y añade una cuadrícula de Comparar configuraciones.
  * **Actualizado** : [Guía de prompts de MiniMax H3](https://docs.comfy.org/es/tutorials/video/minimax/minimax-h3-prompt-guide). Una nueva sección Tamaño del lienzo enumera la resolución inicial de cada plantilla y cómo aumentarla con el Selector de resolución.
  * **Actualizado** : [Qwen 3.0](https://docs.comfy.org/es/tutorials/llm/qwen/qwen3). Aclara que Qwen 3.0 solo admite el codificador de texto 4B, 7.5 GB en disco.
  * **Actualizado** : [Qwen3.5](https://docs.comfy.org/es/tutorials/llm/qwen/qwen3_5). El flujo de trabajo ahora carga el codificador de texto 9B w4a8, 7.3 GB en disco, y puedes cambiar de tamaño después de descargarlo.
  * **Actualizado** : [Anima Base v1](https://docs.comfy.org/es/tutorials/image/anima/anima), [FLUX.2 Klein](https://docs.comfy.org/es/tutorials/flux/flux-2-klein), [Ideogram 4.0](https://docs.comfy.org/es/tutorials/image/ideogram/ideogram-v4), [Mage-Flow](https://docs.comfy.org/es/tutorials/image/mage-flow/mage-flow), [MOSS-Image](https://docs.comfy.org/es/tutorials/image/moss-image/moss-image), [Qwen-Image](https://docs.comfy.org/es/tutorials/image/qwen/qwen-image), [Qwen-Image-2.1](https://docs.comfy.org/es/tutorials/image/qwen/qwen-image-2-1), [Qwen-Image-2512](https://docs.comfy.org/es/tutorials/image/qwen/qwen-image-2512), [Z-Image](https://docs.comfy.org/es/tutorials/image/z-image/z-image) y [Z-Image-Turbo](https://docs.comfy.org/es/tutorials/image/z-image/z-image-turbo). Una nueva sección de Comparar configuraciones muestra un mismo prompt con distintos valores de CFG y cantidades de pasos, con un enlace a la cuadrícula completa de Comfy Hub.



Nov 29, 2026 · Desktop

Comfy Desktop

Week of November 29, 2026 (in progress, through December 2)

  * **Nuevo** : [Carpetas de compilación](https://docs.comfy.org/es/installation/desktop/usage/build-folders). Apunta una compilación a sus propias carpetas de modelos, entrada y salida, o a carpetas compartidas, y configura las descargas de salida para compilaciones remotas y de Comfy Cloud.
  * **Nuevo** : [Duplicar o eliminar una compilación](https://docs.comfy.org/es/installation/desktop/usage/build-duplicate-and-remove). Copia una compilación para cambiarla de forma segura, descarta una compilación conservando sus archivos, o desinstálala y elimínalos.
  * **Nuevo** : [Solucionar una compilación que falla](https://docs.comfy.org/es/installation/desktop/usage/build-troubleshooting). Lee el mensaje de una compilación que no se instaló, no arrancó o se bloqueó, y corrige una carpeta faltante, un puerto ocupado o un ComfyUI atascado.
  * **Nuevo** : [Administrar una compilación](https://docs.comfy.org/es/installation/desktop/usage/build-management). Consulta la página y las pestañas de una compilación, actualiza ComfyUI, cambia el canal de actualizaciones y modifica PyTorch.
  * **Nuevo** : [Instantáneas](https://docs.comfy.org/es/installation/desktop/usage/build-snapshots). Guarda una instantánea de la versión de ComfyUI, los Nodos Personalizados y los paquetes de una compilación, restáurala después de una mala actualización y expórtala o impórtala.
  * **Nuevo** : [Argumentos de inicio](https://docs.comfy.org/es/installation/desktop/usage/build-startup-arguments). Configura los argumentos de línea de comandos de una compilación, la seguridad y el modo de red de ComfyUI Manager, el comportamiento del puerto y las variables de entorno.
  * **Nuevo** : [Terminal](https://docs.comfy.org/es/installation/desktop/usage/build-terminal). Abre un shell en la carpeta de ComfyUI de una compilación con su entorno de Python activo, para que los comandos de pip actúen sobre esa compilación.
  * **Actualizado** : [Comfy Desktop para Windows](https://docs.comfy.org/es/installation/desktop/windows). Decodifica un código de fallo de Windows como 0xC0000005, lee el registro completo y encuentra el módulo con el error en el Visor de eventos.
  * **Actualizado** : [Descargas](https://docs.comfy.org/es/installation/desktop/usage/downloads). Supervisa las descargas de modelos y recursos en la bandeja de la barra de título, pausa o reintenta una transferencia y abre la carpeta en la que quedó un archivo.



Nov 29, 2026 · Cloud

Comfy Cloud

Week of November 29, 2026 (in progress, through December 2)

  * **Nuevo** : [Claves API y Secretos](https://docs.comfy.org/es/cloud/api-keys-and-secrets). Agrega claves API de proveedores a las credenciales de Comfy Cloud, incluidas las claves BYOK de Runway y Google Gemini para los Nodos asociados y tokens para modelos privados.
  * **Actualizado** : [Desplegar ComfyUI](https://docs.comfy.org/es/development/deploy/overview). Ejecuta el editor de Comfy Cloud en uno de los despliegues de tu espacio de trabajo con el selector Run on, y permite que los propietarios establezcan un despliegue predeterminado.
  * **Actualizado** : [Corregir un pago fallido](https://docs.comfy.org/es/support/payment/unsuccessful-payments). Explica cómo un pago fallido puede pausar la suscripción, por qué se rechazan las recargas mientras hay una factura abierta y cómo restaurarla.
  * **Actualizado** : [Uso y límites](https://docs.comfy.org/es/development/deploy/cloud-usage). La cola ahora admite 150 flujos de trabajo por miembro por espacio de trabajo en Team y Enterprise, y los modelos agregados a un despliegue cuentan para su almacenamiento.



Nov 29, 2026 · Router

Comfy Router

Week of November 29, 2026 (in progress, through December 2)

  * **Nuevo** : [Migración de la API de Stability](https://docs.comfy.org/es/development/comfy-router/stability-migration). Traslada las llamadas a la API de Stability a Comfy cambiando la URL base a stability.comfy.org, o llama a los modelos de Stability de forma nativa en Comfy Router.

**Nuevos modelos en Comfy Router**

  * **BytePlus** : [Seed Audio 1.5 261128](https://docs.comfy.org/es/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code)



Nov 22, 2026 · ComfyUI

ComfyUI

Week of November 22 to 28, 2026

**Usar ComfyUI**

  * **Actualizado** : [Apariencia](https://docs.comfy.org/es/interface/appearance). Enumera los nueve temas integrados, incluido el nuevo Morning Class, y señala que cualquiera de ellos se puede exportar como punto de partida de un tema personalizado.
  * **Actualizado** : [Controles del lienzo](https://docs.comfy.org/es/interface/canvas-controls). Oculta todos los cables del lienzo a la vez con el botón Node Links o View > Node Links, sin eliminar ninguna conexión.
  * **Actualizado** : [Nodos](https://docs.comfy.org/es/basic-concepts/nodes). En Nodes 2.0, cambia la vista previa de una imagen grande entre la copia reducida y el original a resolución completa desde el menú del nodo.
  * **Actualizado** : [Panel lateral derecho](https://docs.comfy.org/es/interface/right-side-panel). La pestaña Errors ahora lista los nodos obsoletos con una acción Replace, y Comfy Cloud muestra qué salidas omitió una ejecución y por qué.
  * **Actualizado** : [Subgraph](https://docs.comfy.org/es/interface/features/subgraph). Reordena los puertos de entrada y salida de un subgraph arrastrando el asa o presionando Alt + Arriba/Abajo; cada instancia sigue el cambio.
  * **Actualizado** : [Flujos de trabajo](https://docs.comfy.org/es/basic-concepts/workflow). Exporta un flujo de trabajo como un PNG del lienzo que aún se vuelve a cargar como flujo de trabajo, con Export (Workflow Image).

**Nodos asociados**

  * **Nuevo** : [Ideogram 4.6](https://docs.comfy.org/es/tutorials/partner-nodes/ideogram/ideogram-4-6). Ejecuta texto a imagen nativo en 4K, edición de imagen y edición precisa que mantiene intactos los píxeles no tocados.
  * **Nuevo** : [Kling Image 4.0](https://docs.comfy.org/es/tutorials/partner-nodes/kling/kling-image-4-0). Genera imágenes fijas de hasta 8K, edita imágenes manteniendo el rostro y el encuadre, y crea páginas largas para sitios web y ecommerce.
  * **Actualizado** : [Gemini 4 Hydrogen](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-4-hydrogen). Agrega Gemini 4 Neon al nodo Google Gemini, con niveles de pensamiento de LOW a XHIGH y 65536 tokens de salida.
  * **Actualizado** : [Kling 4.0](https://docs.comfy.org/es/tutorials/partner-nodes/kling/kling-4-0). El video de Kling 4.0 ahora se renderiza en 4K además de 720p y 1080p, con salida HDR en 1080p y 4K.

**Modelos abiertos**

  * **Nuevo** : [RMBG 3.0](https://docs.comfy.org/es/tutorials/utility/rmbg-3-0). Elimina fondos de imágenes con un modelo de matting de 4 pasos que devuelve una máscara alfa suave, un recorte RGBA y la placa de fondo.
  * **Nuevo** : [SenseNova U1.6](https://docs.comfy.org/es/tutorials/image/sensenova/sensenova-u1-6). Ejecuta texto a imagen y ediciones de imagen basadas en referencia en un solo modelo de 8B, con muestreo Turbo de 8 pasos o Quality de 50 pasos.
  * **Nuevo** : [UltraTex](https://docs.comfy.org/es/tutorials/3d/ultratex). Aplica texturas a una malla 3D sin textura con UltraTex sobre FLUX.2 Klein 9B y genera un GLB con PBR.
  * **Actualizado** : [MiniMax-H3-Image](https://docs.comfy.org/es/tutorials/image/minimax/minimax-h3-image). Las plantillas ahora se abren a 16 MP con el expansor de prompt activado, y la página explica cuándo bajar la resolución o desactivar el expansor. Una nueva plantilla Character Swap reemplaza a la persona de una foto por un personaje de referencia, además de orientación para redimensionar y para el tamaño de edición, y una cuadrícula de configuraciones de comparación.
  * **Actualizado** : [P-H3-Image](https://docs.comfy.org/es/tutorials/image/pruna/p-h3-image). Las descargas ahora apuntan a los archivos P-Image-OSS renombrados, y una cuadrícula de configuraciones de comparación muestra las compensaciones entre CFG y pasos.



Nov 22, 2026 · Desktop

Comfy Desktop

Week of November 22 to 28, 2026

  * **Nuevo** : [Aplicaciones](https://docs.comfy.org/es/installation/desktop/usage/apps). Encuentra y abre aplicaciones listas para usar, ejecútalas en Comfy Cloud o en una compilación local y consulta cuándo consumen créditos.
  * **Nuevo** : [Recursos](https://docs.comfy.org/es/installation/desktop/usage/assets). Explora salidas de imágenes, video, audio y 3D de Comfy Cloud y de tus compilaciones locales, y luego ábrelas, cópialas, descárgalas o elimínalas.
  * **Actualizado** : [Compilaciones](https://docs.comfy.org/es/installation/desktop/usage/instance-management). Explica las compilaciones locales, de Cloud y remotas, los filtros y el menú de la página Builds, y cómo instalar, agregar o conectar un servidor de ComfyUI.
  * **Actualizado** : [Descripción general de Comfy Desktop](https://docs.comfy.org/es/installation/desktop/overview). Cubre Comfy Desktop 1.2.1: elige una compilación local o Comfy Cloud, descarga el instalador para tu sistema operativo y confirma la pantalla de configuración del primer inicio.
  * **Actualizado** : [Configuraciones de Comfy Desktop](https://docs.comfy.org/es/installation/desktop/usage/settings). Recorre las cinco pestañas de configuraciones de Desktop, incluida la opción de ocultar Comfy Cloud de Home y de activar las funciones beta.
  * **Actualizado** : [Navegar por Comfy Desktop](https://docs.comfy.org/es/installation/desktop/usage/overview). Recorre Home, el recorrido guiado y cómo repetirlo, la barra lateral con sus puntos de estado de compilación, el menú de la barra de título y los créditos.
  * **Actualizado** : [Migrar desde Desktop Clásico](https://docs.comfy.org/es/installation/desktop/usage/migrate). Lista lo que la migración mantiene en su lugar, desde flujos de trabajo y Nodos Personalizados hasta modelos y argumentos de inicio, y cómo Comfy Desktop encuentra Desktop Clásico.
  * **Actualizado** : [Pruebas de rendimiento y Benchmarks](https://docs.comfy.org/es/installation/desktop/usage/performance-tests). Mide el tiempo de un flujo de trabajo en una de tus compilaciones y luego compara ejecuciones entre GPUs, flujos de trabajo y compilaciones en Benchmarks.
  * **Actualizado** : [Compilaciones de equipo](https://docs.comfy.org/es/installation/desktop/usage/workspaces-and-builds). Instala y actualiza las Compilaciones de Developer Platform de tu equipo por espacio de trabajo, y sube una compilación local a Developer Platform como borrador.



Nov 22, 2026 · Cloud

Comfy Cloud

Week of November 22 to 28, 2026

  * **Actualizado** : [Comfy Agent](https://docs.comfy.org/es/agent-tools/in-app-agent). Pon en cola mensajes de seguimiento mientras el Agente trabaja, responde sus preguntas, aprueba la eliminación de nodos y consulta los límites de tareas por persona y por espacio de trabajo.
  * **Actualizado** : [Habilidades de Comfy Agent](https://docs.comfy.org/es/agent-tools/in-app-agent-skills). Adjunta o administra habilidades desde el submenú Skills del cuadro de mensaje, y consulta los límites de nombre, campo y tamaño.
  * **Actualizado** : [Despliega en Comfy Cloud](https://docs.comfy.org/es/development/deploy/cloud). Ejecuta un flujo de trabajo de Comfy Cloud desde tu aplicación con el Comfy SDK, primero en la compilación Estándar o en una compilación Personalizada con tus propios Nodos Personalizados.
  * **Actualizado** : [Administra despliegues](https://docs.comfy.org/es/development/serverless/overview). Publica versiones de compilación, cambia la GPU y los workers, llama a un despliegue desde tu aplicación y detenlo o elimínalo en el navegador o con comfy-cli. Agrega un modelo o LoRA a un despliegue en ejecución sin publicar una nueva versión de compilación, desde el Developer Platform, comfy-cli o el editor de Cloud.
  * **Actualizado** : [Uso y límites](https://docs.comfy.org/es/development/deploy/cloud-usage). Una nueva sección de facturación de despliegues explica cómo los despliegues facturan el tiempo de GPU, el almacenamiento de modelos y los workers siempre activos, y dónde encontrar las tarifas.



Nov 22, 2026 · Router

Comfy Router

Week of November 22 to 28, 2026

  * **Nuevo** : [Elementos y voces de Kling 4.0](https://docs.comfy.org/es/development/comfy-router/kling-4-0-elements-voices). Envía entradas de sujeto y voz de Kling 4.0 a través de Comfy Router, con elementos de contents, límites, selección de modo y referencias de prompt con @id.
  * **Nuevo** : [Rankings de modelos](https://docs.comfy.org/es/rankings/index). Compara modelos generativos en gráficos de ranking creados a partir del uso de Comfy Dev Platform y conjuntos de datos públicos, actualizados a diario.

**Nuevos modelos en Comfy Router**

  * **Byteplusomnihuman** : [Omnihuman 2.0](https://docs.comfy.org/es/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)
  * **Cartwheel** : [Swing Choreo](https://docs.comfy.org/es/development/comfy-router/models/cartwheel/swing-choreo/code) y [Swing Sketch](https://docs.comfy.org/es/development/comfy-router/models/cartwheel/swing-sketch/code)
  * **Kling** : [Kling 4.0 Flash](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-0-flash/code)
  * **Meshy** : [Meshy N1](https://docs.comfy.org/es/development/comfy-router/models/meshy/meshy-n1/code) y [Relief](https://docs.comfy.org/es/development/comfy-router/models/meshy/relief/code)
  * **OpenAI** : [GPT 6.2 Astra](https://docs.comfy.org/es/development/comfy-router/models/openai/gpt-6-2-astra/code) y [GPT 6.2 Sol](https://docs.comfy.org/es/development/comfy-router/models/openai/gpt-6-2-sol/code)
  * **Openrouter** : [Images](https://docs.comfy.org/es/development/comfy-router/models/openrouter/images/code)
  * **Pruna** : [P Video 2 Pro Avatar](https://docs.comfy.org/es/development/comfy-router/models/pruna/p-video-2-pro-avatar/code), [P Video 2 Pro Reference](https://docs.comfy.org/es/development/comfy-router/models/pruna/p-video-2-pro-reference/code) y [P Video Upscale](https://docs.comfy.org/es/development/comfy-router/models/pruna/p-video-upscale/code)
  * **Recraft** : [Images Vectorize](https://docs.comfy.org/es/development/comfy-router/models/recraft/images-vectorize/code) y [Recraft V4.1 Flash V2](https://docs.comfy.org/es/development/comfy-router/models/recraft/recraftv4-1-flash-v2/code)
  * **Sandbase** : [Magi 2 Image To Video](https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-image-to-video/code), [Magi 2 Reference To Video](https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-reference-to-video/code) y [Magi 2 Text To Video](https://docs.comfy.org/es/development/comfy-router/models/sandbase/magi-2-text-to-video/code)
  * **Tencent** : [Hunyuan Image 3.5](https://docs.comfy.org/es/development/comfy-router/models/tencent/hunyuan-image-3-5/code) y [Hy 3D 3.6](https://docs.comfy.org/es/development/comfy-router/models/tencent/hy-3d-3-6/code)
  * **Tripo** : [P1 20260311 Image To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/p1-20260311-image-to-model/code), [P1 20260311 Multiview To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code), [P1 20260311 Text To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/p1-20260311-text-to-model/code), [P2 20260801 Image To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/p2-20260801-image-to-model/code), [P2 20260801 Multiview To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/p2-20260801-multiview-to-model/code), [P2 20260801 Text To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/p2-20260801-text-to-model/code), [V3.0 20250812 Image To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/v3-0-20250812-image-to-model/code), [V3.0 20250812 Multiview To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/v3-0-20250812-multiview-to-model/code), [V3.0 20250812 Text To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/v3-0-20250812-text-to-model/code), [V3.1 20260211 Image To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/v3-1-20260211-image-to-model/code), [V3.1 20260211 Multiview To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/v3-1-20260211-multiview-to-model/code) y [V3.1 20260211 Text To Model](https://docs.comfy.org/es/development/comfy-router/models/tripo/v3-1-20260211-text-to-model/code)
  * **Viggle** : [Jst 2 Scene](https://docs.comfy.org/es/development/comfy-router/models/viggle/jst-2-scene/code), [Jst 2 Scene View](https://docs.comfy.org/es/development/comfy-router/models/viggle/jst-2-scene-view/code), [Motion Capture](https://docs.comfy.org/es/development/comfy-router/models/viggle/motion-capture/code), [Text To Motion](https://docs.comfy.org/es/development/comfy-router/models/viggle/text-to-motion/code) y [Video Remix](https://docs.comfy.org/es/development/comfy-router/models/viggle/video-remix/code)



Nov 15, 2026 · ComfyUI

ComfyUI

Week of November 15 to 21, 2026

**Uso de ComfyUI**

  * **Nuevo** : [Generación por lotes](https://docs.comfy.org/es/tutorials/basic/batch-generation). Ejecuta un flujo de trabajo muchas veces con distintas semillas, prompts o configuraciones, compara los resultados en una cuadrícula de configuraciones o usa la pestaña Grid de Comfy Hub.

**Nodos asociados**

  * **Nuevo** : [Breeze TTS 2](https://docs.comfy.org/es/tutorials/partner-nodes/breeze/breeze-tts-2). Convierte un guion en voz en 51 idiomas, con clonación de voz, diseño de voz, remix y localización.
  * **Nuevo** : [HeyGen Avatar 6](https://docs.comfy.org/es/tutorials/partner-nodes/heygen/heygen-avatar-6). Haz que una foto, un personaje estilizado o un avatar de HeyGen hablen con tu propio audio o con un guion, en 1080p o 2K.
  * **Nuevo** : [MiniMax H3 Image API](https://docs.comfy.org/es/tutorials/partner-nodes/minimax/minimax-h3-image). Genera imágenes en 2K o 4K a partir de un prompt, o edita con hasta 16 imágenes de referencia, mediante la API de socios.
  * **Actualizado** : [Eliminación de fondo de Bria](https://docs.comfy.org/es/tutorials/partner-nodes/bria/background-removal). Cambia el modelo del nodo entre RMBG2, el predeterminado, y RMBG3.
  * **Actualizado** : [Claude](https://docs.comfy.org/es/tutorials/partner-nodes/anthropic/claude). La lista de modelos agrega Fable 5 y quita el retirado Sonnet 4.5.
  * **Actualizado** : [OpenRouter LLM](https://docs.comfy.org/es/tutorials/partner-nodes/openrouter/llm). Elige Claude Opus 5 o los modelos Meta Muse, que aceptan videos de referencia y siempre razonan.
  * **Actualizado** : [Seedance 2.5](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seedance-2-5). La salida en 4K ya no requiere una cuenta de empresa, y el nivel Flash, más rápido, renderiza clips de 480p y 720p de hasta 30 segundos.

**Modelos abiertos**

  * **Nuevo** : [WeVisOne-VL](https://docs.comfy.org/es/tutorials/utility/wevisone-vl). Segmenta, detecta, cuenta y lee texto en imágenes a partir de una breve consulta de texto, con máscaras, cajas o puntos como salida.

**Nodos Personalizados y herramientas**

  * **Actualizado** : [Flags de inicio](https://docs.comfy.org/es/development/comfyui-server/startup-flags). Agrega —force-output-rerun, —previews-directory y —enable-agent a la referencia de flags de inicio.



Nov 15, 2026 · Desktop

Comfy Desktop

Week of November 15 to 21, 2026

  * **Actualizado** : [Migrar desde Desktop clásico](https://docs.comfy.org/es/installation/desktop/usage/migrate). El Desktop clásico y una instancia migrada comparten una misma carpeta de datos, puerto y base de datos, así que ejecuta solo uno a la vez y vuelve a agregar un `--database-url` personalizado.



Nov 15, 2026 · Cloud

Comfy Cloud

Week of November 15 to 21, 2026

  * **Actualizado** : [Comfy MCP](https://docs.comfy.org/es/agent-tools/mcp). Enumera las herramientas de facturación y uso y estimate_credits, y explica que las ejecuciones con modelos estándar siguen consumiendo créditos por tiempo de GPU.
  * **Actualizado** : [Plan y créditos](https://docs.comfy.org/es/interface/credits). Usa el panel Billing para ver los créditos del plan y de recarga, configurar la recarga automática y ver qué miembro del equipo ejecutó cada fila de Actividad.
  * **Actualizado** : [SDKs](https://docs.comfy.org/es/development/api-development/sdks). Una tarea fallida en un despliegue de Comfy API ahora incluye una categoría de error, como out_of_gpu_memory, que tu código puede usar para actuar en consecuencia.



Nov 15, 2026 · Router

Comfy Router

Week of November 15 to 21, 2026

  * **Actualizado** : [Precios de Comfy Router](https://docs.comfy.org/es/development/comfy-router/pricing). Los precios por modelo de Router ahora están en router.comfy.org, y la página muestra cómo estimar el costo de una llamada a través de la API.

**Nuevos modelos en Comfy Router**

  * **Anthropic** : [Claude Fable 5.2](https://docs.comfy.org/es/development/comfy-router/models/anthropic/claude-fable-5-2/code)
  * **Elevenlabs** : [Eleven Sfx V3](https://docs.comfy.org/es/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code)
  * **Freepik** : [AI Image Relight](https://docs.comfy.org/es/development/comfy-router/models/freepik/ai-image-relight/code) y [AI Image Style Transfer](https://docs.comfy.org/es/development/comfy-router/models/freepik/ai-image-style-transfer/code)
  * **Google** : [Gemini 4 Neon](https://docs.comfy.org/es/development/comfy-router/models/google/gemini-4-neon/code)
  * **Ideogram** : [Ideogram 4.6](https://docs.comfy.org/es/development/comfy-router/models/ideogram/ideogram-4-6/code)
  * **Kelly** : [Kelly Kling 4.0](https://docs.comfy.org/es/development/comfy-router/models/kelly/kelly-kling-4-0/code), [Kelly Seedance 2.0](https://docs.comfy.org/es/development/comfy-router/models/kelly/kelly-seedance-2-0/code), [Kelly Seedance 2.0 Fast](https://docs.comfy.org/es/development/comfy-router/models/kelly/kelly-seedance-2-0-fast/code) y [Kelly Seedance 2.5](https://docs.comfy.org/es/development/comfy-router/models/kelly/kelly-seedance-2-5/code)
  * **Kling** : [Kling Image 4.0](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-image-4-0/code) y [Kling Long Image 4.0](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-long-image-4-0/code)
  * **Typesafe** : [Jev 1.13.0](https://docs.comfy.org/es/development/comfy-router/models/typesafe/jev-1-13-0/code) y [Jev 1.14.0](https://docs.comfy.org/es/development/comfy-router/models/typesafe/jev-1-14-0/code)

**Eliminados de Comfy Router**

  * Luma Photon 1, Luma Photon Flash 1, Moonvalley Image To Video, Moonvalley Text To Video y Moonvalley Video To Video



Nov 8, 2026 · ComfyUI

ComfyUI

Week of November 8 to 14, 2026

**Uso de ComfyUI**

  * **Actualizado** : [Cómo actualizar ComfyUI](https://docs.comfy.org/es/installation/update_comfyui). Verifica si tu compilación portable es el paquete estándar CUDA 13.0 (cu130) o el paquete clásico cu126 para GPUs Nvidia más antiguas antes de actualizar.
  * **Actualizado** : [Atajos de teclado y mouse](https://docs.comfy.org/es/interface/shortcuts). Deshacer y rehacer dentro del Pintor, recorte, curva y otros widgets que mantienen su propio historial de edición.

**Nodos asociados**

  * **Nuevo** : [Gemini 4 Hydrogen](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-4-hydrogen). Lee una imagen de referencia y escribe prompts con dirección de arte, descripciones detalladas o desgloses visuales estructurados.
  * **Nuevo** : [Gemini Omni Flash 1.2](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-omni-flash-1-2). Genera y edita video con flujos de trabajo de texto, imagen, referencia, edición y extensión, con audio nativo en cada clip.
  * **Nuevo** : [Kling 4.0](https://docs.comfy.org/es/tutorials/partner-nodes/kling/kling-4-0). Genera y edita video con audio estéreo: texto a video, animación de diez fotogramas clave, tomas de referencia y ediciones guiadas por prompt.
  * **Nuevo** : [LTX Video VFX](https://docs.comfy.org/es/tutorials/partner-nodes/lightricks/ltx-video-vfx). Reencuadra un clip a una nueva relación de aspecto, escala a 1080p, 4K u 8K, convierte SDR a HDR o extrae una máscara alfa.
  * **Nuevo** : [Nodos de textura de Patina](https://docs.comfy.org/es/tutorials/partner-nodes/patina/material-generation). Convierte una foto o un prompt en materiales PBR repetibles (tiling) con mapas de color base, normal, rugosidad, metalicidad y altura.
  * **Nuevo** : [Pika H3 Flex](https://docs.comfy.org/es/tutorials/partner-nodes/pika/pika-h3-flex). Ejecuta video de texto, imagen, primer y último fotograma y referencia con audio generado, desde 480p hasta salida en 4K.
  * **Nuevo** : [Pika Music y Pika SFX](https://docs.comfy.org/es/tutorials/partner-nodes/pika/pika-audio). Genera una canción a partir de un prompt de estilo y una letra, haz una versión cover de una pista o crea efectos de sonido de 1 a 20 segundos.
  * **Nuevo** : [Pruna P-Video Upscale](https://docs.comfy.org/es/tutorials/partner-nodes/pruna/p-video-upscale). Escala video a 720p, 1080p, 2K o 4K, manteniendo la relación de aspecto y el audio, con interpolación opcional de hasta 60 fps.
  * **Nuevo** : [Seedream 5.5](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seedream-5-5). Crea imágenes a partir de texto, edita con varias referencias y obtén salida nativa con transparencia de 1K a 2K.
  * **Nuevo** : [Topaz Image Enhance Wonder 4](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/image-enhance-wonder-4). Escala imágenes suaves o comprimidas en una sola pasada al tamaño objetivo.
  * **Actualizado** : [Anthropic Claude](https://docs.comfy.org/es/tutorials/partner-nodes/anthropic/claude). Fable 5.2 ya está en la lista de modelos del nodo Claude, con el razonamiento siempre activado.
  * **Actualizado** : [Grok Imagine Image Quality](https://docs.comfy.org/es/tutorials/partner-nodes/grok/grok-image-quality). xAI retiró este modelo, así que las ejecuciones ahora van a Grok Imagine Image 2.0 con calidad baja.
  * **Actualizado** : [HeyGen Video 1.0](https://docs.comfy.org/es/tutorials/partner-nodes/heygen/heygen-video-1). Los clips ahora duran de 5 a 30 segundos, añaden una opción de 1080p, aceptan hasta 15 referencias y pueden seguir la duración del diálogo.
  * **Actualizado** : [OpenAI GPT Image](https://docs.comfy.org/es/tutorials/partner-nodes/openai/gpt-image-1). El nodo ya no ofrece gpt-image-1, así que selecciona gpt-image-1.5 o una versión más reciente; los pasos y parámetros siguen aplicándose.
  * **Actualizado** : [Retención de datos de los nodos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/data-retention). Tripo conserva los ID de tarea durante 7 días, y volver a importar el modelo con Tripo: Import Model te permite aplicarle texturas o rigging de nuevo.
  * **Actualizado** : [Seedance 2.5](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seedance-2-5). Seedance 2.5 y el render final de su modo Draft ahora ofrecen salida en 4K para cuentas de empresa.

**Modelos abiertos**

  * **Nuevo** : [Bria FIBO 2.0](https://docs.comfy.org/es/tutorials/image/bria/fibo-2-0). Edita imágenes localmente con los flujos de trabajo de pesos abiertos Turbo y Dev de FIBO 2.0.
  * **Nuevo** : [MiniMax-H3-Image](https://docs.comfy.org/es/tutorials/image/minimax/minimax-h3-image). Ejecuta un solo checkpoint de pesos abiertos para texto a imagen y edición de imágenes a unos 16 MP, destilado a 6 pasos de sampler.
  * **Nuevo** : [RelayVSR](https://docs.comfy.org/es/tutorials/utility/relayvsr). Escala video 2x o 4x con un modelo Wan2.2 de un paso, usando las plantillas 2x y 4x.

**Nodos personalizados y herramientas**

  * **Actualizado** : [Solución de problemas de Comfy CLI](https://docs.comfy.org/es/comfy-cli/troubleshooting). ComfyUI ya no es compatible con DirectML, así que AMD en Windows necesita la compilación ROCm de PyTorch y una GPU RDNA 2 o más reciente.



Nov 8, 2026 · Desktop

Comfy Desktop

Week of November 8 to 14, 2026

  * **Actualizado** : [Preguntas frecuentes de Comfy Desktop](https://docs.comfy.org/es/installation/desktop/faq). Conoce qué ofrece la pantalla Operation failed durante la instalación o la actualización y qué archivos de registro recopilar si el fallo persiste.
  * **Actualizado** : [Comfy Desktop en Linux](https://docs.comfy.org/es/installation/desktop/linux). El .deb ahora se actualiza mediante APT e instala un perfil de AppArmor, y el AppImage requiere FUSE 2 instalado de antemano.
  * **Actualizado** : [Configuraciones de Escritorio](https://docs.comfy.org/es/installation/desktop/usage/settings). La caché de descargas permite que una instalación posterior del mismo paquete de ComfyUI omita la descarga; mantén su carpeta dedicada.
  * **Actualizado** : [Descargas](https://docs.comfy.org/es/installation/desktop/usage/downloads). Descarga los recursos generados desde la barra lateral Assets a una carpeta que elijas; varios recursos de Cloud llegan en un solo zip.
  * **Actualizado** : [Migrar desde el Escritorio Clásico](https://docs.comfy.org/es/installation/desktop/usage/migrate). Consulta qué archivos de configuración respalda la migración y en qué ubicación, los nueve pasos de la migración y cómo responder a un paso que se detiene.



Nov 8, 2026 · Cloud

Comfy Cloud

Week of November 8 to 14, 2026

  * **Nuevo** : [Compilaciones personalizadas en Comfy Cloud](https://docs.comfy.org/es/development/deploy/cloud-custom-builds). Ejecuta un flujo de trabajo con tus propios Nodos Personalizados en Comfy Cloud: crea una compilación, ejecuta su despliegue desde el editor y sube una LoRA.
  * **Actualizado** : [Despliegue de Comfy API](https://docs.comfy.org/es/development/serverless/overview). Usa modelos `.safetensors` de la biblioteca de tu espacio de trabajo en las solicitudes a la API, incluso cuando la versión del despliegue no los incluya.
  * **Actualizado** : [Comfy Cloud](https://docs.comfy.org/es/get_started/cloud). Consulta el tiempo máximo de ejecución de flujos de trabajo para cada plan y cuántos flujos de trabajo admite la cola.
  * **Actualizado** : [SDK de Comfy](https://docs.comfy.org/es/development/api-development/sdks). Instala la habilidad `comfy-sdk` para que un agente de código cree una integración de Comfy Router con el cliente, los tiempos de espera y el manejo de errores adecuados.
  * **Actualizado** : [Desplegar ComfyUI](https://docs.comfy.org/es/development/deploy/overview). Inicia un despliegue personalizado desde el menú junto a Run en Comfy Cloud, y ejecuta flujos de trabajo en él desde el editor de Cloud.
  * **Actualizado** : [Iniciar sesión en tu cuenta de Comfy](https://docs.comfy.org/es/account/login). Inicia sesión con Continuar con SSO una vez que tu organización habilite el inicio de sesión único a través de su proveedor de identidad.



Nov 8, 2026 · Router

Comfy Router

Week of November 8 to 14, 2026

**Nuevos modelos en Comfy Router**

  * **BytePlus** : [Seedream 5.5 261028](https://docs.comfy.org/es/development/comfy-router/models/byteplus/seedream-5-5-261028/code)
  * **Gemini Interactions** : [Gemini Omni 1.2 Flash](https://docs.comfy.org/es/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code)
  * **Google** : [Gemini 4 Argon](https://docs.comfy.org/es/development/comfy-router/models/google/gemini-4-argon/code), [Gemini 4 Carbon](https://docs.comfy.org/es/development/comfy-router/models/google/gemini-4-carbon/code) y [Gemini 4 Hydrogen](https://docs.comfy.org/es/development/comfy-router/models/google/gemini-4-hydrogen/code)
  * **Kling** : [Kling 4.0](https://docs.comfy.org/es/development/comfy-router/models/kling/kling-4-0/code)
  * **LTX** : [LTX Video Alpha Gen](https://docs.comfy.org/es/development/comfy-router/models/ltx/ltx-video-alpha-gen/code), [LTX Video To Video Hdr](https://docs.comfy.org/es/development/comfy-router/models/ltx/ltx-video-to-video-hdr/code), [LTX Video To Video Reframe](https://docs.comfy.org/es/development/comfy-router/models/ltx/ltx-video-to-video-reframe/code) y [LTX Video Upscale](https://docs.comfy.org/es/development/comfy-router/models/ltx/ltx-video-upscale/code)
  * **MiniMax** : [MiniMax H3 Image](https://docs.comfy.org/es/development/comfy-router/models/minimax/minimax-h3-image/code) y [MiniMax H3 Image Highspeed](https://docs.comfy.org/es/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
  * **OpenAI** : [GPT Image 2.6 Flare](https://docs.comfy.org/es/development/comfy-router/models/openai/gpt-image-2-6-flare/code) y [GPT Image 2.6 Sunburst](https://docs.comfy.org/es/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code)
  * **Pika** : [Pika H3 Flex Image To Video](https://docs.comfy.org/es/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code), [Pika H3 Flex Reference To Video](https://docs.comfy.org/es/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code) y [Pika H3 Flex Text To Video](https://docs.comfy.org/es/development/comfy-router/models/pika/pika-h3-flex-text-to-video/code)
  * **Pixverse** : [V3.5](https://docs.comfy.org/es/development/comfy-router/models/pixverse/v3-5/code), [V6](https://docs.comfy.org/es/development/comfy-router/models/pixverse/v6/code) y [V6 Max](https://docs.comfy.org/es/development/comfy-router/models/pixverse/v6-max/code)
  * **Quiver** : [Arrow 2](https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2/code) y [Arrow 2 Telos](https://docs.comfy.org/es/development/comfy-router/models/quiver/arrow-2-telos/code)
  * **Stability** : [Control Sketch](https://docs.comfy.org/es/development/comfy-router/models/stability/control-sketch/code), [Control Structure](https://docs.comfy.org/es/development/comfy-router/models/stability/control-structure/code), [Control Style](https://docs.comfy.org/es/development/comfy-router/models/stability/control-style/code), [Control Style Transfer](https://docs.comfy.org/es/development/comfy-router/models/stability/control-style-transfer/code), [Edit Erase](https://docs.comfy.org/es/development/comfy-router/models/stability/edit-erase/code), [Edit Inpaint](https://docs.comfy.org/es/development/comfy-router/models/stability/edit-inpaint/code), [Edit Outpaint](https://docs.comfy.org/es/development/comfy-router/models/stability/edit-outpaint/code), [Edit Remove Background](https://docs.comfy.org/es/development/comfy-router/models/stability/edit-remove-background/code), [Edit Replace Background And Relight](https://docs.comfy.org/es/development/comfy-router/models/stability/edit-replace-background-and-relight/code), [Edit Search And Recolor](https://docs.comfy.org/es/development/comfy-router/models/stability/edit-search-and-recolor/code), [Edit Search And Replace](https://docs.comfy.org/es/development/comfy-router/models/stability/edit-search-and-replace/code), [Generate Core](https://docs.comfy.org/es/development/comfy-router/models/stability/generate-core/code), [Generate Ultra](https://docs.comfy.org/es/development/comfy-router/models/stability/generate-ultra/code), [Sd3.5 Flash](https://docs.comfy.org/es/development/comfy-router/models/stability/sd3-5-flash/code), [Sd3.5 Large](https://docs.comfy.org/es/development/comfy-router/models/stability/sd3-5-large/code), [Sd3.5 Large Turbo](https://docs.comfy.org/es/development/comfy-router/models/stability/sd3-5-large-turbo/code), [Sd3.5 Medium](https://docs.comfy.org/es/development/comfy-router/models/stability/sd3-5-medium/code), [Sdxl 1.0 Image To Image](https://docs.comfy.org/es/development/comfy-router/models/stability/sdxl-1-0-image-to-image/code), [Sdxl 1.0 Masking](https://docs.comfy.org/es/development/comfy-router/models/stability/sdxl-1-0-masking/code), [Sdxl 1.0 Text To Image](https://docs.comfy.org/es/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code), [Stable Fast 3D](https://docs.comfy.org/es/development/comfy-router/models/stability/stable-fast-3d/code), [Stable Point Aware 3D](https://docs.comfy.org/es/development/comfy-router/models/stability/stable-point-aware-3d/code), [Upscale Conservative](https://docs.comfy.org/es/development/comfy-router/models/stability/upscale-conservative/code), [Upscale Creative](https://docs.comfy.org/es/development/comfy-router/models/stability/upscale-creative/code) y [Upscale Fast](https://docs.comfy.org/es/development/comfy-router/models/stability/upscale-fast/code)

**Retirados de Comfy Router**

  * BytePlus Seedance 1.5 Pro 251215 y Kling Videos Video Extend



Nov 1, 2026 · ComfyUI

ComfyUI

Week of November 1 to 7, 2026

**Usando ComfyUI**

  * **Actualizado** : [Account Management](https://docs.comfy.org/es/interface/user). Una nueva FAQ explica por qué el nombre y el correo electrónico son de solo lectura en Configuraciones y dónde cambiarlos cuando inicias sesión con Google o GitHub.
  * **Actualizado** : [Canvas controls](https://docs.comfy.org/es/interface/canvas-controls). Haz clic en el punto de entrada o de salida de un nodo para seleccionar todas sus conexiones y actuar sobre ellas desde la caja de herramientas de selección, en la versión 1.60.0 o posterior del frontend.
  * **Actualizado** : [Keyboard shortcuts](https://docs.comfy.org/es/interface/shortcuts). Presiona L para ocultar o mostrar las conexiones de los nodos seleccionados.
  * **Actualizado** : [Your First Image](https://docs.comfy.org/es/get_started/first_generation). Tutorial reescrito: crea un flujo de trabajo de texto a imagen con Stable Diffusion 1.5 nodo por nodo desde un lienzo en blanco y luego corrige un modelo faltante.

**Nodos asociados**

  * **Nuevo** : [GPT Image 2.6](https://docs.comfy.org/es/tutorials/partner-nodes/openai/gpt-image-2-6). Genera y edita imágenes con los nodos Flare y Sunburst, para borradores rápidos o renders que priorizan el detalle, en cuatro plantillas.
  * **Nuevo** : [Sonilo Music 1.5](https://docs.comfy.org/es/tutorials/partner-nodes/sonilo/music-1-5). Genera una canción completa con voces cantadas a partir de una letra, con el formato del prompt, las etiquetas de letra y el control de duración.
  * **Nuevo** : [Tencent HY4](https://docs.comfy.org/es/tutorials/partner-nodes/tencent/hy-4). Convierte una imagen de referencia en un prompt artístico, una descripción o un desglose de gráfico, con razonamiento, múltiples imágenes y controles de tokens.
  * **Actualizado** : [Ideogram 4.5](https://docs.comfy.org/es/tutorials/partner-nodes/ideogram/ideogram-4-5). context_window de Precise Edit edita una región enmascarada o encuadrada y conserva el tamaño original de las fuentes de hasta 8192x8192 píxeles.
  * **Actualizado** : [Partner Node Pricing](https://docs.comfy.org/es/tutorials/partner-nodes/pricing). Agrega las tarifas de Mirelo, Patina, VEED y Tencent HY4 y de Krea 3 ultra, reduce a la mitad las tarifas de Ampliación de vídeo Flux y elimina los modelos retirados Seedance 1.5 Pro y de OpenAI.
  * **Actualizado** : [Veo 2.0](https://docs.comfy.org/es/tutorials/partner-nodes/veo/veo-2-0). Veo 2.0 está retirado y su nodo se eliminó, así que la página ahora te remite a Veo 3.1 para imagen a video.
  * **Actualizado** : [Veo 3.1](https://docs.comfy.org/es/tutorials/partner-nodes/veo/veo-3-1). La página enumera ambos nodos de Veo 3.1 y los niveles Standard, Fast y Lite, con resoluciones, clips de 4 a 8 segundos y audio.

**Modelos abiertos**

  * **Nuevo** : [P-H3-Image](https://docs.comfy.org/es/tutorials/image/pruna/p-h3-image). Renderiza imágenes fotorrealistas de 8 MP en 8 pasos sin CFG y edita fotos con hasta ocho imágenes de referencia.
  * **Actualizado** : [MOSS-Image](https://docs.comfy.org/es/tutorials/image/moss-image/moss-image). Dos plantillas nuevas editan una foto con un LoRA de edición o le cambian el estilo con control de color y profundidad, en ComfyUI 0.43.0 o posterior.
  * **Actualizado** : [Qwen-Image-Edit-2511](https://docs.comfy.org/es/tutorials/image/qwen/qwen-image-edit-2511). Una plantilla de múltiples ángulos renderiza el mismo sujeto desde cualquier punto de vista que elijas en la vista 3D del nodo Camera Angle.

**Nodos personalizados y herramientas**

  * **Nuevo** : [Canvas Pointer API](https://docs.comfy.org/es/custom-nodes/js/canvas-pointer-api). Maneja clics, dobles clics y arrastres en widgets personalizados del lienzo con onPointerDown, y controla los cursores del lienzo desde una extensión del frontend.
  * **Nuevo** : [Connection callback migration](https://docs.comfy.org/es/custom-nodes/js/connection-callbacks-migration). Abarca el orden de los callbacks de onConnectionsChange y de eliminación de nodos, SubgraphIO en los límites de subgrafo y graph.events.
  * **Nuevo** : [Link registration migration](https://docs.comfy.org/es/custom-nodes/js/link-registration-migration). Maneja que addFloatingLink devuelva undefined, las vistas de graph.links respaldadas por el store y las colisiones de ID de conexión en las extensiones del frontend.
  * **Nuevo** : [Node geometry migration](https://docs.comfy.org/es/custom-nodes/js/node-geometry-migration). Explica el tamaño del nodo frente a los límites renderizados, el cambio de nombre de applyNodePositions y el orden z de dibujo tras el cambio del store de diseño.
  * **Nuevo** : [Node ID migration](https://docs.comfy.org/es/custom-nodes/js/node-id-migration). Pasa las extensiones a IDs de nodo de tipo cadena con marca y a los centinelas SUBGRAPH_INPUT_ID y SUBGRAPH_OUTPUT_ID.
  * **Nuevo** : [PrimeVue removal migration](https://docs.comfy.org/es/custom-nodes/js/primevue-removal-migration). Reemplaza $primevue, los componentes de PrimeVue, las variables CSS —p-* y los selectores de tooltip de PrimeVue ahora que el frontend ya no incluye PrimeVue.
  * **Nuevo** : [Serialization callback migration](https://docs.comfy.org/es/custom-nodes/js/serialization-callbacks-migration). Descubre cómo se comportan onSerialize y onConfigure con gráficos respaldados por el store y dónde deben guardar las extensiones sus datos personalizados.
  * **Nuevo** : [Widget system migration](https://docs.comfy.org/es/custom-nodes/js/widgets-migration). Abarca los valores de widget respaldados por el store: nombres de widget únicos, node.widgets undefined, renombres de widgets, addCustomWidget y llamadas setValue del Agente.
  * **Actualizado** : [About Panel Badges](https://docs.comfy.org/es/custom-nodes/js/javascript_about_panel_badges). Los iconos de insignia ahora usan clases de Lucide con la forma icon-[lucide—name] en lugar de PrimeIcons.
  * **Actualizado** : [Settings API](https://docs.comfy.org/es/custom-nodes/js/javascript_settings). Ahora los atributos de configuración pasan props a los componentes del frontend de ComfyUI, con una indicación para migrar props antiguas de PrimeVue como showButtons.



Nov 1, 2026 · Desktop

Comfy Desktop

Week of November 1 to 7, 2026

  * **Actualizado** : [Comfy Desktop para macOS](https://docs.comfy.org/es/installation/desktop/macos). Ejecuta el script de reinicio cuando la aplicación se inicie sin estilos o no responda después de una actualización, y busca app.log para los informes de errores.
  * **Actualizado** : [Pruebas de rendimiento](https://docs.comfy.org/es/installation/desktop/usage/performance-tests). Elige un flujo de trabajo de ejemplo por modalidad y Comfy Desktop descarga sus modelos; además, ahora puedes establecer en 0 las ejecuciones de calentamiento.



Nov 1, 2026 · Router

Comfy Router

Week of November 1 to 7, 2026

**Nuevos modelos en Comfy Router**

  * **OpenAI** : [GPT 6.1 Sol](https://docs.comfy.org/es/development/comfy-router/models/openai/gpt-6-1-sol/code) y [GPT 6.1 Terra](https://docs.comfy.org/es/development/comfy-router/models/openai/gpt-6-1-terra/code)
  * **Pika** : [Pika Music](https://docs.comfy.org/es/development/comfy-router/models/pika/pika-music/code) y [Pika Soundtrack](https://docs.comfy.org/es/development/comfy-router/models/pika/pika-soundtrack/code)



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/whats-new/index.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/whats-new)

[Inicio](https://docs.comfy.org/es)[Descripción general](https://docs.comfy.org/es/installation/desktop/overview)
