---
url: https://docs.comfy.org/ru/built-in-nodes/FluxKontextImageScale/
title: FluxKontextImageScale - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:46:22.068251+00:00
---

# FluxKontextImageScale - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/ru/built-in-nodes/FluxKontextImageScale/

FLUX

# FluxKontextImageScale - ComfyUI Built-in Node Documentation

Копировать страницуКопировать страницу

Этот узел масштабирует входное изображение до оптимального размера, используемого при обучении модели Flux Kontext, с помощью алгоритма Ланцоша

Копировать страницуКопировать страницу

Этот узел масштабирует входное изображение до оптимального размера, используемого при обучении модели Flux Kontext, с помощью алгоритма Ланцоша, основываясь на соотношении сторон входного изображения. Этот узел особенно полезен при работе с изображениями большого размера, так как слишком большие входные данные могут привести к ухудшению качества выходных данных модели или к появлению таких проблем, как множественные объекты на выходе.

## Входы

Имя параметра| Описание| Тип данных| Тип входа| Значение по умолчанию| Диапазон значений  
---|---|---|---|---|---  
`изображение`| Входное изображение для изменения размера| IMAGE| Обязательный| -| -  
  
## Выходы

Имя выхода| Описание| Тип данных  
---|---|---  
`изображение`| Изображение с изменённым размером| IMAGE  
  
## Список предустановленных размеров

Ниже приведён список стандартных размеров, используемых во время обучения модели. Узел выберет размер, наиболее близкий к соотношению сторон входного изображения:

Ширина| Высота| Соотношение сторон  
---|---|---  
672| 1568| 0.429  
688| 1504| 0.457  
720| 1456| 0.494  
752| 1392| 0.540  
800| 1328| 0.603  
832| 1248| 0.667  
880| 1184| 0.743  
944| 1104| 0.855  
1024| 1024| 1.000  
1104| 944| 1.170  
1184| 880| 1.345  
1248| 832| 1.500  
1328| 800| 1.660  
1392| 752| 1.851  
1456| 720| 2.022  
1504| 688| 2.186  
1568| 672| 2.333  
  
> Эта документация была создана с помощью ИИ. Если вы обнаружите ошибки или у вас есть предложения по улучшению, пожалуйста, внесите свой вклад! [Редактировать на GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxKontextImageScale/ru.md)

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/built-in-nodes/FluxKontextImageScale.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/built-in-nodes/FluxKontextImageScale)

[Направление Flux](https://docs.comfy.org/ru/built-in-nodes/FluxGuidance)[FluxKontextMultiReferenceLatentMethod](https://docs.comfy.org/ru/built-in-nodes/FluxKontextMultiReferenceLatentMethod)
