---
url: https://docs.comfy.org/es/basic-concepts/links/
title: Enlaces de ComfyUI: c\u00f3mo funcionan las conexiones entre nodos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:52.040018+00:00
---

# Enlaces de ComfyUI: cómo funcionan las conexiones entre nodos - ComfyUI

> Source: https://docs.comfy.org/es/basic-concepts/links/

## En esta página

Volver arriba

  * Los enlaces conectan nodos
    * Conectar dos nodos
    * Soltar un enlace en el lienzo vacío
    * Ocultar o eliminar un enlace
    * Ocultar todos los enlaces
    * Reenrutar un enlace
  * Modos de renderizado de enlaces
  * Codificación por colores



Conceptos básicos

# Enlaces de ComfyUI: cómo funcionan las conexiones entre nodos

Copiar páginaCopiar página

Aprende a conectar nodos en ComfyUI: arrastra un cable entre puertos, suéltalo en el lienzo, ocúltalo o elimínalo, añade un reroute y cambia su estilo.

Copiar páginaCopiar página

## Los enlaces conectan nodos

En ComfyUI, las líneas o curvas que se dibujan entre nodos se llaman **_enlaces_** (también conocidos como **_conexiones_** o cables). Transportan datos de la salida de un nodo a la entrada de otro y definen el flujo de tu flujo de trabajo. Todas las operaciones siguientes apuntan a lo mismo: el círculo de color en el borde de un nodo. Las salidas están en el borde derecho y las entradas, en el izquierdo.

### Conectar dos nodos

Arrastra desde un puerto de salida hasta el puerto de entrada del mismo color. Los puertos compatibles se resaltan mientras arrastras y el enlace se ajusta al soltar. Solo se conectan los puertos del mismo color, porque el color es el tipo de dato. Consulta Codificación por colores.

### Soltar un enlace en el lienzo vacío

Suelta el enlace sobre el lienzo vacío y se abre la búsqueda de Agregar Nodo, ya filtrada por el tipo de dato que llevas. Al elegir un nodo, se crea conectado. ![Búsqueda de Agregar Nodo filtrada por el tipo de dato que llevas](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/add-node-search.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=98a325e1fd29130efb012a421e9edb93) Mantén `Shift` mientras sueltas para abrir el Menú Contextual: **Agregar Nodo** , **Agregar Reenrutado** , **Buscar** y los tipos de nodo que aceptan ese dato. ![Menú contextual al soltar un enlace con Shift](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/release-context-menu.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=bdc0182df7c0ffebffb05ad4973e6a31) Ambas formas de soltar se configuran en **Configuraciones → Lite Graph → Liberación de Enlace** : una entrada para soltar sin modificadores y otra para `Shift`.

### Ocultar o eliminar un enlace

Haz clic derecho en un enlace para abrir su menú:

  * **Ocultar enlace** mantiene la conexión y oculta solo el cable, así que los datos siguen fluyendo
  * **Eliminar** quita la conexión
  * **Agregar Reenrutado** coloca un punto de reenrutado en el cable
  * **Agregar Nodo** crea un nodo conectado a la misma salida

![Menú contextual del enlace](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/link-menu.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=e3ac2b9e950fc7131e53456f5897b50b)

### Ocultar todos los enlaces

El botón de visibilidad de enlaces de la barra de herramientas del lienzo oculta todos los cables a la vez sin modificar el flujo de trabajo. Es lo mismo que poner **Modo de renderizado de enlace** en **Oculto** , y al volver a activarlo se restaura el estilo anterior.

Mostrar los enlaces es especialmente útil cuando aprendes, compartes o depuras un flujo de trabajo: dejan visible el flujo de datos de un vistazo. En flujos de trabajo finalizados que no están pensados para editarse, ocultar los enlaces reduce el desorden visual.

### Reenrutar un enlace

Cuando un flujo de trabajo se vuelve complejo, los cables se superponen o pasan por detrás de los nodos. **Agregar Reenrutado** en el menú del enlace coloca un punto de reenrutado nativo sobre el cable; arrastra ese punto a donde quieras para llevar el cable alrededor de otros nodos. ComfyUI también incluye un nodo **Reroute** , que hace lo mismo con un nodo explícito que puedes poner en un grupo, omitir o reutilizar. Para flujos de trabajo nuevos, el punto de reenrutado nativo es suficiente. ![Nodo Reroute de ComfyUI](https://mintcdn.com/dripart/kl0baiKht4v1pyjS/images/interface/link/reroute.jpg?fit=max&auto=format&n=kl0baiKht4v1pyjS&q=85&s=d713aae29a8454af5a671d07e0c35ab1)

## Modos de renderizado de enlaces

Puedes dibujar los enlaces como curvas, ángulos rectos o líneas rectas, u ocultarlos por completo. ![Estilos de enlace](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/link/link_styles.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=1d678959a9c5bd80d68231d5b6fed78d) Cambia el estilo en **Configuraciones → Lite Graph → Gráfico → Modo de renderizado de enlace** , o alterna la visibilidad de los enlaces desde la barra de herramientas del lienzo. ![Configuración del modo de renderizado](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/link/render_mode.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=25d9de19b526f8ec618a9b5e9ed87ed9)

## Codificación por colores

Cada tipo de dato en ComfyUI tiene un color distintivo. Los puertos de entrada y salida de los nodos, así como los cables de enlace que los conectan, comparten este esquema de colores. **Solo puedes conectar puertos del mismo color**. Esto garantiza la seguridad de tipos en todo tu flujo de trabajo. ![Tipos de datos de los nodos de ComfyUI](https://mintcdn.com/dripart/CGWmMjlFmU7msQ5S/images/concepts/node/data_type.jpg?fit=max&auto=format&n=CGWmMjlFmU7msQ5S&q=85&s=a2f5203bde87f24afff17ef3cf0bcaa5)

Tipo de dato| Color  
---|---  
Modelo de difusión| Lavanda  
Modelo CLIP| Amarillo  
Modelo VAE| Rosa  
Acondicionamiento| Naranja  
Imagen latente| Rosa  
Imagen de píxeles| Azul  
Máscara| Verde  
Número (entero o flotante)| Gris  
Malla| Verde brillante  
  
¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/basic-concepts/links.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/basic-concepts/links)

[Propiedades](https://docs.comfy.org/es/basic-concepts/properties)[Modelos](https://docs.comfy.org/es/basic-concepts/models)
