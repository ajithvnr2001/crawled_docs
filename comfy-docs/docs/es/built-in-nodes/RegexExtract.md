---
url: https://docs.comfy.org/es/built-in-nodes/RegexExtract/
title: Extracci\u00f3n regex - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:27.468267+00:00
---

# Extracción regex - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/RegexExtract/

Texto

# Extracción regex - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo RegexExtract busca patrones en el texto mediante expresiones regulares.

Copiar páginaCopiar página

El nodo RegexExtract busca patrones en el texto mediante expresiones regulares. Puede encontrar la primera coincidencia, todas las coincidencias, grupos específicos de las coincidencias o todos los grupos en varias coincidencias. El nodo admite varias banderas de expresiones regulares para distinguir mayúsculas y minúsculas, realizar coincidencias multilínea y controlar el comportamiento dotall.

## Entradas

Parámetro| Descripción| Tipo de datos| Obligatorio| Rango  
---|---|---|---|---  
`cadena`| El texto de entrada en el que se buscarán patrones| STRING| Sí| -  
`patrón_regex`| El patrón de expresión regular que se buscará| STRING| Sí| -  
`modo`| El modo de extracción determina qué partes de las coincidencias se devuelven (predeterminado: “First Match”)| COMBO| Sí| ”First Match"  
"All Matches"  
"First Group"  
"All Groups”  
`insensible_a_mayúsculas`| Si se ignora o no el uso de mayúsculas y minúsculas al buscar coincidencias (predeterminado: True)| BOOLEAN| No| -  
`multilínea`| Si se trata la cadena como varias líneas (predeterminado: False)| BOOLEAN| No| -  
`dotall`| Si el punto (.) coincide con saltos de línea (predeterminado: False)| BOOLEAN| No| -  
`índice_de_grupo`| El índice del grupo de captura que se extrae cuando se usan los modos de grupo (predeterminado: 1)| INT| No| 0-100  
  
**Nota:** Cuando se usan los modos “First Group” o “All Groups”, el parámetro `group_index` especifica qué grupo de captura se debe extraer. El grupo 0 representa la coincidencia completa, mientras que los grupos 1+ representan los grupos de captura numerados del patrón de expresión regular. En el modo “All Groups”, las coincidencias sin grupos de captura se omiten, por lo que el grupo 0 con un patrón sin grupos de captura no devuelve ninguna entrada.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`output`| El texto extraído según el modo y los parámetros seleccionados| STRING  
`coincidencias`| Cada valor extraído como una lista, con una entrada por coincidencia o por grupo de captura seleccionado en los modos de grupo. En el modo “All Matches”, si el patrón contiene grupos de captura, cada entrada es el primer grupo de captura de esa coincidencia en lugar de la coincidencia completa. En el modo “All Groups”, las coincidencias sin grupos de captura se omiten, por lo que un patrón sin grupos de captura devuelve una lista vacía incluso con `group_index` en 0.| STRING  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RegexExtract/es.md)

* * *

**Source fingerprint (SHA-256):** `f2227f2dba0f418bddf5d15460661e84ec5e0d70face892b5bc3dcaee2c090a1`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/RegexExtract.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/RegexExtract)

[Unir listas de textos](https://docs.comfy.org/es/built-in-nodes/MergeTextLists)[Coincidencia regex](https://docs.comfy.org/es/built-in-nodes/RegexMatch)
