---
url: https://docs.comfy.org/es/agent-tools/in-app-agent-skills/
title: Habilidades de Comfy Agent - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:00:35.903334+00:00
---

# Habilidades de Comfy Agent - ComfyUI

> Source: https://docs.comfy.org/es/agent-tools/in-app-agent-skills/

## En esta página

Volver arriba

  * ¿Qué es una habilidad personal?
  * Crear una habilidad en el chat
  * Gestionar habilidades desde el panel del Agente
  * Campos de una habilidad
  * Límites de tamaño
  * Usar una habilidad
  * Actualizar o eliminar una habilidad
  * Guardar un archivo de habilidad existente
  * Usar una habilidad pública
  * Orientación integrada y habilidades para agentes de programación



Comfy Agent

# Habilidades de Comfy Agent

Copiar páginaCopiar página

Usa habilidades personales y públicas para dar a Comfy Agent instrucciones reutilizables para tu trabajo.

Copiar páginaCopiar página

## ¿Qué es una habilidad personal?

Una habilidad personal es un conjunto reutilizable de instrucciones para Comfy Agent. Incluye un nombre, una descripción de una línea sobre cuándo usarla y las instrucciones en sí. Usa habilidades personales para repetir instrucciones como «haz imágenes cuadradas», «usa un fondo blanco» o «revisa las conexiones entre nodos antes de ejecutar». En Comfy Cloud, las habilidades personales se guardan en tu cuenta. Con un Agente local, se guardan como archivos en la máquina que ejecuta ComfyUI. Las habilidades de Cloud y las locales no se sincronizan. El Agente carga una habilidad cuando su descripción coincide con tu solicitud o cuando la pides por su nombre.

## Crear una habilidad en el chat

Dile al Agente qué guardar, cómo llamarla y cuándo debe usarse:

> Guarda esto como una habilidad llamada product-shot: cuando pida una imagen de producto, usa un lienzo cuadrado de 1024 × 1024, un fondo gris neutro y un nodo Save Image. Valida el flujo de trabajo antes de ejecutarlo.

El Agente guarda la habilidad para mensajes futuros. Una habilidad nueva o actualizada surte efecto con tu siguiente mensaje.

## Gestionar habilidades desde el panel del Agente

El botón **Habilidades** de la barra de herramientas del cuadro de mensaje abre la lista directamente: ![Menú de habilidades de Comfy Agent abierto desde el botón Habilidades de la barra de herramientas del cuadro de mensaje: 1 Botón Habilidades, 2 Tus habilidades, 3 Habilidades de Comfy, 4 Administrar habilidades](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_skills_button_menu.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=1bb66c3f4269a775578f70962ff135c9)

  1. **Habilidades** : el botón de la barra de herramientas del cuadro de mensaje. Su menú muestra tus habilidades y las públicas.
  2. **Tus habilidades** : las que has guardado tú. En una instalación nueva muestra **No skills yet**.
  3. **Habilidades de Comfy** : las habilidades públicas, como **character-design** y **comfy-director**.
  4. **Administrar habilidades** : abre la pantalla de habilidades, donde puedes añadir, editar y eliminar habilidades.

El menú **+** del cuadro de mensaje tiene un submenú **Habilidades** que muestra las mismas habilidades: ![Menú + de Comfy Agent con el submenú Habilidades abierto: 1 Tus habilidades, 2 Habilidades de Comfy](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_skills_submenu.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=2ae4ac6726b2f55c1e3a56a397c536d7)

  1. **Tus habilidades** : las que has guardado tú. En una instalación nueva muestra **No skills yet**.
  2. **Habilidades de Comfy** : las habilidades públicas, como **character-design** y **comfy-director**.

Elige una entrada para adjuntar esa habilidad a tu mensaje. **Administrar habilidades** , al final del submenú, abre la pantalla de habilidades, donde puedes añadir, editar y eliminar habilidades. ![Pantalla de habilidades en el panel del Agente](https://mintcdn.com/dripart/yuSpbuOUO2BIWleS/images/agent_tools/agent_skills_panel.png?fit=max&auto=format&n=yuSpbuOUO2BIWleS&q=85&s=0cb6a93d510174c2435056ccbbf1fffc) El nombre de una habilidad no se puede cambiar después de guardarla: para renombrarla, elimínala y vuelve a añadirla. Si cierras el formulario sin guardar, lo que escribiste queda como borrador en este dispositivo hasta que lo guardes o lo descartes.

## Campos de una habilidad

Campo| Para qué sirve| Reglas  
---|---|---  
**Nombre**|  El identificador con el que el Agente carga la habilidad.| Hasta 64 caracteres, con letras ASCII, dígitos, `.`, `_` y `-`. Debe ser único, y los nombres de las habilidades integradas que siempre se cargan están reservados.  
**Cuándo usar**|  Una línea que indica cuándo cargar la habilidad. Viaja con cada mensaje, se use la habilidad o no.| Una sola línea de hasta 1024 caracteres. Mantenla corta.  
**Instrucciones**|  Lo que el Agente sigue una vez cargada la habilidad.| Obligatorio.  
  
## Límites de tamaño

La lista muestra el tamaño de cada habilidad en bytes. Las habilidades personales comparten un presupuesto de tamaño, y el formulario rechaza cualquier guardado que lo supere y te pide que elimines una habilidad primero.

## Usar una habilidad

Pide una habilidad por su nombre:

> Usa mi habilidad product-shot para crear un flujo de trabajo de fotografía de estudio para una zapatilla roja.

El Agente también puede seleccionar una habilidad automáticamente cuando tu solicitud coincide con su descripción. Para elegir una habilidad tú mismo, escribe `/` en el cuadro de mensaje y selecciónala en la sección **Tus habilidades** o **Habilidades de Comfy** del menú. ![Menú / de Comfy Agent: 1 Habilidades de Comfy, 2 character-design](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_skill_slash_menu.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=9d3975fd30de792e9908cad3f15d6bea)

  1. **Habilidades de Comfy** : habilidades públicas que puedes adjuntar con `/`.
  2. **character-design** : elige una entrada para adjuntar esa habilidad a tu mensaje.



## Actualizar o eliminar una habilidad

Usa el mismo nombre de habilidad para reemplazar sus instrucciones:

> Actualiza mi habilidad product-shot para que use un fondo blanco y un lienzo de 1536 × 1536.

Elimina una habilidad por su nombre:

> Elimina mi habilidad product-shot.

## Guardar un archivo de habilidad existente

Pega el contenido de tu archivo `SKILL.md` en el chat y pide al Agente que lo guarde como una habilidad personal. El Agente lee su nombre y su descripción del encabezado al inicio del archivo. La habilidad guardada está disponible desde tu siguiente mensaje.

## Usar una habilidad pública

Las habilidades públicas son habilidades compartidas que cualquiera puede usar, no solo las que tú creaste. Pide una habilidad pública por su nombre o describe lo que quieres hacer, y el Agente la usa igual que una de las tuyas:

> Usa la habilidad pública product-shot para una zapatilla roja sobre un fondo gris neutro.

## Orientación integrada y habilidades para agentes de programación

Comfy Agent incluye orientación para crear flujos de trabajo y elegir modelos. Las habilidades personales y públicas añaden instrucciones para tareas repetitivas sobre esa orientación. Las [habilidades para agentes de programación](https://docs.comfy.org/es/agent-tools/skills) se instalan por separado en herramientas como Claude Code. Instalar una allí no la agrega a Comfy Agent. No incluyas claves de API, contraseñas ni tokens de acceso en las instrucciones de las habilidades. Para saber cómo se manejan los datos, consulta [Datos y privacidad](https://docs.comfy.org/es/agent-tools/in-app-agent-data-privacy#habilidades-y-orientaci%C3%B3n).

Última modificación el 25 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/agent-tools/in-app-agent-skills.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/agent-tools/in-app-agent-skills)

[Empezar](https://docs.comfy.org/es/agent-tools/in-app-agent-installation)[Datos y privacidad](https://docs.comfy.org/es/agent-tools/in-app-agent-data-privacy)
