---
url: https://docs.comfy.org/es/built-in-nodes/KandinskyImageSRScheduler/
title: Planificador Kandinsky ImageSR - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.515935+00:00
---

# Planificador Kandinsky ImageSR - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/es/built-in-nodes/KandinskyImageSRScheduler/

Programadores

# Planificador Kandinsky ImageSR - ComfyUI Built-in Node Documentation

Copiar páginaCopiar página

El nodo Kandinsky ImageSR Scheduler construye el programa de sigmas para Kandinsky ImageSR, que refina una imagen ampliada en un único paso de Euler.

Copiar páginaCopiar página

El nodo Kandinsky ImageSR Scheduler construye el programa de sigmas para Kandinsky ImageSR, que refina una imagen ampliada en un único paso de Euler. Amplía la imagen con interpolación bicúbica según `scale`, divídela en mosaicos de 1024x1024 o más grandes con un 25% de superposición, codifícalos con el VAE de FLUX.1, muestrea el único paso y fusiona los mosaicos decodificados con la misma superposición. Los mosaicos más grandes obtienen una puntuación ligeramente superior y usan más VRAM.

## Entradas

Parámetro| Descripción| Tipo de datos| Requerido| Rango  
---|---|---|---|---  
`escala`| El factor por el que se amplió la imagen, 4 para cualquier ampliación mayor. Los valores entre 1, 2 y 4 interpolan entre los niveles de referencia (predeterminado: 2.0).| FLOAT| Sí| 1.0 a 4.0 (paso 0.01)  
`creatividad`| Un valor más alto genera más detalle nuevo. Los valores fraccionarios interpolan entre los niveles de referencia (predeterminado: 4.0).| FLOAT| Sí| 0.0 a 8.0 (paso 0.1)  
  
**Nota:** `creativity` establece el sigma inicial del único paso. La salida es un programa de dos valores que termina en cero.

## Salidas

Nombre de salida| Descripción| Tipo de datos  
---|---|---  
`SIGMAS`| Un programa de sigmas de dos valores para el único paso de Euler de Kandinsky ImageSR.| SIGMAS  
  
> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KandinskyImageSRScheduler/es.md)

* * *

**Source fingerprint (SHA-256):** `586cab5f56865ad4282f4f5aefc34e00318bfdd6f350889b4012172391c32ba9`

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/built-in-nodes/KandinskyImageSRScheduler.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/built-in-nodes/KandinskyImageSRScheduler)

[Planificador Ideogram 4](https://docs.comfy.org/es/built-in-nodes/Ideogram4Scheduler)[Programador Karras](https://docs.comfy.org/es/built-in-nodes/KarrasScheduler)
