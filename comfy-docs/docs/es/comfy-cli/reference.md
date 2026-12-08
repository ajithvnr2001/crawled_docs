---
url: https://docs.comfy.org/es/comfy-cli/reference/
title: Referencia de comandos de Comfy CLI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:14.714809+00:00
---

# Referencia de comandos de Comfy CLI - ComfyUI

> Source: https://docs.comfy.org/es/comfy-cli/reference/

## En esta página

Volver arriba

  * CLI
  * Comandos
    * help
    * install
    * update
    * outdated
    * run
    * upload
    * download
    * run-cli
    * system-stats
    * free
    * stop
    * launch
    * logs
    * setup
    * set-default
    * which
    * discover
    * env
    * feedback
    * standalone
    * generate
    * run-template
    * preview
    * model
    * node
    * nodes
    * extension
    * templates
    * knowledge
    * workflow
    * manager
    * pr-cache
    * code-search
    * code-search-context
    * tracking
    * cloud
    * auth
    * jobs
    * build
    * deploy
    * project
    * assets
    * agent
    * skills
  * Generar (nodos asociados): Beta
    * list
    * schema
    * refresh
    * upload
    * resume
    * consent
    * Alias de modelos (seleccionados)
  * Nodos
    * save-snapshot
    * restore-snapshot
    * restore-dependencies
    * update-cache
    * show
    * simple-show
    * install
    * reinstall
    * uv-sync
    * uninstall
    * update
    * disable
    * enable
    * fix
    * install-deps
    * deps-in-workflow
    * deps
    * validate
    * publish
    * init
    * pack
    * scaffold
    * bisect
    * start
    * good
    * bad
    * reset
  * Modelos
    * download
    * download-status
    * downloads
    * download-cancel
    * remove
    * list
    * list-folders
    * list-folder
    * search
    * show
    * upload



Comfy CLI

# Referencia de comandos de Comfy CLI

Copiar páginaCopiar página

Referencia completa de los comandos de Comfy CLI: todos los comandos de nivel superior, generación con modelos partner, gestión de nodos y descargas de modelos.

Copiar páginaCopiar página

# CLI

## Comandos

**Uso** :
    
    
    $ comfy [OPTIONS] COMMAND [ARGS]...
    

Comandos de nivel superior. `comfy generate`, `comfy node` y `comfy model` tienen sus propias secciones a continuación. **Opciones** :

  * `--workspace TEXT`: Ruta al espacio de trabajo de ComfyUI
  * `--recent` / `--no-recent`: Ejecutar desde la ruta reciente
  * `--here` / `--no-here`: Ejecutar desde la ruta actual
  * `--skip-prompt` / `--no-skip-prompt`: No solicitar entrada al usuario; usar las opciones predeterminadas
  * `--version` / `-v`: Imprimir la versión y salir
  * `--json`: Emitir un sobre JSON estructurado en stdout. Los mensajes secundarios van a stderr.
  * `--json-stream`: Emitir un evento NDJSON por línea; la línea final es el sobre.
  * `--no-json`: Forzar una salida legible aunque la detección automática optaría por JSON.
  * `--help-json`: Imprimir la ayuda legible por máquina para toda la CLI y salir.
  * `--where TEXT`: Modo de enrutamiento para esta invocación: ‘local’ o ‘cloud’. Anula COMFY_WHERE y el valor predeterminado persistido (`comfy set-default --where`). Los subcomandos heredan esto: no hace falta repetirlo en cada uno.
  * `--install-completion`: Instalar el autocompletado para el shell actual.
  * `--show-completion`: Mostrar el autocompletado para el shell actual, para copiarlo o personalizar la instalación.
  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `help`: Mostrar ayuda para los comandos
  * `install`: Descargar e instalar ComfyUI y ComfyUI-Manager
  * `update`: Actualizar el entorno de ComfyUI: `all`, `comfy` o `cli`.
  * `outdated`: Informar las versiones instaladas frente a las más recientes para el núcleo de ComfyUI y los paquetes de nodos personalizados (solo lectura).
  * `run`: Ejecutar un flujo de trabajo de API.
  * `upload`: Subir archivos al directorio de entrada del servidor de ComfyUI.
  * `download`: Descargar las salidas de un trabajo completado.
  * `run-cli`: Recorrer la superficie de la CLI en tiempo real con un flujo de trabajo mínimo que no usa modelos.
  * `system-stats`: Mostrar las estadísticas del sistema de ComfyUI: VRAM por dispositivo + RAM/versión del sistema (GET /system_stats).
  * `free`: Pedir a ComfyUI que descargue modelos / libere la caché del ejecutor (POST /free).
  * `stop`: Detener ComfyUI en segundo plano.
  * `launch`: Iniciar ComfyUI, opcionalmente en segundo plano, con argumentos adicionales que se pasan tal cual.
  * `logs`: Mostrar un registro capturado de ComfyUI (de `comfy launch --background`, o del archivo de registro propio de ComfyUI-Manager).
  * `setup`: Asistente de configuración interactivo: enrutamiento, autenticación y habilidades del agente en un solo paso.
  * `set-default`: Guardar los valores predeterminados de forma persistente: ruta del espacio de trabajo de ComfyUI y/o modo `--where`.
  * `which`: Mostrar qué ComfyUI está seleccionado.
  * `discover`: Emitir una superficie autodescriptiva (comandos, esquemas, códigos de error) para agentes.
  * `env`: Imprimir las variables de entorno actuales.
  * `feedback`: Proporcionar retroalimentación sobre la herramienta Comfy CLI.
  * `standalone`: Descargar un intérprete de Python independiente y las dependencias a partir de un espacio de trabajo de ComfyUI existente.
  * `generate`: Generar imágenes mediante los nodos asociados de ComfyUI (Flux, Ideogram, DALL·E, Recraft, Reve, …).
  * `run-template`: Obtener una plantilla de la galería, completar sus entradas parametrizadas (—param KEY=VALUE) y ejecutarla hasta completarla en ComfyUI local.
  * `preview`: Generar un PNG previsualizable a partir de un archivo multimedia (imagen → miniatura, video → hoja de contactos, audio → forma de onda).
  * `model`: Gestionar modelos: archivos locales en disco, además del descubrimiento en el backend/nube.
  * `node`: Gestionar nodos personalizados.
  * `nodes`: Inspeccionar las clases de nodos de ComfyUI (entradas, salidas, categorías).
  * `extension`: Desactivar o activar el código del frontend de un paquete de nodos personalizados (sin reiniciar; recarga la página).
  * `templates`: Explorar la galería de plantillas de flujos de trabajo de Comfy.
  * `knowledge`: Inspeccionar el paquete curado de conocimiento de modelos: estado, resolver un alias, selecciones clasificadas por capacidad.
  * `workflow`: Edición basada en ranuras de flujos de trabajo de ComfyUI en formato de frontend.
  * `manager`: Activar/desactivar y configurar ComfyUI-Manager (ciclo de vida, no actualizaciones).
  * `pr-cache`: Gestionar la caché de PR.
  * `code-search`: Buscar código en los repositorios de ComfyUI.
  * `code-search-context`: Leer un rango delimitado de un resultado fijado de búsqueda de código.
  * `tracking`: Gestionar la configuración de seguimiento de analíticas.
  * `cloud`: Comfy Cloud: iniciar sesión, enrutar comandos, inspeccionar la sesión.
  * `auth`: Gestionar tokens de API para hosts de modelos (Civitai, Hugging Face).
  * `jobs`: Listar, inspeccionar y observar en vivo los prompts de ComfyUI.
  * `build`: Empaquetar un entorno local de ComfyUI en una compilación sin servidor.
  * `deploy`: Crear y gestionar implementaciones sin servidor.
  * `project`: Convenciones del proyecto: inicialización y estado.
  * `assets`: Enviar los recursos del proyecto al destino de ejecución (local o cloud) y rastrearlos en el archivo de bloqueo.
  * `agent`: El agente local de comfy: a qué puede acceder y cómo permitirle acceder a más.
  * `skills`: Instalar las habilidades del agente de comfy en Claude Code, Cursor, Aider y cualquier herramienta compatible con AGENTS.md.



### `help`

Muestra la ayuda de los comandos **Uso** :
    
    
    $ comfy help [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `install`

Descarga e instala ComfyUI y ComfyUI-Manager **Uso** :
    
    
    $ comfy install [OPTIONS]
    

**Opciones** :

  * `--url TEXT`: URL o ruta local que apunta al repositorio git del núcleo de ComfyUI que se va a instalar. Opcionalmente, se puede especificar una rama concreta usando una sintaxis similar a setuptools, p. ej., <https://foo.git@bar>
  * `--version TEXT`: Especifica la versión de ComfyUI que se va a instalar. El valor predeterminado es nightly, que es el último commit de la rama master. Otras opciones incluyen: latest, que es la última versión estable. O un número de versión específico, p. ej., 0.2.0
  * `--restore` / `--no-restore`: Restaura las dependencias de ComfyUI instalado si no están instaladas
  * `--skip-manager` / `--no-skip-manager`: Omite la instalación del componente Administrador
  * `--skip-torch-or-directml` / `--no-skip-torch-or-directml`: Omite la instalación de PyTorch o DirectML
  * `--skip-requirement` / `--no-skip-requirement`: Omite la instalación de requirements.txt
  * `--nvidia` / `--no-nvidia`: Instala para GPU de Nvidia
  * `--cuda-version CHOICE`: Uno de `13.0`, `12.9`, `12.8`, `12.6`, `12.4`, `12.1`, `11.8`.
  * `--rocm-version CHOICE`: Uno de `7.2`, `7.1`, `7.0`, `6.3`, `6.2`, `6.1`. [predeterminado: 7.2]
  * `--amd` / `--no-amd`: Instala para GPU de AMD
  * `--m-series` / `--no-m-series`: Instala para GPU de Mac M-Series
  * `--cpu` / `--no-cpu`: Instala para CPU
  * `--commit TEXT`: Especifica el hash de commit de ComfyUI
  * `--fast-deps`: Usa uv en lugar de pip para la resolución de dependencias (resolutor integrado de comfy-cli)
  * `--pr TEXT`: Instala desde una PR específica. Admite los formatos: username:branch, #123 o URL de la PR
  * `--help`: Muestra este mensaje y sale.



### `update`

Actualiza el entorno de ComfyUI [all|comfy|cli]. Para actualizar nodos personalizados, usa `comfy node update`. **Uso** :
    
    
    $ comfy update [OPTIONS] [TARGET]
    

**Argumentos** :

  * `TARGET`: [all|comfy|cli]

**Opciones** :

  * `--version TEXT`: Cambia el espacio de trabajo existente de ComfyUI a una versión específica en lugar de extraer la rama actual. Acepta ‘nightly’ (la rama predeterminada), ‘latest’ (la versión estable más reciente) o un número de versión como 0.3.0. Solo es válido para el destino ‘comfy’. Los cambios sin confirmar se guardan primero en el stash y nunca se recuperan automáticamente; un número de versión hace checkout de una etiqueta, lo que deja un HEAD separado: vuelve a avanzar con —version nightly. Las dependencias se reinstalan desde requirements.txt; torch no se modifica.
  * `--no-stash`: Con —version, rechaza el cambio cuando el espacio de trabajo de ComfyUI tiene cambios sin confirmar en lugar de guardarlos en el stash.
  * `--exit-on-fail`: Sale cuando hay un fallo. Solo afecta al destino ‘all’: sin esta opción, un fallo en la actualización de nodos personalizados se imprime, pero aun así sale con 0. Los destinos ‘comfy’ y ‘cli’ ya salen con un código distinto de cero cuando hay un fallo.
  * `--help`: Muestra este mensaje y sale.



### `outdated`

Informa de las versiones instaladas frente a las más recientes del núcleo de ComfyUI y de los paquetes de nodos personalizados (solo lectura). **Uso** :
    
    
    $ comfy outdated [OPTIONS]
    

**Opciones** :

  * `--refresh`: Omite la caché de 1 h de la versión más reciente y vuelve a consultar la red.
  * `--help`: Muestra este mensaje y sale.



### `run`

Ejecuta un flujo de trabajo de API. De forma predeterminada, lo envía y finaliza de inmediato; pasa —wait para bloquear. **Uso** :
    
    
    $ comfy run [OPTIONS]
    

**Opciones** :

  * `--workflow TEXT`: Ruta al archivo JSON del flujo de trabajo. Se aceptan tanto el formato API de ComfyUI como el formato UI exportado; los flujos de trabajo de UI se convierten al formato API en el cliente. Opcional: omítelo y pasa —prompt para ejecutar el flujo de trabajo text2img predeterminado incluido.
  * `--prompt TEXT`: Prompt de texto positivo para el flujo de trabajo text2img predeterminado incluido (se usa cuando se omite —workflow). No se puede combinar con —workflow. El grafo incluido prefiere un checkpoint SD1.5 (v1-5-pruned-emaonly-fp16.safetensors); si el destino no lo tiene, se sustituye por un checkpoint instalado y se informa. Fija el tuyo con —set checkpoint=`<name>`.
  * `--set TEXT`: Sobrescribe un campo en el flujo de trabajo predeterminado incluido; se puede repetir. Forma: alias=VALUE (checkpoint/negative/seed/steps/cfg/width/height/…) o NODE_ID.field=VALUE (p. ej., 4.ckpt_name=model.safetensors). No se puede combinar con —workflow.
  * `--wait`: Bloquea hasta que el flujo de trabajo termine (comportamiento predeterminado anterior). Sin esto, el comando envía y sale.
  * `--notify` / `--no-notify`: Muestra una notificación de escritorio cuando finaliza un trabajo en segundo plano. Valor predeterminado: activado para personas, desactivado para agentes.
  * `--verbose` / `--no-verbose`: Habilita la salida detallada del proceso de ejecución. [predeterminado: no-verbose]
  * `--host TEXT`: La IP o el nombre de host donde se ejecuta la instancia de ComfyUI, p. ej., 127.0.0.1 o localhost.
  * `--port INTEGER`: El puerto donde se ejecuta la instancia de ComfyUI, p. ej., 8188.
  * `--timeout INTEGER`: Tiempo de espera por evento en segundos: aborta si el servidor no responde durante ese tiempo (se mide con el reloj de pared, por lo que sigue activándose después de que la máquina despierte de la suspensión). También limita la conexión HTTP, el POST a /prompt y el handshake de websocket. NO es un límite de tiempo de ejecución medido con el reloj de pared: un flujo de trabajo que transmite eventos de progreso más rápido que el tiempo de espera puede ejecutarse indefinidamente. Para lotes locales largos, evita la suspensión con `caffeinate` (macOS). [predeterminado: 120]
  * `--where TEXT`: Destino de enrutamiento: ‘local’ o ‘cloud’.
  * `--api-key TEXT`: Clave API de Comfy para Nodos API (Nodos asociados). Se incluye en el cuerpo de la solicitud POST /prompt como extra_data.api_key_comfy_org. Para scripting, prefiere la variable de entorno COMFY_API_KEY para que el secreto no quede en el historial del shell.
  * `--json`: Transmite eventos NDJSON a stdout en lugar de una salida legible por humanos: un objeto `{"schema": "event/1", "type": ...}` por línea, con una línea final `type: "envelope"` que contiene ok/error. Mismo dialecto que la opción global —json-stream; consulta docs/json-output.md para ver la referencia de eventos y el contrato de estabilidad. En este modo, —verbose no tiene efecto y el progreso de Rich se suprime. La entrada del flujo de trabajo acepta JSON tanto en formato API como UI (la entrada UI activa un evento `converted` antes de `queued`). El grafo del flujo de trabajo convertido siempre se emite como un evento `prompt_preview` antes de `queued`, de modo que los agentes tienen un registro de auditoría completo de lo que envió la CLI.
  * `--print-prompt`: Imprime el grafo del flujo de trabajo en formato API que SE ENVIARÍA a /prompt y sale. No hace POST ni ejecuta. Para la entrada en formato UI, el flujo de trabajo se convierte primero (requiere un ComfyUI accesible para /object_info); la entrada API se imprime tal cual sin contactar al servidor. En modo —json, emite un evento `prompt_preview`; de lo contrario, imprime con formato legible en stdout.
  * `--workflow-id TEXT`: ID de entidad del flujo de trabajo de Cloud con el que asociar esta ejecución (habilita el autoguardado de borradores al ejecutar).
  * `--no-watch`: Suprime el subproceso observador en segundo plano independiente para las ejecuciones no bloqueantes (equivalente a establecer COMFY_NO_WATCH=1). Los invocadores agénticos con su propio bucle de espera de trabajos no necesitan un segundo proceso sondeando en segundo plano; este solo conserva las credenciales después de que el proceso padre termina.
  * `--allow-spend`: Da consentimiento para ejecutar nodos de API asociados (de pago) que consumen créditos de Comfy. Requerido para flujos de trabajo que incluyen nodos asociados cuando no se confirma de forma interactiva.
  * `--output-node-ids TEXT`: IDs separados por comas de los nodos de salida que se van a ejecutar (p. ej., 9,12; repetible); solo se ejecutan ellos y los nodos de los que dependen, el resto del grafo se omite. Los IDs son los ids de nodo del grafo en formato API y deben ser nodos de salida. Se envían a /prompt como partial_execution_targets. Omítelo para ejecutar todo el grafo.
  * `--client-id TEXT`: Solo local: envía como este clientId de WebSocket ya conectado en lugar de uno nuevo. ComfyUI envía los eventos de ejecución de un prompt solo al socket que lo envió, por lo que pasar el clientId de una pestaña del navegador es lo que hace que esa pestaña muestre los resaltados de nodos, el progreso y las salidas de una ejecución que no inició. Esta invocación, entonces, no puede observar la ejecución por sí misma, por lo que no se puede combinar con —wait.
  * `--help`: Muestra este mensaje y sale.



### `upload`

Sube archivos al directorio de entrada del servidor de ComfyUI. **Uso** :
    
    
    $ comfy upload [OPTIONS] FILES
    

**Argumentos** :

  * `FILES`: Rutas de archivos locales para subir. [requerido]

**Opciones** :

  * `--where TEXT`: Destino de enrutamiento: ‘local’ o ‘cloud’.
  * `--overwrite` / `--no-overwrite`: Sobrescribe los archivos existentes en el servidor. [predeterminado: overwrite]
  * `--host TEXT`: Host del servidor (predeterminado: COMFY_LOCAL_URL o 127.0.0.1). Solo para destinos locales.
  * `--port INTEGER`: Puerto del servidor (predeterminado: COMFY_LOCAL_URL o 8188). Solo para destinos locales.
  * `--help`: Muestra este mensaje y sale.



### `download`

Descarga las salidas de una tarea completada. Lee prompt_id del argumento o de la entrada estándar canalizada. **Uso** :
    
    
    $ comfy download [OPTIONS] [PROMPT_ID]
    

**Argumentos** :

  * `PROMPT_ID`: ID de prompt para descargar las salidas. Omítelo para leer desde la entrada estándar canalizada.

**Opciones** :

  * `--out-dir TEXT` / `-o`: Directorio donde guardar las salidas. [predeterminado: ./outputs]
  * `--where TEXT`: Destino de enrutamiento: ‘local’ o ‘cloud’.
  * `--url-only`: Emite las URL de salida sin descargar archivos. Útil para agentes que pasan las URL a otras herramientas.
  * `--help`: Muestra este mensaje y sale.



### `run-cli`

Recorre la superficie de la CLI en tiempo real con un flujo de trabajo pequeño que no usa modelos. **Uso** :
    
    
    $ comfy run-cli [OPTIONS]
    

**Opciones** :

  * `--pause-seconds FLOAT`: Segundos de pausa entre pasos para facilitar la lectura. Usa 0 para ejecuciones rápidas o de CI. [predeterminado: 3.0]
  * `--no-pause`: Equivale a —pause-seconds 0.
  * `--show-agent` / `--no-show-agent`: También muestra el sobre —json que un agente analizaría para cada comando. Activado de forma predeterminada. [predeterminado: show-agent]
  * `--no-cleanup`: Conserva el archivo temporal del flujo de trabajo de demostración después de la ejecución.
  * `--help`: Muestra este mensaje y sale.



### `system-stats`

Muestra las estadísticas del sistema de ComfyUI: VRAM por dispositivo + RAM/versión del sistema (GET /system_stats). **Uso** :
    
    
    $ comfy system-stats [OPTIONS]
    

**Opciones** :

  * `--where TEXT`: Destino de enrutamiento: ‘local’ (predeterminado) o ‘cloud’.
  * `--help`: Muestra este mensaje y sale.



### `free`

Pide a ComfyUI que descargue los modelos o libere la caché del ejecutor (POST /free). Tiene efecto en la siguiente iteración del worker: nunca interrumpe una tarea en ejecución. **Uso** :
    
    
    $ comfy free [OPTIONS]
    

**Opciones** :

  * `--unload-models` / `--no-unload-models`: Descarga todos los modelos de la VRAM. [predeterminado: unload-models]
  * `--free-memory`: También reinicia la caché del ejecutor; implica —unload-models en el lado del servidor.
  * `--where TEXT`: Destino de enrutamiento: ‘local’ (predeterminado) o ‘cloud’.
  * `--help`: Muestra este mensaje y sale.



### `stop`

Detén ComfyUI en segundo plano. Usa —port para detener una instancia local de ComfyUI no registrada que esta CLI no inició. **Uso** :
    
    
    $ comfy stop [OPTIONS]
    

**Opciones** :

  * `--port INT RANGE`: Detén cualquier instancia local de ComfyUI que esté escuchando en este puerto, aunque esta CLI no la haya iniciado. Rechaza cualquier proceso que no pueda identificar con certeza como ComfyUI.
  * `--dry-run`: Reporta el proceso que se detendría y termina con 0 sin detenerlo.
  * `--help`: Muestra este mensaje y sale.



### `launch`

Inicia ComfyUI, opcionalmente en segundo plano, con argumentos adicionales que se le pasan. **Uso** :
    
    
    $ comfy launch [OPTIONS] [EXTRA]...
    

**Argumentos** :

  * `EXTRA`

**Opciones** :

  * `--background` / `--no-background`: Inicia ComfyUI en segundo plano [predeterminado: no-background]
  * `--frontend-pr TEXT`: Usa un PR de frontend específico. Admite formatos: username:branch, #123 o URL del PR
  * `--help`: Muestra este mensaje y sale.



### `logs`

Muestra un log capturado de ComfyUI (de `comfy launch --background` o del propio archivo de log de ComfyUI-Manager). **Uso** :
    
    
    $ comfy logs [OPTIONS]
    

**Opciones** :

  * `--tail INTEGER`: Cantidad de líneas finales del log que se muestran (limitada para cargas JSON). [predeterminado: 200]
  * `--where TEXT`: Objetivo de enrutamiento. Solo se admite ‘local’.
  * `--port INTEGER`: Muestra el log de este puerto en lugar de resolverlo automáticamente (recurre a user/comfyui.log, que es donde registra un servidor iniciado sin un —port explícito).
  * `--help`: Muestra este mensaje y sale.



### `setup`

Asistente de configuración interactivo: enrutamiento, autenticación y habilidades del agente en un solo paso. **Uso** :
    
    
    $ comfy setup [OPTIONS]
    

**Opciones** :

  * `--where TEXT`: Objetivo de enrutamiento: ‘local’ o ‘cloud’. Omite la pregunta interactiva.
  * `--api-key TEXT`: Clave API de Comfy Cloud. Implica —where cloud.
  * `--project-dir TEXT`: Directorio del proyecto para flujos de trabajo, entradas y salidas.
  * `--non-interactive` / `-y`: Sin preguntas: usa flags para todas las opciones. Para CI, devcontainers e instalaciones por script.
  * `--skip-skills`: Omite la instalación de habilidades del agente.
  * `--skip-verify`: Omite la verificación de conectividad.
  * `--help`: Muestra este mensaje y sale.



### `set-default`

Guarda valores predeterminados persistentes: la ruta del espacio de trabajo de ComfyUI y/o el modo de `--where`. **Uso** :
    
    
    $ comfy set-default [OPTIONS] [WORKSPACE_PATH]
    

**Argumentos** :

  * `WORKSPACE_PATH`: Ruta al espacio de trabajo de ComfyUI (opcional: pásala para establecer el espacio de trabajo predeterminado).

**Opciones** :

  * `--launch-extras TEXT`: Opciones adicionales que se reenvían a `comfy launch`.
  * `--where TEXT`: Guarda el modo de enrutamiento predeterminado: ‘local’ o ‘cloud’. Una vez establecido, todos los comandos lo respetan sin necesidad de un flag en cada invocación.
  * `--clear-where`: Borra el —where guardado para que los comandos recurran a la variable de entorno o al valor predeterminado local.
  * `--help`: Muestra este mensaje y sale.



### `which`

Muestra qué ComfyUI está seleccionado. **Uso** :
    
    
    $ comfy which [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `discover`

Emite una superficie autodescriptiva (comandos, esquemas, códigos de error) para agentes. **Uso** :
    
    
    $ comfy discover [OPTIONS]
    

**Opciones** :

  * `--schemas-only`: Emite solo el paquete de esquemas, omitiendo el árbol de comandos.
  * `--help`: Muestra este mensaje y sale.



### `env`

Imprime las variables de entorno actuales. **Uso** :
    
    
    $ comfy env [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `feedback`

Envía retroalimentación sobre la herramienta Comfy CLI. Pásala en línea para enviarla de una sola vez. **Uso** :
    
    
    $ comfy feedback [OPTIONS] [MESSAGE]
    

**Argumentos** :

  * `MESSAGE`: Tu retroalimentación, por ejemplo comfy feedback “run está genial pero jobs watch necesita un ETA”. Omítelo (solo en modo interactivo) para responder algunas preguntas rápidas.

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `standalone`

Descarga un intérprete de Python independiente y las dependencias basadas en un espacio de trabajo de comfyui existente. Esto empaqueta un intérprete; no actualiza ComfyUI ni los nodos personalizados. **Uso** :
    
    
    $ comfy standalone [OPTIONS]
    

**Opciones** :

  * `--cli-spec TEXT`: Especificación de requisito estilo setuptools que apunta a una instancia de comfy-cli
  * `--pack-wheels` / `--no-pack-wheels`: Empaqueta las wheels de requisitos en el archivo al crear el paquete independiente
  * `--platform CHOICE`: Crea un Python independiente para la plataforma especificada
  * `--proc CHOICE`: Crea un Python independiente para el procesador especificado
  * `--rehydrate` / `--no-rehydrate`: Crea un Python independiente para CPU
  * `--help`: Muestra este mensaje y sale.



### `generate`

Genera imágenes mediante los nodos asociados de ComfyUI (Flux, Ideogram, DALL·E, Recraft, Reve, …). **Uso** :
    
    
    $ comfy generate [OPTIONS] TARGET
    

**Argumentos** :

  * `TARGET`: Un alias de modelo (p. ej. flux-pro, ideogram-edit, dalle) o uno de: list, schema, refresh, upload, resume, consent.

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `run-template`

Obtén una plantilla de la galería, completa sus entradas parametrizadas (—param KEY=VALUE) y ejecútala hasta finalizar en el ComfyUI local. Las plantillas de API asociadas de pago requieren —allow-spend. **Uso** :
    
    
    $ comfy run-template [OPTIONS] NAME
    

**Argumentos** :

  * `NAME`: Nombre de la plantilla (coincide con las filas de `comfy templates ls`). [requerido]

**Opciones** :

  * `--param TEXT` / `-p`: Completa una entrada parametrizada antes de ejecutar (repetible). KEY es una dirección de slot (`6.text`) o un nombre de slot único (`prompt`); VALUE se interpreta como JSON con repliegue a cadena. Lista los slots con `comfy templates fetch <name> -o wf.json && comfy workflow slots wf.json`.
  * `--allow-spend`: Acepta ejecutar nodos de API asociados (de pago) que consumen créditos de Comfy. Requerido para plantillas de API cuando no se confirma de forma interactiva.
  * `--async`: Envía y regresa de inmediato en lugar de esperar a que termine.
  * `--host TEXT`: Host de ComfyUI (predeterminado 127.0.0.1).
  * `--port INTEGER`: Puerto de ComfyUI (predeterminado 8188).
  * `--timeout INTEGER`: Tiempo de espera por evento en segundos (misma semántica que `comfy run --timeout`). [predeterminado: 120]
  * `--verbose` / `--no-verbose`: Salida de ejecución detallada. [predeterminado: no-verbose]
  * `--api-key TEXT`: Clave API de Comfy para nodos de API asociados (prefiere la variable de entorno COMFY_API_KEY).
  * `--gallery TEXT`: Ruta a un index.json local (omite la caché y la descarga).
  * `--refresh`: Vuelve a obtener el índice de la galería desde GitHub antes de resolver.
  * `--json`: Transmite los eventos de ejecución NDJSON a stdout (mismo dialecto que `comfy run --json`).
  * `--help`: Muestra este mensaje y sale.



### `preview`

Genera un PNG previsualizable a partir de un archivo multimedia (imagen → miniatura, video → hoja de contactos, audio → forma de onda). **Uso** :
    
    
    $ comfy preview [OPTIONS] FILE
    

**Argumentos** :

  * `FILE`: Archivo de imagen, video o audio para previsualizar. [requerido]

**Opciones** :

  * `--out PATH` / `-o`: PNG de salida. Por defecto, `<file>`.preview.png
  * `--grid TEXT`: Cuadrícula de hoja de contactos para video, COLSxROWS. [predeterminado: 4x3]
  * `--width INTEGER`: Ancho de la vista previa en píxeles. [predeterminado: 480]
  * `--help`: Muestra este mensaje y sale.



### `model`

Administra modelos: archivos locales en disco además del descubrimiento en el backend y en la nube. **Uso** :
    
    
    $ comfy model [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

Consulta la sección Modelos a continuación.

### `node`

Administra nodos personalizados. **Uso** :
    
    
    $ comfy node [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

Consulta la sección Nodos a continuación.

### `nodes`

Inspecciona las clases de nodos de ComfyUI (entradas, salidas, categorías). **Uso** :
    
    
    $ comfy nodes [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `ls`: Lista las clases de nodos.
  * `show`: Muestra el esquema completo de una clase de nodo: entradas, salidas, valores predeterminados, restricciones.
  * `search`: Busca clases de nodos por nombre, nombre para mostrar, categoría o descripción (sin distinguir mayúsculas y minúsculas, sin depender del orden de las palabras; si no hay coincidencias, recurre a nombres parecidos).
  * `upstream`: Lista los nodos cuyas salidas pueden alimentar las entradas de conexión de `<name>`.
  * `downstream`: Lista los nodos que aceptan cualquiera de los tipos de salida de `<name>`.
  * `path`: Rutas enrutadas de un tipo a otro (p. ej. MODEL -> IMAGE).
  * `types`: Lista todos los tipos de conexión del entorno cargado, ordenados por conectividad.
  * `categories`: Explora el árbol de categorías.
  * `widget-catalog`: Emite el catálogo de widgets: orden de widgets por clase (además de las familias autogrow/inputcount) con un catalog_version basado en el hash del contenido.
  * `refresh`: Vuelve a obtener los datos de anotación de nodos (pack/labels/cloud_disabled) desde Comfy-Org/comfy-complete.



### `extension`

Activa o desactiva el código frontend de un paquete de nodos personalizados (sin reiniciar; recarga la página). **Uso** :
    
    
    $ comfy extension [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `list`: Lista las carpetas de nodos personalizados que sirven código frontend e indica si cada una está activada.
  * `disable`: Evita que se cargue el código frontend de una carpeta de nodos personalizados (recarga la página para aplicar).
  * `enable`: Permite que el código frontend de una carpeta de nodos personalizados se vuelva a cargar (recarga la página para aplicar).



### `templates`

Explora la galería de plantillas de flujos de trabajo de Comfy. **Uso** :
    
    
    $ comfy templates [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `ls`: Lista las plantillas de la galería.
  * `show`: Muestra todos los detalles de una plantilla por nombre.
  * `refresh`: Vuelve a descargar templates/index.json en la caché local.
  * `fetch`: Obtiene el JSON del flujo de trabajo de una plantilla desde la galería curada.
  * `get`: Resuelve UNA plantilla con los filtros de `templates ls` y obtiene su flujo de trabajo en la misma llamada.
  * `check`: Indica si una plantilla de la galería se puede ejecutar en ESTA instalación: qué modelos están presentes y cuáles faltan localmente, si necesita acceso a la API de socios y qué nodos personalizados declara.



### `knowledge`

Inspecciona el paquete curado de conocimiento de modelos: estado, resolución de un alias y selecciones clasificadas por capacidad. **Uso** :
    
    
    $ comfy knowledge [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `status`: Informa qué paquete de conocimiento está cargado, de dónde proviene y cuál es su tamaño.
  * `authoring`: Carga un fragmento acotado de conocimiento para la creación de nodos personalizados.
  * `resolve`: Resuelve un alias o id de modelo (p. ej. ‘Kling 3.0’, minimax-h3) a su fila de conocimiento.
  * `pick`: Selecciones de modelos clasificadas o rutas de descubrimiento sin clasificar; omítelo para listar todas las capacidades.



### `workflow`

Edición basada en slots de flujos de trabajo de ComfyUI en formato frontend. **Uso** :
    
    
    $ comfy workflow [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `slots`: Lista los slots que un flujo de trabajo expone y que un agente puede ajustar.
  * `set-slot`: Aplica uno o más reemplazos de slots a un flujo de trabajo en el mismo archivo (o con —stdout).
  * `vary`: Genera N variantes de un flujo de trabajo a partir de una lista de valores por slot.
  * `notes`: Lista las notas de documentación (nodos Note/MarkdownNote) que incluye un flujo de trabajo.
  * `print`: Representa un flujo de trabajo como una línea de código similar a Python por nodo, con un mapa de binding -> id de nodo.
  * `list`: Lista los flujos de trabajo guardados (almacén en la nube, o /userdata local de ComfyUI con —where local).
  * `get`: Obtiene el contenido de un flujo de trabajo guardado (nube, o local con —where local); escribe JSON en —out o en stdout.
  * `save`: Guarda un JSON de flujo de trabajo en el almacén de flujos guardados (nube, o /userdata local de ComfyUI con —where local).
  * `delete`: Elimina un flujo de trabajo guardado (nube, o /userdata local de ComfyUI con —where local).
  * `validate`: Valida un flujo de trabajo en formato API sin enviarlo.
  * `compose`: Compone un plano YAML de fragmentos en un único flujo de trabajo en formato API.
  * `decompose`: Proyecta un flujo de trabajo (plantilla o JSON de API) en un fragmento reutilizable: la operación inversa de compose.
  * `insert-workflow`: Inserta un flujo de trabajo completo; emite una operación insert_workflow.
  * `add-node`: Agrega un nodo al grafo; emite una operación add_node.
  * `connect`: Conecta un slot de salida con un slot de entrada; emite una operación connect.
  * `disconnect`: Quita la conexión de un slot de entrada; emite una operación disconnect.
  * `set-widget`: Establece un widget por nombre (`<id>.<widget>`); emite una operación set_widget.
  * `set-node-field`: Establece o borra un campo duradero de un nodo (title/mode/flags.collapsed/flags.pinned); emite una operación set_node_field (PROPUESTO, op-vocabulary-v1 §1.8).
  * `delete-node`: Elimina un nodo y sus conexiones; emite una operación delete_node.
  * `delete-nodes`: Elimina N nodos en una única escritura atómica; emite una operación delete_node por id (todo o nada).
  * `clear`: Quita todos los nodos, las conexiones y los grupos; emite una operación clear.
  * `reset-doc`: Restablece el documento a la línea base vacía: nodos, ids Y el historial de reproducción.
  * `ls-nodes`: Lista los nodos (id/tipo/título) de un archivo de flujo de trabajo.
  * `apply`: Aplica una receta o un lote de ediciones en una sola pasada; admite alias de nodos y —param.
  * `capture`: Proyecta un flujo de trabajo en una receta reutilizable (el lote de operaciones que lo reconstruye).
  * `foreach`: Instancia una receta sobre N conjuntos de parámetros → N flujos de trabajo (generación masiva).
  * `check`: Comprueba si Comfy Cloud ejecuta un flujo de trabajo tal cual, con reasignaciones de modelos o solo con una compilación.
  * `fragment`: Inspecciona y valida fragmentos de flujos de trabajo.



### `manager`

Activa o desactiva y configura ComfyUI-Manager (ciclo de vida, no actualizaciones). **Uso** :
    
    
    $ comfy manager [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `disable`: Desactiva ComfyUI-Manager por completo
  * `enable-gui`: Activa ComfyUI-Manager con la nueva interfaz gráfica
  * `disable-gui`: Desactiva la interfaz gráfica de ComfyUI-Manager (Manager sigue activado, sin interfaz)
  * `enable-legacy-gui`: Activa ComfyUI-Manager con la interfaz gráfica heredada
  * `migrate-legacy`: Migra la instalación heredada de ComfyUI-Manager clonada con git a .disabled
  * `uv-compile-default`: Define si —uv-compile se usa de forma predeterminada en las operaciones con nodos personalizados
  * `clear`: Borra la acción de inicio reservada en ComfyUI-Manager



### `pr-cache`

Administra la caché de PR. **Uso** :
    
    
    $ comfy pr-cache [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `list`: Lista las compilaciones de PR en caché
  * `clean`: Limpia la caché de PR



### `code-search`

Busca código en los repositorios de ComfyUI. **Uso** :
    
    
    $ comfy code-search [OPTIONS] QUERY
    

**Argumentos** :

  * `QUERY`: Consulta de búsqueda (admite la sintaxis de Sourcegraph). De forma predeterminada busca coincidencias en archivos; pasa tu propio filtro `type:` (p. ej. `type:commit`) para reemplazar ese comportamiento. El espacio en blanco no es un AND fiable: que `seedWidget serializeValue` coincida con ambos términos o con una sola frase literal depende del valor predeterminado de tipo de patrón del servicio, que este comando no fija. Combina varios conceptos con `AND` explícito (`seedWidget AND serializeValue`) para obtener el mismo resultado independientemente de ese valor predeterminado. [requerido]

**Opciones** :

  * `--repo TEXT` / `-r`: Filtra por repositorio (p. ej. ComfyUI, Comfy-Org/ComfyUI)
  * `--count INT RANGE` / `-n`: Número máximo de resultados [predeterminado: 20]
  * `--json` / `-j`: Muestra los resultados como JSON
  * `--agent`: Marca una consulta creada por un agente con una indicación de servicio de mejor esfuerzo para excluirla del seguimiento y las tendencias de consultas
  * `--help`: Muestra este mensaje y sale.



### `code-search-context`

Lee un rango acotado de un resultado de búsqueda de código fijado. **Uso** :
    
    
    $ comfy code-search-context [OPTIONS]
    

**Opciones** :

  * `--repo TEXT`: Repositorio fijado de GitHub en formato propietario/nombre [requerido]
  * `--commit TEXT`: SHA de commit completo de 40 caracteres [requerido]
  * `--file TEXT`: Ruta del archivo relativa al repositorio [requerido]
  * `--start-line INT RANGE` [requerido]
  * `--end-line INT RANGE` [requerido]
  * `--json` / `-j`
  * `--help`: Mostrar este mensaje y salir.



### `tracking`

Administra las configuraciones de seguimiento de analíticas. **Uso** :
    
    
    $ comfy tracking [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `enable`: Optar por las analíticas de uso anónimo.
  * `disable`: Renunciar a las analíticas de uso anónimo.



### `cloud`

Comfy Cloud: inicia sesión, dirige comandos, inspecciona la sesión. **Uso** :
    
    
    $ comfy cloud [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `login`: Iniciar sesión en Comfy Cloud desde tu navegador (OAuth + PKCE).
  * `logout`: Cerrar sesión de Comfy Cloud: borra la sesión OAuth local y revoca todas las sesiones de nodos socio de ese inicio de sesión, lo que también termina la renovación de tokens de los trabajos de Cloud enviados con ella.
  * `whoami`: Mostrar el estado actual de inicio de sesión en Comfy Cloud.
  * `status`: Mostrar el espacio de trabajo actual de Comfy Cloud, el saldo de créditos, el nivel de suscripción, el límite de concurrencia y la sugerencia de mejora.
  * `set-base-url`: Guardar una URL base personalizada de Comfy Cloud (p. ej. un entorno de vista previa de PR).
  * `set-key`: Guardar una clave API de Comfy Cloud (ruta de prueba; el inicio de sesión canónico es `comfy cloud login`).



### `auth`

Administra los tokens de API para los hosts de modelos (Civitai, Hugging Face). **Uso** :
    
    
    $ comfy auth [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `list`: Listar los proveedores de claves API de terceros (civitai, huggingface).
  * `set`: Establecer o reemplazar el token de API de un host de modelos de terceros.
  * `remove`: Eliminar un token de API de terceros almacenado.



### `jobs`

Lista, inspecciona y observa en vivo los prompts de ComfyUI. **Uso** :
    
    
    $ comfy jobs [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `ls`: Listar trabajos: envíos asíncronos rastreados localmente + cola e historial del servidor, limitado al destino resuelto de —where (usa —all para todos los destinos).
  * `status`: Mostrar el estado de un único prompt_id (local o —where cloud).
  * `wait`: Bloquear hasta que TODOS los prompt_id dados alcancen un estado terminal; emitir un resumen.
  * `cancel`: Cancelar un trabajo.
  * `watch`: Seguir en vivo los eventos de ejecución de un prompt_id (WS local / sondeo en cloud).



### `build`

Empaqueta un entorno local de ComfyUI en un build serverless. **Uso** :
    
    
    $ comfy build [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `init`: Escanear una instalación local de ComfyUI y escribir una especificación comfy-build.
  * `update`: Volver a escanear la instalación local y reescribir la definición de la especificación de build.
  * `push`: Enviar la especificación comfy-build local al builder.
  * `pull`: Reemplazar la especificación local con un Build obtenido, conservando las identidades de los recursos locales.
  * `status`: Informar qué tan lejos está la especificación local del Build remoto y de la instalación.
  * `ls`: Listar los builds que puedes ver: los tuyos, o los de todos los miembros en empresa.
  * `quota`: Mostrar las releases y los despliegues activos que tiene el espacio de trabajo, frente a sus límites.
  * `show`: Mostrar un build y su definición completa.
  * `validate`: Validar la especificación comfy-build local sin contactar al builder.
  * `delete`: Eliminar un build (eliminación lógica).
  * `release`: Inspeccionar y cortar releases de Build.
  * `refs`: Inspeccionar los catálogos de referencia del Builder.



### `deploy`

Crea y administra despliegues serverless. **Uso** :
    
    
    $ comfy deploy [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `run`: Enviar un flujo de trabajo en formato API a un despliegue listo.
  * `scale`: Editar los límites de workers de un despliegue o la configuración de cómputo detenido.
  * `stop`: Pausar un despliegue conservando su endpoint y sus modelos preparados.
  * `start`: Reanudar un despliegue detenido o fallido.
  * `delete`: Encolar el desmontaje y la eliminación lógica del registro de un despliegue.
  * `ls`: Listar los despliegues de este Build, o de todo el espacio de trabajo.
  * `show`: Mostrar el registro sin procesar del plano de control de un despliegue.
  * `logs`: Mostrar la instantánea de registros de ComfyUI capturada de un despliegue.
  * `events`: Mostrar los eventos de estado de un despliegue en el orden del servidor.
  * `status`: Informar el estado de salud del despliegue, la frescura de la release y la actividad de servicio de este Build.
  * `up`: Crear o reconciliar un despliegue para la release de Build seleccionada.
  * `promote`: Mover TARGET a la release que sirve SOURCE, conservando el id y la URL de TARGET.
  * `rollback`: Mover un despliegue a una release anterior, conservando su id y su URL.
  * `cancel`: Terminar la actualización que espera un despliegue; este sigue sirviendo la release que sirve.
  * `rename`: Dar un nuevo nombre a un despliegue, conservando su id y su URL.
  * `history`: Listar las releases que ejecutó un despliegue, más recientes primero, con lo que las movió.
  * `refs`: Inspeccionar los catálogos de referencia de despliegues.
  * `models`: Agregar archivos de modelos directamente a un despliegue, listarlos y quitarlos.



### `project`

Convenciones de proyecto: init y status. **Uso** :
    
    
    $ comfy project [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `init`: Inicializar la convención project/1 aquí: marcador comfy.yaml + directorios convencionales.
  * `status`: Mostrar el proyecto rector: valores predeterminados, planos, recursos frente al lock, ejecuciones recientes.



### `assets`

Envía los recursos del proyecto al destino de ejecución (local o cloud) y los rastrea en el lock. **Uso** :
    
    
    $ comfy assets [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `push`: Subir los archivos modificados de assets/ al destino de ejecución y registrarlos en el lock.
  * `library`: Explorar tu biblioteca de recursos de Comfy Cloud (listar, tomar prestado, subir).



### `agent`

El agente local de comfy: a qué puede llegar y cómo dejarlo llegar más lejos. **Uso** :
    
    
    $ comfy agent [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `permissions`: Mostrar las solicitudes del agente que esperan aprobación, las carpetas y los hosts aprobados, y el sandbox de un agente en ejecución.
  * `allow`: Aprobar una de las solicitudes pendientes del agente (—approve `<id>`), o dejar que llegue a una carpeta (—path) o a un host (—host).
  * `deny`: Rechazar una de las solicitudes pendientes del agente; no se aprueba nada y la solicitud se descarta.



### `skills`

Instala las habilidades del agente comfy en Claude Code, Cursor, Aider y cualquier herramienta compatible con AGENTS.md. **Uso** :
    
    
    $ comfy skills [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Mostrar este mensaje y salir.

**Comandos** :

  * `install`: Escribir las habilidades de comfy en Claude Code, Cursor y AGENTS.md.
  * `uninstall`: Quitar las habilidades de comfy de Claude Code, Cursor y AGENTS.md.
  * `list`: Listar las habilidades que escribe `comfy skills install` (comfy, comfy-debug, comfy-relay, comfy-director, comfy-build, comfy-deploy, comfy-custom-nodes, comfy-run-on-cloud), más las habilidades de referencia que `comfy skills show` lee a demanda.
  * `show`: Imprimir un SKILL.md incluido o de referencia en stdout (predeterminado: comfy).
  * `status`: Mostrar qué habilidades están instaladas en Claude Code / Cursor / AGENTS.md.
  * `validate`: Validar un directorio de habilidad o un SKILL.md contra el contrato de formato.



## Generar (nodos asociados): Beta

**`comfy generate` está en beta.** Los nombres de las opciones, los alias de modelos y los formatos de salida pueden cambiar. Los endpoints de los nodos asociados subyacentes son estables; la interfaz de la CLI todavía está evolucionando. Envía tu retroalimentación en el [repositorio de comfy-cli en GitHub](https://github.com/Comfy-Org/comfy-cli/issues).

**Uso** :
    
    
    $ comfy generate [OPTIONS] <MODEL_OR_ACTION> [--<param> value]...
    

`<MODEL_OR_ACTION>` es una de las siguientes opciones:

  * Un **alias de modelo** (p. ej. `flux-pro`, `ideogram-edit`, `kling`, `dalle`): llama directamente a ese modelo de socio.
  * Una **acción reservada** : `list`, `schema`, `refresh`, `upload`, `resume`, `consent`.

Cualquier cosa que no esté en el conjunto reservado se trata como un alias de modelo y la solicitud se envía a ese endpoint del socio. **Autenticación** : Ejecuta `comfy cloud login`, configura la variable de entorno `COMFY_API_KEY` (tiene prioridad sobre la sesión) o pasa `--api-key <KEY>` en cada llamada. Obtén una clave en [platform.comfy.org](https://platform.comfy.org). **Opciones de nivel de ejecución** (funcionan con cualquier modelo):

  * `--download PATH`: Guarda la imagen/video del resultado en `PATH`.
  * `--async`: Envía y devuelve un ID de trabajo de inmediato en lugar de sondear hasta que termine. Reanúdalo más tarde con `comfy generate resume <model> <job_id>`.
  * `--json`: Emite la respuesta sin procesar de la API como JSON (útil para scripting).
  * `--timeout SECONDS`: Anula el tiempo de espera de sondeo predeterminado de 300 s.
  * `--api-key KEY`: Clave API en línea (anula `COMFY_API_KEY`).
  * `--yes`: Omite la confirmación del gasto de créditos. Hace falta con `--json` y en ejecuciones sin TTY, salvo que ya hayas guardado el consentimiento con `comfy generate consent always`.
  * `--emit-workflow PATH`: Escribe un flujo de trabajo ejecutable en formato de frontend en `PATH`, en lugar de llamar al proxy del socio. Solo lo admiten los modelos con `emit_supported` en true, y `comfy --json generate list` lo indica para cada modelo.
  * `--emit-ops`: Junto con `--emit-workflow`, escribe también un lote de operaciones en el sobre JSON. Usa `--actor ID` y `--base-version N` para identificar el lote.

**Ejemplos** :
    
    
    comfy generate flux-pro --prompt "a cat on the moon" --width 1024 --height 1024 --download cat.png
    comfy generate ideogram-edit --image cat.png --mask m.png --prompt "add sunglasses" --rendering_speed TURBO
    comfy generate kling --prompt "a paper boat drifting at dusk" --duration 5 --download boat.mp4
    

### `list`

Lista los modelos de socios disponibles con sus alias cortos. **Uso** :
    
    
    $ comfy generate list [OPTIONS]
    

**Opciones** :

  * `--partner TEXT` / `-p TEXT`: Filtrar por socio (p. ej. `bfl`, `kling`, `ideogram`, `openai`).
  * `--category TEXT` / `--style TEXT` / `-c TEXT`: Filtrar por categoría (p. ej. `text-to-image`, `image-edit`, `inpaint`, `upscale`, `text-to-video`, `image-to-video`).
  * `--query TEXT` / `-q TEXT`: Coincidencia de subcadena con el id/resumen del modelo.



### `schema`

Muestra los parámetros de un modelo específico, incluidos los indicadores requeridos/opcionales, los tipos, los valores predeterminados y un ejemplo de invocación. **Uso** :
    
    
    $ comfy generate schema <MODEL>
    

**Ejemplo** :
    
    
    comfy generate schema flux-pro
    comfy generate schema kling-i2v
    

### `refresh`

Actualiza el catálogo local de modelos en caché a partir de la especificación OpenAPI de la nube. Es útil cuando se agregan nuevos modelos de socios. **Uso** :
    
    
    $ comfy generate refresh
    

### `upload`

Sube un archivo local (o reubica una URL remota) al almacenamiento de Comfy e imprime la URL firmada. La mayoría de los modelos aceptan rutas de archivo locales directamente; esto es para los casos en que quieres la URL de forma explícita (p. ej., para reutilizar el mismo recurso en varias llamadas). **Uso** :
    
    
    $ comfy generate upload <FILE_OR_URL> [--json]
    

**Ejemplo** :
    
    
    comfy generate upload ./photo.jpg
    comfy generate upload ./photo.jpg --json
    

**Los recursos de referencia se eliminan automáticamente después de 24 horas.** Los archivos subidos (ya sea mediante `comfy generate upload` o de forma implícita cuando pasas una ruta de archivo local a un modelo) se almacenan en un bucket GCS administrado por Comfy (`api-nodes-prod`) y solo son accesibles mediante una URL firmada. Los objetos se eliminan automáticamente **1 día después de la subida** por una regla de ciclo de vida del bucket. Si necesitas que un recurso persista en tareas asíncronas de larga duración, vuelve a subirlo antes de cada tarea, o alójalo tú mismo y pasa la URL directamente.

### `resume`

Reanuda una tarea asíncrona enviada anteriormente (normalmente una tarea de video enviada con `--async`). Sondea hasta que el resultado esté listo y, opcionalmente, lo descarga. **Uso** :
    
    
    $ comfy generate resume <MODEL> <JOB_ID> [--download PATH] [--json]
    

**Ejemplo** :
    
    
    comfy generate resume luma 7c3f9e2a --download out.mp4
    

### `consent`

Muestra o guarda la confirmación del gasto de créditos. Sin argumentos muestra la configuración actual. `comfy generate consent always` guarda la confirmación automática y `comfy generate consent ask` vuelve a preguntar siempre. **Uso** :
    
    
    $ comfy generate consent [show|always|ask]
    

### Alias de modelos (seleccionados)

Los siguientes alias cortos se aceptan como `<MODEL>`. Ejecuta `comfy generate list` para ver el catálogo completo y actualizado. **Populares** :

Alias| Socio| Categoría  
---|---|---  
`nano-banana`| Google (Gemini Flash Image)| text-to-image / image-edit  
`seedance`| ByteDance| text-to-video / image-to-video (async)  
`grok`, `grok-edit`| xAI| text-to-image / image-edit  
`grok-video`| xAI| text-to-video (async)  
  
**Todo lo demás** :

Alias| Socio| Categoría  
---|---|---  
`flux-pro`, `flux-ultra`, `flux-2`| BFL| text-to-image (async)  
`flux-kontext`, `flux-kontext-max`| BFL| image-edit (async)  
`flux-fill`, `flux-expand`| BFL| inpaint / outpaint  
`ideogram`, `ideogram-edit`, `ideogram-remix`, `ideogram-reframe`, `ideogram-bg`| Ideogram| text-to-image / image-edit  
`dalle`, `dalle-edit`| OpenAI| text-to-image / image-edit  
`recraft`, `recraft-vectorize`, `recraft-rmbg`, `recraft-replace-bg`, `recraft-i2i`, `recraft-inpaint`, `recraft-upscale`, `recraft-upscale-creative`| Recraft| text-to-image / image-edit  
`reve`, `reve-edit`| Reve| text-to-image / image-edit  
`runway`| Runway| text-to-image  
`kling`, `kling-i2v`, `kling-extend`, `kling-lipsync`| Kling| text-to-video / image-to-video / video-extend / lipsync (async)  
`luma`, `luma-i2v`| Luma| text-to-video / image-to-video (async)  
`hailuo`| MiniMax| text-to-video (async)  
`runway-i2v`| Runway| image-to-video (async)  
`moonvalley-t2v`, `moonvalley-i2v`| Moonvalley| text-to-video / image-to-video (async)  
`pika`, `pika-i2v`| Pika| text-to-video / image-to-video (async)  
`vidu`, `vidu-i2v`, `vidu-extend`| Vidu| text-to-video / image-to-video / video-extend (async)  
  
## Nodos

**Uso** :
    
    
    $ comfy node [OPTIONS] COMMAND [ARGS]...
    

Administra nodos personalizados. **Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `save-snapshot`: Guarda una instantánea del entorno actual de ComfyUI.
  * `restore-snapshot`: Restaura una instantánea desde un archivo de instantánea.
  * `restore-dependencies`: Restaura las dependencias de los nodos personalizados instalados.
  * `update-cache`: Fuerza la descarga de datos remotos y llena la caché local del Administrador (bloqueante).
  * `show`: Muestra la lista de nodos.
  * `simple-show`: Muestra la lista de nodos en modo simple.
  * `install`: Instala nodos personalizados.
  * `reinstall`: Reinstala nodos personalizados.
  * `uv-sync`: Resuelve e instala en lote todas las dependencias de los nodos personalizados mediante uv (requiere ComfyUI-Manager v4.1+).
  * `uninstall`: Desinstala nodos personalizados.
  * `update`: Actualiza nodos personalizados.
  * `disable`: Deshabilita nodos personalizados.
  * `enable`: Habilita nodos personalizados.
  * `fix`: Corrige las dependencias de los nodos personalizados.
  * `install-deps`: Instala dependencias desde un archivo de dependencias (`.json`) o un flujo de trabajo (`.png` / `.json`).
  * `deps-in-workflow`: Genera un archivo de dependencias a partir de un flujo de trabajo (`.json` / `.png`).
  * `deps`: Reporta los requisitos de Python declarados por cada paquete frente a las versiones instaladas en el venv del espacio de trabajo (solo lectura).
  * `validate`: Valida este nodo personalizado para publicarlo en el registro.
  * `publish`: Publica el nodo en el registro.
  * `init`: Inicializa el andamiaje de un nodo personalizado.
  * `pack`: Empaqueta el nodo actual en un archivo zip usando los archivos rastreados por git y respetando los patrones de `.comfyignore`.
  * `scaffold`: Crea un nuevo proyecto de nodo personalizado de ComfyUI usando cookiecutter.
  * `bisect`: Realiza una bisección de los nodos personalizados para encontrar el nodo culpable.



### `save-snapshot`

Guarda una instantánea del entorno actual de ComfyUI. **Uso** :
    
    
    $ comfy node save-snapshot [OPTIONS]
    

**Opciones** :

  * `--output TEXT`: Especifica la ruta del archivo de salida. (.json/.yaml)
  * `--help`: Muestra este mensaje y sale.



### `restore-snapshot`

Restaura una instantánea desde un archivo de instantánea. **Uso** :
    
    
    $ comfy node restore-snapshot [OPTIONS] PATH
    

**Argumentos** :

  * `PATH`: Archivo de instantánea que se va a restaurar. [requerido]

**Opciones** :

  * `--pip-non-url` / `--no-pip-non-url`: Restaura los paquetes pip registrados en PyPI.
  * `--pip-non-local-url` / `--no-pip-non-local-url`: Restaura los paquetes pip registrados en URL web.
  * `--pip-local-url` / `--no-pip-local-url`: Restaura los paquetes pip especificados por rutas locales.
  * `--fast-deps`: Usa el instalador de dependencias rápido (uv), igual que `comfy install --fast-deps`. Para restaurar instantáneas, ejecuta la ruta rápida de uv-compile (requiere ComfyUI-Manager v4.1+).
  * `--uv-compile` / `--no-uv-compile`: Después de restaurar, resuelve en lote todas las dependencias mediante uv pip compile (requiere ComfyUI-Manager v4.1+).
  * `--help`: Muestra este mensaje y sale.



### `restore-dependencies`

Restaura las dependencias de los nodos personalizados instalados. **Uso** :
    
    
    $ comfy node restore-dependencies [OPTIONS]
    

**Opciones** :

  * `--uv-compile` / `--no-uv-compile`: Después de restaurar, resuelve en lote todas las dependencias mediante uv pip compile (requiere ComfyUI-Manager v4.1+).
  * `--help`: Muestra este mensaje y sale.



### `update-cache`

Fuerza la descarga de datos remotos y llena la caché local del Administrador (bloqueante). **Uso** :
    
    
    $ comfy node update-cache [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `show`

Muestra la lista de nodos. **Uso** :
    
    
    $ comfy node show [OPTIONS] TARGET
    

**Argumentos** :

  * `TARGET`: Objetivo a mostrar: `installed`, `enabled`, `not-installed`, `disabled`, `all`, `snapshot`, `snapshot-list` o `agent-created`. [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `simple-show`

Muestra la lista de nodos en modo simple. **Uso** :
    
    
    $ comfy node simple-show [OPTIONS] TARGET
    

**Argumentos** :

  * `TARGET`: Objetivo a mostrar: `installed`, `enabled`, `not-installed`, `disabled`, `all`, `snapshot`, `snapshot-list` o `agent-created`. [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `install`

Instala nodos personalizados. **Uso** :
    
    
    $ comfy node install [OPTIONS] NODES...
    

**Argumentos** :

  * `NODES...`: Lista de nodos personalizados para instalar [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--fast-deps`: Usa el nuevo instalador de dependencias rápido
  * `--no-deps`: Omite la instalación de dependencias
  * `--uv-compile` / `--no-uv-compile`: Después de instalar, resuelve en lote todas las dependencias mediante uv pip compile (requiere ComfyUI-Manager v4.1+).
  * `--exit-on-fail`: Sale si hay un error
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `reinstall`

Reinstala nodos personalizados. **Uso** :
    
    
    $ comfy node reinstall [OPTIONS] NODES...
    

**Argumentos** :

  * `NODES...`: Lista de nodos personalizados para reinstalar [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--fast-deps`: Usa el nuevo instalador de dependencias rápido
  * `--uv-compile` / `--no-uv-compile`: Después de reinstalar, resuelve en lote todas las dependencias mediante uv pip compile (requiere ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `uv-sync`

Resuelve e instala en lote todas las dependencias de los nodos personalizados mediante uv (requiere ComfyUI-Manager v4.1+). **Uso** :
    
    
    $ comfy node uv-sync [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `uninstall`

Desinstala nodos personalizados. **Uso** :
    
    
    $ comfy node uninstall [OPTIONS] NODES...
    

**Argumentos** :

  * `NODES...`: Lista de nodos personalizados para desinstalar [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `update`

Actualiza nodos personalizados. Para actualizar ComfyUI en sí o la CLI, usa `comfy update`. **Uso** :
    
    
    $ comfy node update [OPTIONS] NODES...
    

**Argumentos** :

  * `NODES...`: `all`, o la lista de nodos personalizados para actualizar. `all` también actualiza ComfyUI primero. [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--uv-compile` / `--no-uv-compile`: Después de actualizar, resuelve en lote todas las dependencias mediante uv pip compile (requiere ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `disable`

Deshabilita nodos personalizados. **Uso** :
    
    
    $ comfy node disable [OPTIONS] NODES...
    

**Argumentos** :

  * `NODES...`: `all`, o la lista de nodos personalizados para deshabilitar [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `enable`

Habilita nodos personalizados. **Uso** :
    
    
    $ comfy node enable [OPTIONS] NODES...
    

**Argumentos** :

  * `NODES...`: `all`, o la lista de nodos personalizados para habilitar [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `fix`

Corrige las dependencias de los nodos personalizados. **Uso** :
    
    
    $ comfy node fix [OPTIONS] NODES...
    

**Argumentos** :

  * `NODES...`: `all`, o la lista de nodos personalizados para corregir [requerido]

**Opciones** :

  * `--channel TEXT`: Especifica el modo de operación
  * `--uv-compile` / `--no-uv-compile`: Después de corregir, resuelve en lote todas las dependencias mediante uv pip compile (requiere ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `install-deps`

Instala dependencias desde un archivo de dependencias (`.json`) o un flujo de trabajo (`.png` / `.json`). **Uso** :
    
    
    $ comfy node install-deps [OPTIONS]
    

**Opciones** :

  * `--deps TEXT`: Archivo de especificación de dependencias (.json)
  * `--workflow TEXT`: Archivo de flujo de trabajo (.json/.png)
  * `--channel TEXT`: Especifica el modo de operación
  * `--uv-compile` / `--no-uv-compile`: Después de instalar, resuelve en lote todas las dependencias mediante uv pip compile (requiere ComfyUI-Manager v4.1+).
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `deps-in-workflow`

Genera un archivo de dependencias a partir de un flujo de trabajo (`.json` / `.png`). **Uso** :
    
    
    $ comfy node deps-in-workflow [OPTIONS]
    

**Opciones** :

  * `--workflow TEXT`: Archivo de flujo de trabajo (.json/.png) [requerido]
  * `--output TEXT`: Archivo de salida (.json) [requerido]
  * `--channel TEXT`: Especifica el modo de operación
  * `--mode TEXT`: `remote`, `local` o `cache`.
  * `--help`: Muestra este mensaje y sale.



### `deps`

Reporta los requisitos de Python declarados por cada paquete frente a las versiones instaladas en el venv del espacio de trabajo (solo lectura). **Uso** :
    
    
    $ comfy node deps [OPTIONS] [PACK_NAMES]...
    

**Argumentos** :

  * `PACK_NAMES...`: Nombres de directorio de los paquetes sobre los que reportar (sin distinguir mayúsculas y minúsculas). Omítelo para reportar todos los paquetes instalados.

**Opciones** :

  * `--registry TEXT`: ID de nodo del registro de un paquete aún no instalado que se va a incluir, para poder comprobar si sus dependencias declaradas tienen conflictos antes de instalarlo. Se puede repetir y se suma a los nombres de paquete anteriores. Siempre reporta la última versión publicada del paquete: el registro no expone ningún endpoint de solo lectura para las dependencias de una versión fijada. No instala nada.
  * `--refresh`: Omite la caché de 1 h de las consultas al registro (solo afecta a `--registry`).
  * `--help`: Muestra este mensaje y sale.



### `validate`

Valida este nodo personalizado para publicarlo en el registro. **Uso** :
    
    
    $ comfy node validate [OPTIONS]
    

**Opciones** :

  * `--agent-pack`: También ejecuta la comprobación de higiene del agent-pack, solo a modo de aviso. Se ejecuta por sí sola cuando el paquete lleva el registro de instalación del agente local o un nombre de extensión `agent.`.
  * `--help`: Muestra este mensaje y sale.



### `publish`

Publica el nodo en el registro. **Uso** :
    
    
    $ comfy node publish [OPTIONS]
    

**Opciones** :

  * `--token TEXT`: Token de acceso personal para publicar
  * `--changelog TEXT`: Texto del registro de cambios para esta versión, que se muestra en la sección Updates del registro (variable de entorno: `COMFY_NODE_CHANGELOG`).
  * `--changelog-file TEXT`: Lee el registro de cambios de esta versión desde un archivo; usa `-` para leer de stdin. Es mutuamente excluyente con `--changelog`.
  * `--help`: Muestra este mensaje y sale.



### `init`

Inicializa el andamiaje de un nodo personalizado. **Uso** :
    
    
    $ comfy node init [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `pack`

Empaqueta el nodo actual en un archivo zip usando los archivos rastreados por git y respetando los patrones de `.comfyignore`. **Uso** :
    
    
    $ comfy node pack [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `scaffold`

Crea un nuevo proyecto de nodo personalizado de ComfyUI usando cookiecutter. **Uso** :
    
    
    $ comfy node scaffold [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `bisect`

Realiza una bisección de los nodos personalizados para encontrar el nodo culpable. **Uso** :
    
    
    $ comfy node bisect [OPTIONS] COMMAND [ARGS]...
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `start`: Inicia una nueva sesión de bisección con nodos fijados opcionales que se habilitan siempre, y argumentos de inicio de ComfyUI opcionales.
  * `good`: Marca el conjunto activo actual como bueno, lo que indica que el problema está fuera del conjunto de prueba.
  * `bad`: Marca el conjunto activo actual como malo, lo que indica que el problema está dentro del conjunto de prueba.
  * `reset`: Restablece la sesión de bisección actual.



#### `start`

Inicia una nueva sesión de bisección con nodos fijados opcionales que se habilitan siempre, y argumentos de inicio de ComfyUI opcionales. **Uso** :
    
    
    $ comfy node bisect start [OPTIONS] [EXTRA_ARGS]...
    

**Argumentos** :

  * `EXTRA_ARGS...`: Argumentos adicionales que se pasan al inicio de ComfyUI.

**Opciones** :

  * `--pinned-nodes TEXT`: Los nodos fijados siempre se habilitan durante la bisección
  * `--help`: Muestra este mensaje y sale.



#### `good`

Marca el conjunto activo actual como bueno, lo que indica que el problema está fuera del conjunto de prueba. **Uso** :
    
    
    $ comfy node bisect good [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



#### `bad`

Marca el conjunto activo actual como malo, lo que indica que el problema está dentro del conjunto de prueba. **Uso** :
    
    
    $ comfy node bisect bad [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



#### `reset`

Restablece la sesión de bisección actual. **Uso** :
    
    
    $ comfy node bisect reset [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



## Modelos

**Uso** :
    
    
    $ comfy model [OPTIONS] COMMAND [ARGS]...
    

Administra modelos: archivos locales en el disco y también descubrimiento en el backend y la nube. **Opciones** :

  * `--help`: Muestra este mensaje y sale.

**Comandos** :

  * `download`: Descarga un archivo de modelo desde una URL
  * `download-status`: Reporta el progreso de una descarga, en segundo plano o en primer plano.
  * `downloads`: Enumera todas las descargas que conoce este espacio de trabajo, las más recientes primero.
  * `download-cancel`: Termina el worker de una descarga en segundo plano y elimina su archivo parcial.
  * `remove`: Elimina uno o varios modelos descargados por nombre o mediante selección interactiva.
  * `list`: Enumera los modelos locales del disco.
  * `list-folders`: Enumera las carpetas de modelos del backend o la nube.
  * `list-folder`: Enumera los archivos de modelo de una carpeta concreta del backend o la nube.
  * `search`: Busca modelos en la nube o en un destino local.
  * `show`: Muestra un modelo por su nombre exacto.
  * `upload`: Sube un archivo de modelo a tu biblioteca de modelos de Comfy Cloud.



### `download`

Descarga un archivo de modelo desde una URL. Si se omite `--relative-path`, un enlace de CivitAI o Hugging Face se archiva en `models/<type>/<base model>`, o en la carpeta que reporta un ComfyUI local en ejecución para ese tipo de modelo. La CLI pregunta lo que no puede deducir por sí misma, que en un enlace de Hugging Face son el tipo y el modelo base. Cualquier otra URL se guarda en `models`. **Uso** :
    
    
    $ comfy model download [OPTIONS]
    

**Opciones** :

  * `--url TEXT`: La URL desde la que se descarga el modelo. [requerido]
  * `--relative-path TEXT`: La ruta relativa desde el espacio de trabajo actual donde instalar el modelo.
  * `--filename TEXT`: El nombre de archivo con el que se guarda el modelo.
  * `--set-civitai-api-token TEXT`: Establece el token de API de CivitAI para descargar modelos.
  * `--set-hf-api-token TEXT`: Establece el token de API de Hugging Face para descargar modelos.
  * `--downloader TEXT`: Backend de descarga: `httpx` (predeterminado) o `aria2` (requiere un servidor RPC de aria2).
  * `--background`: Delega la transferencia de bytes a un worker en segundo plano y devuelve de inmediato un id de descarga. Consulta el progreso con `comfy model download-status <id>`.
  * `--help`: Muestra este mensaje y sale.



### `download-status`

Reporta el progreso de una descarga, en segundo plano o en primer plano. **Uso** :
    
    
    $ comfy model download-status [OPTIONS] DOWNLOAD_ID
    

**Argumentos** :

  * `DOWNLOAD_ID`: El id de descarga. `download --background` lo imprime al arrancar y `comfy model downloads` lo lista para cualquiera de los dos tipos. [requerido]

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `downloads`

Enumera todas las descargas que conoce este espacio de trabajo, las más recientes primero. Aparecen los dos tipos: un `comfy model download` normal reserva su destino igual que uno con `--background`, y por eso una segunda ejecución se rechaza en lugar de escribir a la vez en el mismo archivo. La tabla renderizada muestra ID, estado, porcentaje, bytes, tiempo transcurrido y destino, así que añade `--json` (`comfy --json model downloads`) cuando necesites el campo `kind`, que es lo único que distingue a los dos. La primera columna es el `ID` que toman `download-status` y `download-cancel`, así que una descarga en primer plano, que nunca lo imprime, se puede encontrar aquí. **Uso** :
    
    
    $ comfy model downloads [OPTIONS]
    

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `download-cancel`

Termina el worker de una descarga en segundo plano y elimina su archivo parcial. Solo para segundo plano: una descarga en primer plano activa se rechaza con `model_download_foreground_cancel` y la indicación de pulsar Ctrl-C en su propia terminal. Un registro en primer plano ya terminado sí se limpia aquí. **Uso** :
    
    
    $ comfy model download-cancel [OPTIONS] DOWNLOAD_ID
    

**Argumentos** :

  * `DOWNLOAD_ID`: El id de descarga. `download --background` lo imprime al arrancar y `comfy model downloads` lo lista para cualquiera de los dos tipos. [requerido]

**Opciones** :

  * `--help`: Muestra este mensaje y sale.



### `remove`

Elimina uno o varios modelos descargados por nombre o mediante selección interactiva. **Uso** :
    
    
    $ comfy model remove [OPTIONS]
    

**Opciones** :

  * `--relative-path TEXT`: La ruta relativa desde el espacio de trabajo actual donde se almacenan los modelos. [predeterminado: models]
  * `--model-names TEXT`: Lista de nombres de archivo de modelo a eliminar, separados por espacios
  * `--confirm` / `--no-confirm`: Confirma la eliminación y omite la pregunta
  * `--help`: Muestra este mensaje y sale.



### `list`

Enumera los modelos locales del disco (archivos ya descargados en el espacio de trabajo actual). Para consultar el backend o la nube usa `comfy model list-folders` o `list-folder`. **Uso** :
    
    
    $ comfy model list [OPTIONS]
    

**Opciones** :

  * `--relative-path TEXT`: La ruta relativa desde el espacio de trabajo actual donde se almacenan los modelos. [predeterminado: models]
  * `--help`: Muestra este mensaje y sale.



### `list-folders`

Enumera las carpetas de modelos del backend o la nube, en el servidor resuelto (nube: `/api/experiment/models`, servidor local: `/models`). Para los archivos que ya están en tu espacio de trabajo usa `comfy model list`. **Uso** :
    
    
    $ comfy model list-folders [OPTIONS]
    

**Opciones** :

  * `--where TEXT`: Anula el modo de enrutamiento resuelto.
  * `--host TEXT`: Host del servidor (por defecto `COMFY_LOCAL_URL` o `127.0.0.1`). Solo para destinos locales.
  * `--port INTEGER`: Puerto del servidor (por defecto `COMFY_LOCAL_URL` o `8188`). Solo para destinos locales.
  * `--help`: Muestra este mensaje y sale.



### `list-folder`

Enumera los archivos de modelo de una carpeta concreta del backend o la nube, en el servidor resuelto. Devuelve el nombre y pathIndex de cada entrada, sin información adicional. Para los archivos que ya están en tu espacio de trabajo usa `comfy model list`. **Uso** :
    
    
    $ comfy model list-folder [OPTIONS] FOLDER
    

**Argumentos** :

  * `FOLDER`: Nombre de la carpeta (por ejemplo `loras`, `checkpoints`). [requerido]

**Opciones** :

  * `--where TEXT`: Anula el modo de enrutamiento resuelto.
  * `--limit INTEGER`: Limita la salida a N filas.
  * `--host TEXT`: Host del servidor (por defecto `COMFY_LOCAL_URL` o `127.0.0.1`). Solo para destinos locales.
  * `--port INTEGER`: Puerto del servidor (por defecto `COMFY_LOCAL_URL` o `8188`). Solo para destinos locales.
  * `--help`: Muestra este mensaje y sale.



### `search`

Busca modelos. Nube: con información ampliada desde `/api/assets`. Local: coincidencia por nombre de archivo en todas las carpetas `/models`, y `--type` lo limita a una. **Uso** :
    
    
    $ comfy model search [OPTIONS]
    

**Opciones** :

  * `--text TEXT` / `-t`: Coincide con el nombre del modelo (sin distinguir mayúsculas y minúsculas). Todas las palabras deben aparecer, en cualquier orden, ignorando los separadores `-`, `_` y `.`, así que `wan 2.2` también encuentra `wan2.2_t2v_model.safetensors`. La nube acota primero con el fragmento de consulta más largo y solo recurre al escaneo que ignora separadores cuando la primera pasada no encuentra nada, así que un archivo que solo coincide tras ignorar los separadores puede pasarse por alto cuando otro archivo coincide directamente.
  * `--type TEXT`: Tipo de modelo: `lora`, `checkpoint`, `vae`, `controlnet`, etc.
  * `--limit INTEGER`: Limita el número de resultados. [predeterminado: 20]
  * `--include-public` / `--mine-only`: Solo nube: incluye recursos públicos o compartidos. En un destino local esta opción se ignora. [predeterminado: include-public]
  * `--where TEXT`: Anula el modo de enrutamiento resuelto.
  * `--host TEXT`: Host del servidor (por defecto `COMFY_LOCAL_URL` o `127.0.0.1`). Solo para destinos locales.
  * `--port INTEGER`: Puerto del servidor (por defecto `COMFY_LOCAL_URL` o `8188`). Solo para destinos locales.
  * `--help`: Muestra este mensaje y sale.



### `show`

Muestra un modelo por su nombre exacto. Presenta los dos bloques de metadatos tal cual junto a la fila proyectada. **Uso** :
    
    
    $ comfy model show [OPTIONS] NAME
    

**Argumentos** :

  * `NAME`: Nombre de archivo exacto del modelo (por ejemplo `wan2.2_vae.safetensors`). [requerido]

**Opciones** :

  * `--where TEXT`: Anula el modo de enrutamiento resuelto.
  * `--host TEXT`: Host del servidor, por coherencia con los demás verbos de `models`. `show` necesita el catálogo de recursos de la nube, así que un destino local (incluido uno indicado aquí) se reporta como no admitido.
  * `--port INTEGER`: Puerto del servidor, por coherencia con los demás verbos de `models`. `show` necesita el catálogo de recursos de la nube, así que un destino local (incluido uno indicado aquí) se reporta como no admitido.
  * `--help`: Muestra este mensaje y sale.



### `upload`

Sube un archivo de modelo `.safetensors` indicado por su nombre (hasta 25 GB) a tu biblioteca de modelos de Comfy Cloud, para que un flujo de trabajo que se ejecute en Comfy Cloud pueda cargarlo. Solo se sube el archivo indicado, y la subida solo tiene éxito cuando el hash que calcula Comfy Cloud sobre el archivo almacenado coincide con el de este archivo. Una subida interrumpida solo se reanuda al repetir el comando si el servidor admite subidas reanudables y la sesión guardada sigue correspondiendo a esta cuenta y espacio de trabajo; de lo contrario la transferencia empieza de nuevo. Ejecuta primero con `--dry-run` para ver su sha256 y si Comfy Cloud ya lo tiene. El límite de 25 GB exige subidas reanudables; si el servidor no puede reanudar, la transferencia recurre a un único PUT, que acepta hasta 2 GiB. **Uso** :
    
    
    $ comfy model upload [OPTIONS] FILE
    

**Argumentos** :

  * `FILE`: El archivo `.safetensors` que se sube. [requerido]

**Opciones** :

  * `--type TEXT`: Carpeta de modelos donde archivarlo (por ejemplo `loras`, `checkpoints`, `vae`). `comfy model list-folders --where cloud` las enumera. [requerido]
  * `--workspace TEXT`: El id del espacio de trabajo de Comfy Cloud para el que se aprobó la subida (`comfy cloud status`). Si esta sesión sube a otro, no se sube nada.
  * `--expected-sha256 TEXT`: El sha256 que reportó un `--dry-run`. Si los bytes del archivo ya no lo tienen, no se sube nada.
  * `--dry-run`: Comprueba el archivo, la carpeta, el espacio de trabajo y la biblioteca, y reporta el sha256 del archivo y si Comfy Cloud ya lo tiene; no sube nada.
  * `--yes` / `-y`: Sube sin preguntar.
  * `--where TEXT`: Anula el modo de enrutamiento resuelto.
  * `--help`: Muestra este mensaje y sale.



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/comfy-cli/reference.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/comfy-cli/reference)

[Empezar](https://docs.comfy.org/es/comfy-cli/getting-started)[Solución de problemas](https://docs.comfy.org/es/comfy-cli/troubleshooting)
